> **汉化说明**：本仓库为上游 [daftuyda/GlobalSim](https://github.com/daftuyda/GlobalSim) 的简体中文汉化版，许可证为 `AGPL-3.0-only`，汉化日期为 2026-12-26。汉化只翻译文档与说明文字，代码逻辑未改。本项目是赛马娘国际服（Global）口径，国际服口径不能直接当国服/日服结论。

# GlobalSim

### 面向赛马娘国际服（Global）的高保真比赛模拟

**版本 78**

GlobalSim 是一个用 Rust 编写的快速、细致的比赛模拟引擎。它建模马娘属性、赛道几何、走位、技能发动、耐力与终盘冲刺，从而由带种子的输入生成可复现的比赛。

GlobalSim 面向比赛分析、策略探索与蒙特卡洛工作负载设计，通过常驻 worker 或预备好的库 API 提供完整的移动回放、比赛事件与完赛结果。

## 比赛机制

- **马娘属性：** 速度、耐力、力量、根性、智力、心情（干劲）与适性。
- **赛道物理：** 距离、场地、场地状态、坡道、弯道与赛道几何。
- **马群交互：** 配速、超车、车道（横向位置）选择、封堵与竞争。
- **耐力：** 消耗、回复、焦躁、蓄脚（力量温存）与终盘冲刺规划。
- **技能：** 发动条件、时机、效果值、持续时间、冷却与受影响对象。
- **回放输出：** 完赛时间、名次、移动帧、技能与竞争事件。

## 性能与保真度

预备好的比赛会在多个种子之间复用赛道、阵容与技能设置。常驻 worker 支持并发种子批次、完整回放与仅结果输出。每个种子都获得独立的可变比赛状态与发动状态。

历史 v77 基准测试使用了 [v77-race.jsonl](examples/v77-race.jsonl) 中内嵌的表。其记录的结果为

| 检查项 | 结果 |
|---|---:|
| 当前官方练习赛捕获 | **696,777/696,778** 与记录的观测一致 |
| 随附的官方回归测试夹具 | **84/84** 通过 |
| Rust 单元测试 | **167/167** 通过 |
| Python 验证测试 | **39/39** 通过 |

练习赛结果覆盖 2026 年 10 月 28 日的清单，代表 **99.99986% 的观测一致率**。这些结果描述的是受测配置与记录的观测。
GlobalSim 是非官方实现，不声称普遍达到 1:1 等价。[准确度与覆盖范围](docs-zh/ACCURACY.md) 区分了官方捕获、第三方比较与已知限制。
[性能](docs-zh/PERFORMANCE.md) 报告了实测延迟与基准测试范围。

官方练习赛捕获是首要的准确度参照。与另一个模拟器的一致性是单独的比较，并不能确立官方游戏准确度。

## 快速开始

使用 Rust 工具链、Cargo、原生链接器与 C 编译器构建：

```sh
cargo build --release --locked
```

默认构建使用 mimalloc。加上 `--no-default-features` 可改用平台分配器。

在 Windows 上运行一场 Grand Masters（大大师）马群。[Global 示例](examples/global-race.jsonl)
使用随附的技能表，并打印每匹马娘的人气与能力值。

```powershell
Get-Content examples/global-race.jsonl | .\target\release\race_engine_rs_v2.exe
```

在 Linux 或 macOS 上：

```sh
./target/release/race_engine_rs_v2 < examples/global-race.jsonl > results.jsonl
```

前三匹马娘演示了 Grand Masters 技能如何随其他已习得技能缩放。按需编辑马娘、赛道与种子。保留运行时开关并省略 `skillData`，即可使用当前的国际服（Global）定义。
在可用时提供每匹马娘记录的 `popularity`。引擎会在评估 Long Shot 与人气型技能之前估算缺失的名次。

用同一个 worker 运行[人气示例](examples/favourites.jsonl)，查看名次边界。第 9 匹马娘是人气第一。第 1 至第 6 匹马娘发动 Long Shot，第 3、6、9 匹马娘发动 Target in Sight，只有第 9 匹马娘获得 Paddock Fright。这些马娘编号从 1 开始计数。
使用 `results[].popularity` 查看名次，使用 `skillDetailEvents` 查看发动情况。

参见[技能机制](docs-zh/SKILLS.md)、[准确度与限制](docs-zh/ACCURACY.md)
以及[收集与比较 uma.moe 报告](docs-zh/UMAMOE.md)。

## 集成

worker 每行读取一份 JSON 比赛规格。对于相互独立的阵容，设置 `GLOBALSIM_RACE_THREADS=0` 并向一个 worker 发送多行。
回复保持输入顺序。对于一个阵容配多个种子，使用 `seeds`
数组与 `"threads": 0`。两种设置都会使用可用的 CPU。当你只需要结果与事件时，设置
`"omitFrames": true`。
在 i7-14700K 上，release 版 worker 在自动比赛线程下用 0.365 秒运行了 1,000 次
Global 示例的仅结果请求，相比单线程的 4.027 秒有所下降。参见[批次基准测试](docs-zh/PERFORMANCE.md)
与[单线程测量](docs-zh/PERFORMANCE.md)。

[预备好的 Rust 与 C API](docs-zh/IN-PROCESS.md) 复用比赛设置，并直接暴露数值回放帧。Python 绑定与
[无损二进制 worker 接口](docs-zh/BINARY-REPLAY.md) 支持分析工具。
请求字段与错误参见[输入/输出参考](docs-zh/INTERFACE.md)。

## 文档

v77 机制参考提供 [Markdown](docs-zh/RACE-MECHANICS.md)
与 [Word](docs/GlobalSim-Race-Mechanics-v77.docx) 两种版本。进化、Grand Masters 与人气方面的 v78 变化参见[技能指南](docs-zh/SKILLS.md)。

- [比赛数学](docs-zh/MATHEMATICS.md)
- [走位、移动与马群机制](docs-zh/FIELD-MECHANICS.md)
- [技能与发动规则](docs-zh/SKILLS.md)
- [架构与模拟顺序](docs-zh/ARCHITECTURE.md)
- [参数参考](docs-zh/PARAMETERS.md)
- [源码参考](docs-zh/SOURCE-INDEX.md)
- [性能与基准测试](docs-zh/PERFORMANCE.md)
- [准确度与覆盖范围](docs-zh/ACCURACY.md)
- [测试](docs-zh/TESTING.md)
- [完整文档索引](docs-zh/README.md)

## 许可证

Copyright (C) 2026 Void (daftuyda) and GlobalSim contributors.

GlobalSim 是自由软件，依 **GNU Affero General Public
License, version 3 only**（`AGPL-3.0-only`）授权。你可依这些条款再分发与修改它。它不提供任何担保。

完整条款见 [LICENSE](LICENSE)，署名与第三方声明见 [NOTICE](NOTICE)。分发的修改版本必须保留所需的声明，并依 AGPLv3 提供对应源码。用户通过网络与之交互的修改版本，还必须按第 13 条要求向这些用户提供其对应源码。
