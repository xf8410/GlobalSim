# 二进制回放接口

启动引擎时设置 `GLOBALSIM_OUTPUT=binary-v1`，即可接收精确的数值回放帧，而无需为每个马娘观测做 JSON 格式化。请求仍为每行一个 JSON 对象。默认输出是 JSON。

使用 `retainAllFrames: true` 返回每个模拟帧。使用默认的 `false` 时，应用通常的回放选择与完赛样本。两种格式都保留结果、事件、马娘顺序、精度与模拟行为。二进制输出使用一个模拟线程，除非 `seeds` 请求设置了 `threads`；在此模式下 `GLOBALSIM_REPLAY_WORKER` 不会启动编码助手。使用 `omitFrames: true` 时，包携带零帧。

## 包布局

普通请求返回一个包。`seeds` 批次按请求的顺序每个种子返回一个包，包括可恢复种子错误的包。每个完成的包都会被刷新。包没有换行终止符。读取头部，然后读取恰好通告的字节数。所有整数与浮点数使用小端字节序。

| 偏移 | 字节数 | 字段 |
|---|---:|---|
| 0 | 8 | ASCII 魔数 `GSIMRP01` |
| 8 | 8 | 元数据长度，无符号 64 位 |
| 16 | 4 | 选定的帧数，无符号 32 位 |
| 20 | 4 | 马娘数，无符号 32 位 |
| 24 | 8 | 帧载荷长度，无符号 64 位 |
| 32 | 元数据长度 | 省略了 `frames` 字段的 UTF-8 JSON 回复 |
| 元数据之后 | 载荷长度 | 帧记录 |

每条帧记录包含其时间戳作为一个 IEEE-754 float64，随后是按请求顺序每匹马娘的六个 float64 值：

1. 位置
2. 观测速度
3. HP
4. 车道（横向位置）
5. 焦躁模式（JSON 中的 `temptationMode`）
6. 前方封堵者下标，或 `-1`

每条记录占用 `8 + 48 × runner_count` 字节。载荷长度等于该步长乘以选定的帧数。数值保留其原始 float64 位，包括从 float32 拓宽的值。编码不使用有损量化。有符号零与非有限值保留其位；JSON 接口将零规范化，并将非有限值写为 `null`。

可恢复错误包含通常的 `{"error":"..."}` 元数据，以及为零的帧数、马娘数与载荷长度。下一个请求仍可被服务。与 [JSON 接口](INTERFACE.md) 相同的输入验证限制适用。

## 读取回复

标准库[读取器](../tools/replay_protocol.py) 提供元数据与只读帧缓冲区。它处理部分读取并检查包大小。

```python
import json
import os
import subprocess
from pathlib import Path
from replay_protocol import read_reply  # Add GlobalSim/tools to the module path.

spec = json.loads(Path("examples/v78-race.jsonl").read_text(encoding="utf-8"))
engine = Path("target/release") / ("race_engine_rs_v2.exe" if os.name == "nt" else "race_engine_rs_v2")
worker = subprocess.Popen(
    [str(engine)],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    env=dict(os.environ, GLOBALSIM_OUTPUT="binary-v1"),
)
spec["retainAllFrames"] = True
worker.stdin.write((json.dumps(spec) + "\n").encode())
worker.stdin.flush()
replay = read_reply(worker.stdout)
if "error" in replay.metadata:
    raise RuntimeError(replay.metadata["error"])
time, runner_values = replay.frame(0)
# After sending and reading all required requests, shut down the worker.
worker.stdin.close()
worker.wait()
```

使用 NumPy 的应用可直接查看载荷，而无需将其转换为数千个 Python 对象：

```python
import numpy as np
rows = np.frombuffer(replay.frames, dtype="<f8").reshape(
    replay.count, 1 + 6 * replay.horse_count
)
times = rows[:, 0]
horses = rows[:, 1:].reshape(replay.count, replay.horse_count, 6)
```

`replay.to_json_value()` 在需要时重构常规对象形状。该可选转换有其自身的分配与处理成本。追求最低延迟的消费者应直接使用数值缓冲区。

## 测量与验证

```powershell
python tools/benchmark_replay.py --engine target/pgo/race_engine_rs_v2.exe --baseline path/to/previous-engine.exe --inputs path/to/races.jsonl --repeats 5
python tools/check_replay_protocol.py --engine target/pgo/race_engine_rs_v2.exe --baseline path/to/previous-engine.exe --inputs path/to/races.jsonl --isolation
```

基准测试包括请求解析、模拟、帧捕获、编码与管道传输。调用方编码与解码被排除。默认请求所有帧；加上 `--standard-frames` 使用稀疏回放模式。每个不同的回复都在计时区间之外比较，包括所有元数据与每个帧值。
