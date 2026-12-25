# 预备好的比赛 API

当许多种子共享同一赛道、阵容、技能与设置时，使用预备好的 API。它只解码这些输入一次，并将每场比赛直接返回给调用应用。模拟仍会为每个种子创建全新的 RNG 流、采样触发器、马娘、计时器、发动观察者与结果。

从 `examples/v78-race.jsonl` 开始，获取 v78 技能表与运行时设置。预备好的句柄保留预备时提供的配置。

`retainAllFrames: true` 保留每个模拟帧。默认帧选择与 worker 接口相同。预备不同的阵容、技能表或设置需要新的预备；在 `run` 调用期间只有种子变化。

## Rust

库 crate 是 `globalsim`，位于 `race_engine_rs` Cargo 包中。本地依赖可声明为：

```toml
[dependencies]
globalsim = { package = "race_engine_rs", path = "../GlobalSim" }
```

默认的 `fast-alloc` feature 使 mimalloc 成为全局分配器。提供自身全局分配器的应用必须用 `default-features = false` 禁用它。

```rust
use globalsim::PreparedRace;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // One conventional race request, with retainAllFrames set as desired.
    let input = std::fs::read_to_string("examples/v78-race.jsonl")?;
    let mut race = PreparedRace::new(&input)?;
    for seed in [100003, 107922, 115841] {
        let result = race.run(seed)?;
        let frames = result.frames();
        for index in 0..frames.len() {
            let (time, runners) = frames.frame(index);
            // Each runner: [position, speed, HP, lane, rushing mode, front blocker].
            std::hint::black_box((time, runners));
        }
    }
    Ok(())
}
```

每个 `Simulation` 拥有其结果；借用的帧视图在其存活期间保持有效。保留一个结果不会妨碍运行下一个种子。`write_json` 用常规 JSON 回复替换提供的 `String`。`into_binary` 消耗结果，并用[二进制回放](BINARY-REPLAY.md)替换提供的元数据与包缓冲区，复用其容量。

`PreparedRace` 通过其 Rust 类型被限制在创建它的线程上。每个 worker 线程创建一个预备。技能定义的作用域为每次运行，因此独立句柄可并发使用不同的表。

当预备许多不同阵容时，在每个 worker 线程上复用一个 `RacePreparer`：

```rust
let mut preparer = globalsim::RacePreparer::new();
let mut race = preparer.prepare(&input)?;
```

它最多保留八张不可变技能表，按其实际内容匹配。每场预备好的比赛拥有其设置，并仍为每个种子创建全新的模拟状态。C 与 Python 句柄在 `prepare` 调用之间自动使用此缓存。

## 共享库与 Python

```powershell
cargo build --release --locked
```

这会在 Windows 上构建命令行引擎与 `globalsim.dll`，在 Linux 上构建 `libglobalsim.so`，或在 macOS 上构建 `libglobalsim.dylib`。当前的性能与库回归测量是在 Windows 上运行的。

[Python 绑定](../tools/native_engine.py) 使用标准库 `ctypes` 模块。将 `GlobalSim/tools` 添加到你应用的模块路径：

```python
import json
from native_engine import NativeRace

with open("examples/v78-race.jsonl", encoding="utf-8") as source:
    spec = json.load(source)
spec["retainAllFrames"] = True

with NativeRace("target/release/globalsim.dll", spec) as race:
    for seed in [100003, 107922, 115841]:
        replay = race.run(seed)
        time, runner_values = replay.frame(0)
```

`run_wire(seed)` 返回完整的二进制包作为拥有的 `bytes`；`run(seed)` 还解码其元数据并暴露只读帧视图。返回的包与视图在后续运行之后或关闭原生句柄之后仍保持有效。NumPy 消费者可使用[数值缓冲区视图](BINARY-REPLAY.md)。

对于重复的回归检查，`tools/native_audit.py` 提供 `NativeAuditRace.run_digest(seed, expected_digest, capture=False)`。它在下一次原生调用可能使其失效之前，对完整原生包的每个字节做哈希。结果是 `(digest_bytes, packet_size, packet_or_none)`；变化的输出与显式捕获返回来自同一次执行的拥有的包字节。匹配的摘要只有在输入、参考观测、验证器及其覆盖范围也已绑定时，才能复用先前的比较。

在创建句柄的线程上使用它并在那里关闭它，最好使用 `with`。不同的线程可创建独立句柄。`prepare(spec)` 替换句柄的比赛。失败的预备会清除先前的比赛；失败的运行会清除其先前的回复。可恢复错误引发 `ValueError`，并允许随后有效的预备或种子。正式版种子必须适合有符号 32 位整数。

## C 接口

声明在 [globalsim.h](../include/globalsim.h) 中。导出的函数使用 C 调用约定：

| 函数 | 操作 |
|---|---|
| `globalsim_new` | 在调用线程上分配一个句柄 |
| `globalsim_prepare` | 从指针与字节长度解码一个 JSON 请求 |
| `globalsim_run` | 模拟一个独立种子并编码其二进制包 |
| `globalsim_data`、`globalsim_size` | 借用包指针与长度 |
| `globalsim_error` | 借用一个以 NUL 结尾的 UTF-8 错误描述 |
| `globalsim_free` | 在其创建线程上释放一个句柄 |

状态码为：`0` 表示成功，`-1` 表示可恢复错误，`-2` 表示线程不正确。传入有效的存活句柄与有效的输入缓冲区；切勿并发访问同一句柄或将其释放两次。借用的包与错误指针在该句柄的下一次 prepare、run 或 free 调用时过期。如果包必须比该调用存活更久，请在此之前复制它。Python 绑定执行此复制。

与其他原生库一样，不可恢复的分配失败或引擎 panic 会终止宿主进程。当应用需要时，worker 接口提供进程隔离。

## 外部赛道几何

捕获的赛道几何（`data/course_geometry`）占二进制文件的大部分。一次加载一条赛道的宿主，例如 WebAssembly 页面，可以不带它构建：

```toml
[dependencies]
globalsim = { package = "race_engine_rs", path = "../GlobalSim", features = ["external-geometry"] }
```

在某条赛道上预备比赛之前，注册该赛道的几何。传入文件的确切内容；使用时仍会验证身份，而在从未注册的赛道上比赛会以错误失败，而不是替换为另一条赛道。

```rust
let json = std::fs::read_to_string("data/course_geometry/10606.json")?;
globalsim::register_course_geometry(10606, json);
let mut race = globalsim::PreparedRace::new(&input)?;
```

默认构建保持随附赛道几何内嵌。外部几何让宿主可单独打包赛道资产；二进制大小取决于目标、包装器与构建设置。在将该配置用于比较之前，用原生 worker 验证宿主加载的资产与输出。

## 构建与测量

用有代表性的输入为 worker 与预备路径训练：

```powershell
python tools/build_pgo.py --inputs path/to/profile-races.jsonl --features fast-alloc --train-binary --train-native --output target/pgo/race_engine_rs_v2.exe --library-output target/pgo/globalsim.dll --benchmark-output target/pgo/benchmark_prepared.exe
```

将 Python 库绑定与常驻二进制 worker 对比测量：

```powershell
python tools/benchmark_native.py --library target/pgo/globalsim.dll --baseline target/pgo/race_engine_rs_v2.exe --inputs path/to/race.json --mc-seeds 30 --repeats 10
```

这包括二进制编码与将所有回复字节复制到 Python 中。预备单独报告，解码被排除，且每个返回的包必须与 worker 逐字节一致。

[Rust 基准测试](../examples/benchmark_prepared.rs) 在五场预热比赛后，每次重复运行 30 个种子。提供一场带 `retainAllFrames: true` 的比赛：

```powershell
target/pgo/benchmark_prepared.exe path/to/race.json 10 frames
target/pgo/benchmark_prepared.exe path/to/race.json 10 binary
```

`frames` 计时带拥有的数值帧与结果清理的模拟；`binary` 还包括完整的包编码。两者都不包括进程传输或应用分析。实测结果与单独的预备成本请查阅[性能](PERFORMANCE.md)。
