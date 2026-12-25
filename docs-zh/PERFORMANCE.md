# 性能

## 相互独立的比赛

对于许多阵容，在一个持久 worker 上设置 `GLOBALSIM_RACE_THREADS=0`，并发送多行 JSON。在 worker 按输入顺序写出回复时，并发地读取回复。默认是一条比赛线程。1 到 256 之间的正数设定一个上限。零则使用可用的逻辑 CPU。

对于同一阵容的重复种子，发送一个 `seeds` 数组，并在请求上设置 `"threads": 0`。种子 worker 会为每条线程准备一次参赛阵容，并在整个批次中复用它。如果你只需要结果和事件，设置 `"omitFrames": true`。单场比赛仍然遵循相同的移动 tick、技能检查和随机抽取顺序。

### 批次测量

这些发布版构建使用了 Windows、一块具有 28 个逻辑 CPU 的 i7-14700K 以及默认分配器。我们对每个构建都使用了相同的输入字节，包括所提供的排名，并关闭了人气诊断。客户端对启动、输入传输、模拟、编码、回复传输和 SHA-256 哈希计时。每个配置以交替顺序运行了五次。表格显示的是中位数。每次运行都必须与参照的回复数量、字节长度和摘要相符。

| 工作负载 | 较早的 worker | 更新后，1 条线程 | 更新后，自动 | 相对较早版本的加速比 |
|---|---:|---:|---:|---:|
| 959 场比赛，结果和事件 | 9.851 s | 9.019 s | 0.998 s | 9.87x |
| 180 份完整回放，二进制 | 1.939 s | 1.801 s | 0.277 s | 7.00x |
| 180 份完整回放，JSON | 2.705 s | 2.428 s | 0.990 s | 2.73x |

第一个工作负载使用了 959 个互不相同的练习赛参赛阵容。两个回放工作负载使用了相同的 180 个输入，并保留全部帧。它们较大的数据包需要更多时间来写入和读取。所有加速比指的都是批次总时间。它们并不衡量一场孤立比赛的延迟。

要在你的机器上比较一条线程与自动模式，在构建发布版 worker 之后，从仓库根目录运行以下命令。

```powershell
python tools/benchmark_race_threads.py --engine .\target\release\race_engine_rs_v2.exe --inputs examples/global-race.jsonl --requests 1000 --threads 1 0 --repeats 5 --report target/race-threads.json
```

该示例用 1,000 个不同的种子重复一个公开阵容。在同一个发布版可执行文件上，中位数从一条比赛线程的 4.027 s 降到了自动线程的 0.365 s（11.05x）。回复摘要相符。使用每行一场比赛的文件来衡量变化的参赛阵容。加上 `--baseline path/to/earlier-worker` 可对另一个构建计时，或使用 `--format binary-v1` 和一个全帧输入来衡量回放吞吐量。用预期输出相同的构建进行比较。推断排名的变化可能会有意改变技能触发和完赛顺序。

### 编译器比较

第二项检查使用了相同的 959 个参赛阵容，比较了较早的构建、当前发布版和一个由性能剖析引导的构建。该性能剖析通过 JSON、二进制和原生路径使用了 187 个不同的训练请求。它使用了可移植的 Windows 目标和相同的分配器。我们在五次试验中轮换了五个配置的顺序，使每个配置在每个位置上各出现一次。

| 配置 | 中位数 | 吞吐量 | 相对较早版本的加速比 |
|---|---:|---:|---:|
| 较早版本，串行 | 10.400 s | 92.2 场比赛/s | 1.00x |
| 发布版，串行 | 9.335 s | 102.7 场比赛/s | 1.11x |
| 发布版，自动 | 0.974 s | 984.5 场比赛/s | 10.68x |
| 性能剖析引导，串行 | 8.365 s | 114.6 场比赛/s | 1.24x |
| 性能剖析引导，自动 | 0.876 s | 1,095.1 场比赛/s | 11.88x |

在这次比较中，性能剖析引导优化在单线程上将吞吐量提高了 1.12x，在自动比赛线程下提高了 1.11x。所有配置都产生了相同的 43,936,064 字节。由性能剖析引导的构建还通过了 84 个回归测试夹具、294 项原生检查，以及在使用所提供排名和估算排名两种情况下的全部 1,197 份[练习赛回放](ACCURACY.md)。

### 比较保存的模拟器报告

[离线比较工具](../tools/compare_umamoe.py)现在将整个面板发送给一个持久 worker。重复的闸位和干劲共用一个种子批次。不同的单次阵容可以并发运行。Python 客户端在读取结果的同时写入请求，因此两个管道都不必容纳整个报告。

使用六条线程时，对一份真实的 1,000 场比赛导出数据进行三次比较的中位数从 3.172 s 降到了 2.134 s（1.49x）。使用相同的九匹马娘加上 1,000 种合成的闸位与干劲组合，中位数从 38.191 s 降到了 2.472 s（15.45x）。

较早的客户端为每个闸位与干劲组启动一个进程，这解释了为何变化的输入获得了更大的提升。每份报告都与其基线 SHA-256 摘要相符。变化的输入只检验吞吐量。固定的面板来自一份保存的模拟器导出数据。

## 单线程测量

为了逐场衡量比赛，客户端在同一个逻辑 CPU 上保持两个 worker 打开，并交替决定哪个 worker 先行。它在发送下一个请求之前等待每个回复。两个 worker 都以 `GLOBALSIM_RACE_THREADS=1` 和 `GLOBALSIM_REPLAY_WORKER=0` 运行。

这些运行将模拟改动之前的 worker 与更新后的 worker 进行比较。每一对都使用了相同的构建设置。每个固定阵容都跑了 2,000 米。变化的参赛阵容涵盖了 105 条赛道和 9 到 18 匹马娘。只有九匹马娘的示例是公开的。

表格给出的是每场比赛的毫秒数，根据每个 worker 五次热身请求之后五次计时运行的中位数计算。每次运行都复用了相同的输入序列。计时包括 worker 解析、模拟、JSON 输出和管道传输。客户端在计时区间之外对请求编码并检查回复。所有比赛都使用 `omitFrames` 来返回结果和事件。

| 工作负载 | 构建 | 每次运行的比赛数 | 之前 | 之后 | 加速比 |
|---|---|---:|---:|---:|---:|
| 九匹马娘，种子变化 | 发布版 | 1,000 | 7.50 ms | 6.20 ms | 1.21x |
| 九匹马娘，种子变化 | PGO | 1,000 | 6.34 ms | 5.26 ms | 1.20x |
| 十八匹马娘，种子变化 | 发布版 | 600 | 25.55 ms | 20.58 ms | 1.24x |
| 十八匹马娘，种子变化 | PGO | 600 | 20.13 ms | 16.04 ms | 1.25x |
| 不同的参赛阵容 | 发布版 | 959 | 17.10 ms | 14.20 ms | 1.20x |
| 不同的参赛阵容 | PGO | 959 | 16.18 ms | 13.52 ms | 1.20x |

该机器在 Intel Core i7-14700K 上运行 Windows。两个 worker 都使用了逻辑 CPU 12、Rust 1.97.1 和 mimalloc。两个由性能剖析引导的构建（PGO）通过 JSON、二进制和原生接口在相同的 187 个请求上训练。该机器上的负载有所变化。请将每一行与其自身的基线比较。

较早的 worker 和更新后的 worker 在全部 25,590 次所测量的比较中都返回了相同的字节。重复完全相同的九匹马娘请求，包括其种子，发布版得到 1.20x，PGO 得到 1.26x。全部 1,500 次额外比较都相符。引擎不会缓存已完成的比赛。

一次单独的比较衡量了代码改动与从较早的标准发布版切换到新的 PGO worker 的综合效果。在较短的集合上，300 场九匹马娘比赛的加速比为 1.49x，150 场十八匹马娘比赛为 1.41x，240 个变化的参赛阵容为 1.35x。在五次运行中，全部 3,450 个回复都相符。

当解析后的阵容字节相符时，worker 会复用它。它仍然为每场比赛创建全新的可变马娘。在一场比赛中，引擎会跳过不活跃的技能窗口，在输入未变化时复用车道检查，并在比赛阶段变化时更新位置保持（PM）分数。每一个移动 tick 仍然都会运行。

在对较早 worker 在变化参赛阵容上的一次单独剖析中，最繁忙的例程——待处理技能扫描——占可执行文件内 16,161 个样本的 6.7%。按源文件分组，车道选择约占 19%，主比赛求解器占 18%，零售移动代码占 15%。这些是来自指令采样的估算。十倍的加速将要求削减整个请求 90% 的时间。该剖析显示工作分散在模拟的多个部分中。

### 预备比赛

在保留全部数值回放帧的情况下，预备 Rust API 对九匹马娘给出了 1.20x，对十八匹给出了 1.21x。每个 PGO 构建在每次试验五次热身之后运行了六次试验、每次 180 场比赛。这些较长的区块对系统负载敏感。后续跟进在同一条线程上逐次调用地比较了两个原生库。两个参赛阵容每场比赛使用的线程周期都少了约 16%。全部 1,200 份二进制回放逐字节相符，包括其元数据和帧。

### 复现这些比较

为了衡量九匹马娘的示例，保存较早的发布版 worker，构建新的一个，并从仓库根目录运行此命令。

```powershell
python tools/benchmark.py --baseline .\earlier\race_engine_rs_v2.exe --engine .\target\release\race_engine_rs_v2.exe --inputs examples/global-race.jsonl --requests 1000 --repeats 5 --cpu 12 --report target/single-thread.json
```

选择一个可用的逻辑 CPU。固定 CPU 需要 `psutil`，省略 `--cpu` 则将调度交给操作系统。为了衡量变化的阵容，提供每行 JSONL 一场比赛，并省略 `--requests`。使用一行而不带 `--requests` 会重复那个确切的种子。基准测试报告二进制文件、输入和按顺序排列的回复的哈希值。如果任何所测量的回复与其基线不同，它就会失败。`median_trial_speedup` 将两个中位数运行时间相除。`speedup` 比较的是平均值。

为了比较为每个请求启动一个 worker 与保持它打开，用同一个可执行文件以两种模式运行。该命令包括进程启动、退出和回复哈希。它先在一次不计时的运行中验证请求。

```powershell
python tools/benchmark.py --compare-startup --engine .\target\pgo\race_engine_rs_v2.exe --inputs examples/global-race.jsonl --requests 36 --repeats 6 --cpu 12 --report target/worker-startup.json
```

使用更新后的 PGO worker，六次 36 场比赛试验的中位数，对于一个九匹马娘阵容从 2.322 s 降到了 0.216 s（10.74x），对于变化的参赛阵容从 2.132 s 降到了 0.364 s（5.86x）。Windows 进程启动时间变化很大。一次较早的对照在计时之后检查回复，分别测得 14.84x 和 7.84x。这些数字适用于为每场比赛启动程序的调用方。持久客户端已经只支付一次启动成本。

对于一条比赛线程，将 `GLOBALSIM_RACE_THREADS` 保持在其默认值 1。保持 stdin 打开，发送一行并读取其回复。对每个参赛阵容重复此过程。对于固定阵容，单个[种子批次](INTERFACE.md)带 `"threads": 1` 也会复用设置。

## 所测量的延迟

已发布的 v76 基准测试提供了一个发布版基线。这些数字尚未针对当前源代码修订重新测量。

| 工作负载 | 二进制 worker | 预备 Rust：数值回放 | 预备 Rust：二进制数据包 |
|---|---:|---:|---:|
| 9 匹马娘，1600 米 | 4.619 ms | 3.890 ms | 3.836 ms |
| 12 匹马娘，1200 米 | 5.356 ms | 4.524 ms | 4.690 ms |
| 18 匹马娘，1600 米 | 10.681 ms | 8.988 ms | 9.154 ms |

数值是保留每一个回放帧时的单场比赛平均延迟。该基准测试使用了 Windows、一块 Intel Core i7-14700K、Rust 1.97.1、可移植的性能剖析引导优化（PGO）和默认的 mimalloc 分配器。试验在逻辑 CPU 2 上以高于正常的优先级运行。GlobalSim 本身不设置进程亲和性或优先级。普通的发布版构建使用与这个 PGO 构建不同的编译器设置。

Worker 计时包括请求传输、解析、模拟、二进制编码和完整的回复传输。不包括客户端编码和解码。每个工作负载在五次热身之后，循环使用 30 个种子进行 240 个所测量的请求。

预备计时包括全新的种子状态、模拟、自有的结果和清理；二进制模式还包括数据包编码。不包括输入准备和管道传输。每个工作负载有四次试验、每次 180 场所测量的比赛，每次试验五次热身。所有权和集成细节见[预备 API](IN-PROCESS.md)。

硬件、系统负载、阵容、赛道和所装备的技能都会影响延迟。请将并行吞吐量和仅结果请求与完整回放延迟分开衡量。

## 对本地构建做基准测试

从仓库根目录运行这些命令。随附的示例提供了一个完整的比赛请求；请为你的应用使用一个有代表性的 JSONL 工作负载。

```sh
cargo build --release --locked
python tools/benchmark.py --engine target/release/race_engine_rs_v2.exe --inputs examples/v77-race.jsonl --full-frames --repeats 30
python tools/benchmark_replay.py --engine target/release/race_engine_rs_v2.exe --inputs examples/v77-race.jsonl --repeats 30 --report target/replay-benchmark.json
```

在 Linux 或 macOS 上省略 `.exe`。第一个基准测试衡量 JSON worker 延迟；第二个比较全帧 JSON 和二进制回复。两者都接受 `--baseline path/to/engine`，用于与一个单独的构建进行配对比较。

用随附的基准测试示例衡量预备 Rust 调用：

```sh
cargo run --release --locked --example benchmark_prepared -- examples/v77-race.jsonl 6 numeric
cargo run --release --locked --example benchmark_prepared -- examples/v77-race.jsonl 6 binary
```

重复次数参数选择每批 30 个种子，因此 `6` 在五次热身之后衡量 180 场比赛。准备时间会单独报告。这个示例接受一个比赛请求；在衡量完整回放时使用带有 `retainAllFrames: true` 的输入。

对于相互独立的 worker 吞吐量：

```sh
python tools/benchmark_throughput.py --engine target/release/race_engine_rs_v2.exe --inputs examples/v77-race.jsonl --workers 1 2 4 --report target/throughput.json
```

在比较测量结果时，保持输入、运行时设置、输出模式和构建配置一致。正确性检查见[测试](TESTING.md)。

## 构建与输出选项

默认的 `fast-alloc` 功能启用 mimalloc，并需要一套 C 工具链。加上 `--no-default-features` 可使用平台分配器。随附了[分配器许可证](../licenses/mimalloc.txt)和[绑定许可证](../licenses/mimalloc-rust.txt)。

对于 worker 和预备库的性能剖析引导编译：

```sh
rustup component add llvm-tools-preview
python tools/build_pgo.py --inputs examples/v77-race.jsonl --features fast-alloc --train-binary --train-native --output target/pgo/race_engine_rs_v2.exe --library-output target/pgo/globalsim.dll --benchmark-output target/pgo/benchmark_prepared.exe
```

在 Linux 或 macOS 上，省略 `.exe`，并对库输出使用 `libglobalsim.so` 或 `libglobalsim.dylib`。为生产训练将示例替换为有代表性的赛道、阵容、技能和帧设置；重复 `--inputs` 以组合文件。`--train-native` 对每个输入演练三次预备调用。仅当部署支持构建 CPU 的特性时才加上 `--native`。

JSON 是默认的 worker 输出。设置 `GLOBALSIM_OUTPUT=binary-v1` 可使用[无损二进制协议](BINARY-REPLAY.md)。设置 `GLOBALSIM_REPLAY_WORKER=1` 可对符合条件的全帧请求将 JSON 编码与模拟重叠。预备调用暴露数值结果或明确选择的序列化方式。

对于跨种子的一套设置，发送一个带有 `seeds` 并可选择带有 `threads` 的 worker 请求；`omitFrames` 选择仅结果输出。请求字段见[种子采样](INTERFACE.md)。
