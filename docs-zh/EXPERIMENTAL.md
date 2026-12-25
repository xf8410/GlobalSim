# 实验性配置

GlobalSim 包含可选的 Cargo feature，用于替代性的比赛行为和
第三方模拟器兼容性。它们使用与默认构建相同的工作进程和预备
库接口，但可能产生不同的比赛结果。
某些组合存在已知的准确性退化。默认构建的验证
结果不适用于这些配置；正常使用时请使用默认构建。

## Feature

| Cargo feature | 行为 |
|---|---|
| `experimental-umamoe` | 用于 uma.moe 比较的聚合配置；启用 `experimental-gap-refresh` 和 `experimental-duel-hp`。 |
| `experimental-gap-refresh` | 替代性的开局阶段车道搜索行为。 |
| `experimental-duel-hp` | 替代性的对决耐力计算。 |
| `experimental-pacemaker-staging` | 替代性的领跑基准马（pacemaker）恢复时机。 |
| `experimental-spot-cutoff` | 替代性的领跑竞争入场资格评估。 |
| `experimental-spot-entry-floor` | 替代性的领跑竞争入场距离精度。 |
| `experimental-pacing-log` | 用于配速抽签的替代性对数实现。 |

每个组件都可以独立启用。只有差距刷新和对决耐力
算术属于 `experimental-umamoe` 聚合配置。其余 feature
需要显式选择。这些编译期设置同时适用于
工作进程和预备库，并跨越每个种子；请求级别的运行时
设置仍选择适用的模拟路径。

## 构建和运行

在单独的目标目录中构建聚合配置：

```sh
cargo test --release --locked --features experimental-umamoe --target-dir target/experimental-umamoe
cargo build --release --locked --features experimental-umamoe --target-dir target/experimental-umamoe
```

选择单个组件：

```sh
cargo test --release --locked --features experimental-pacing-log --target-dir target/experimental-pacing-log
cargo build --release --locked --features experimental-pacing-log --target-dir target/experimental-pacing-log
```

向 `--features` 传入逗号分隔的列表以组合组件。使用该目标目录的 `release` 文件夹中的工作进程
或库。在运行测试之后构建发布
产物，以免测试库的 panic 配置
替换掉计划供使用的库。

例如，在 Windows 上运行聚合工作进程：

```powershell
Get-Content examples/v78-race.jsonl | .\target\experimental-umamoe\release\race_engine_rs_v2.exe
```

在 Linux 或 macOS 上：

```sh
./target/experimental-umamoe/release/race_engine_rs_v2 < examples/v78-race.jsonl
```

标准回归检查器也接受实验性构建：

```sh
python tools/check_accuracy_regressions.py --engine target/experimental-umamoe/release/race_engine_rs_v2.exe --report target/experimental-umamoe/accuracy.json
```

在 Linux 或 macOS 上省略 `.exe`。一个配置可能通过其单元测试，却无法通过
捕获比赛的回归测试；检查器保留其严格比较并
报告这些失败。见[测试](TESTING.md)和[准确性](ACCURACY.md)。

## 归属

实验性配速对数的范围缩减和拆分常数改编自 SunPro 的 `log10f` 实现。其版权、许可声明
和来源归属保留在 [pacing-log.txt](../licenses/pacing-log.txt)
和 [NOTICE](../NOTICE) 中。
