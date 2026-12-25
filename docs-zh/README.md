# GlobalSim 文档

先看[项目 README](../README.md) 了解设置与示例比赛。
对于 v78，先看 [Global 示例](../examples/global-race.jsonl) 与
[技能指南](SKILLS.md)。[准确度报告](ACCURACY.md) 将当前检查与历史 v77 基准测试分开说明。

## 比赛机制

v77 参考提供 [Markdown](RACE-MECHANICS.md) 与
[Word](../docs/GlobalSim-Race-Mechanics-v77.docx) 两种版本。它涵盖马娘属性、赛道物理、移动、耐力、技能与模拟顺序。

| 参考 | 内容 |
|---|---|
| [数学](MATHEMATICS.md) | 属性、速度、加速度、耐力、冲刺与精度 |
| [马群机制](FIELD-MECHANICS.md) | 配速、超越、封堵、排名与竞争 |
| [技能](SKILLS.md) | 条件、时机、效果、受影响对象与冷却 |
| [参数](PARAMETERS.md) | 运行时参数与选定的源码常量 |

## 集成

| 指南 | 内容 |
|---|---|
| [接口](INTERFACE.md) | JSON 请求、种子与结果字段 |
| [进程内 API](IN-PROCESS.md) | 预备好的 Rust、C 与 Python 集成 |
| [二进制回放](BINARY-REPLAY.md) | 无损二进制回放协议 |
| [架构](ARCHITECTURE.md) | 数据准备、执行顺序与独立种子状态 |
| [源码索引](SOURCE-INDEX.md) | 生产模块、工具与数据 |

## 验证与性能

| 指南 | 内容 |
|---|---|
| [准确度](ACCURACY.md) | 观测一致率、比较范围与限制 |
| [测试](TESTING.md) | 构建、回归与集成检查 |
| [性能](PERFORMANCE.md) | 实测延迟与本地基准测试 |
| [uma.moe 比较](UMAMOE.md) | 收集报告并离线比较比赛结果 |
| [可选比较功能](EXPERIMENTAL.md) | Cargo feature 选择与配置范围 |

## 构建 Word 参考

Word 版由 `RACE-MECHANICS.md` 生成。安装 Pandoc 与
`python-docx`，然后运行：

```sh
python tools/export_mechanics_document.py
```

修改其源码或导出器后，检查渲染出的文档。
