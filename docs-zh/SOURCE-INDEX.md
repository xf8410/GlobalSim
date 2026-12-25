# 源码参考

当前生产源码的地图。从[架构](ARCHITECTURE.md)开始了解执行顺序，从[数学](MATHEMATICS.md)了解方程，从
[阵容机制](FIELD-MECHANICS.md)了解马娘之间的相互作用。

## 接口与执行

| 模块 | 职责 |
|---|---|
| [main.rs](../src/main.rs) | 命令行入口点和进程退出处理。 |
| [lib.rs](../src/lib.rs) | 请求解析、共享数据、阵容构建、输出元数据和工作进程执行。 |
| [api.rs](../src/api.rs) | PreparedRace 设置和每个种子的全新状态；自有的 Simulation 结果。 |
| [ffi.rs](../src/ffi.rs) | 线程限定的 C 句柄、数据包缓冲区、所有权和可恢复错误。 |
| [race_workers.rs](../src/race_workers.rs) | 并发比赛，工作进程回复有序。 |
| [seed_sampling.rs](../src/seed_sampling.rs) | 经验证的种子批次、预备设置的复用、持久线程和有序回复。 |
| [geometry_registry.rs](../src/geometry_registry.rs) | 单独提供的赛道几何的注册与查找。 |
| [json.rs](../src/json.rs) | JSON 解析、数值表示和序列化。 |

## 马娘、阵容与技能

| 模块 | 职责 |
|---|---|
| [race_solver_builder.rs](../src/race_solver_builder.rs) | 马娘属性、育成奖励、技能定义、触发条件和效果数值。 |
| [race_solver.rs](../src/race_solver.rs) | 马娘状态、技能生命周期、常规移动和竞争决策。 |
| [popularity.rs](../src/popularity.rs) | 估计缺失的人气排名并保留提供的排名。 |
| [race_field.rs](../src/race_field.rs) | 名单事实、排名、接收者、领跑基准马（pacemaker）选择和协调更新。 |
| [race_solver_retail.rs](../src/race_solver_retail.rs) | 详细的运行时更新、精度敏感的移动和积分。 |
| [race_field_retail.rs](../src/race_field_retail.rs) | 有序的详细阵容遍次、缓存/实时观察和重叠解决。 |
| [horse_types.rs](../src/horse_types.rs) | 马娘属性、跑法、适性和共享类型。 |
| [condition_parser.rs](../src/condition_parser.rs) | 条件表达式解析、组合和不可变表达式缓存。 |
| [activation_conditions.rs](../src/activation_conditions.rs) | 静态/动态谓词、有状态观察和抽样条件。 |
| [activation_sample_policy.rs](../src/activation_sample_policy.rs) | 抽样发动的距离窗口和抽签策略。 |
| [region.rs](../src/region.rs) | 符合条件的距离区间和区域操作。 |

## 物理与阵容机制

| 模块 | 职责 |
|---|---|
| [retail_initialization.rs](../src/retail_initialization.rs) | 有序的带种子初始化、起跑延迟、技能抽签和开局数值。 |
| [retail_physics.rs](../src/retail_physics.rs) | 详细的速度、加速度、HP、封堵和混合精度公式。 |
| [retail_lane.rs](../src/retail_lane.rs) | 可见性、缓存/实时超车目标、身体间隙、路线并列和横向移动。 |
| [retail_position_keep.rs](../src/retail_position_keep.rs) | 详细的位置保持（PM）模式、选定目标、差距和检查计时器。 |
| [retail_spurt.rs](../src/retail_spurt.rs) | 终盘冲刺候选的构建、可负担性、排序和重试。 |
| [retail_states.rs](../src/retail_states.rs) | 焦躁和下坡状态及其有序的随机抽取。 |
| [retail_geometry.rs](../src/retail_geometry.rs) | 赛道变换、插值和世界距离校正。 |
| [retail_geometry_assets.rs](../src/retail_geometry_assets.rs) | 嵌入式赛道几何资产选择。 |
| [retail_random.rs](../src/retail_random.rs) | 详细运行时的随机流以及整数/浮点抽取路径。 |
| [retail_sort.rs](../src/retail_sort.rs) | 详细运行时使用的比较排序和并列行为。 |
| [hp_policy.rs](../src/hp_policy.rs) | 耐力策略、消耗、恢复和常规终盘冲刺规划。 |
| [lane_selection.rs](../src/lane_selection.rs) | 常规车道选择和横向计算。 |
| [overtaking.rs](../src/overtaking.rs) | 超车目标、时机和记录的超越。 |
| [rushing.rs](../src/rushing.rs) | 常规焦躁状态和持续时间决策。 |
| [conserve_power.rs](../src/conserve_power.rs) | 受支持的蓄脚/释放账本和后备覆盖。 |
| [random_gen.rs](../src/random_gen.rs) | 常规 Rule30 随机生成器和派生流。 |
| [starting_grid.rs](../src/starting_grid.rs) | 闸位坐标、闸位标识和自定义起跑网格布局。 |
| [course_data.rs](../src/course_data.rs) | 赛道元数据、条件和速度阈值修正。 |
| [race_parameters.rs](../src/race_parameters.rs) | 参数加载和类型化运行时设置。 |
| [stadium_score.rs](../src/stadium_score.rs) | 记录的领跑跑法和焦躁观察。 |

## 回放输出

| 模块 | 职责 |
|---|---|
| [replay_frames.rs](../src/replay_frames.rs) | 连续数值帧、抽稀、完赛样本以及马娘/封堵者重映射。 |
| [binary_replay.rs](../src/binary_replay.rs) | 无损 GSIMRP01 数据包编码。 |
| [replay_worker.rs](../src/replay_worker.rs) | 针对符合条件的全帧请求的可选 JSON 编码助手。 |

## 工具与绑定

| 工具 | 用途 |
|---|---|
| [native_engine.py](../tools/native_engine.py) | 预备原生 API 的 Python 绑定。 |
| [replay_protocol.py](../tools/replay_protocol.py) | 二进制数据包读取、帧视图和输出比较。 |
| [check_accuracy_regressions.py](../tools/check_accuracy_regressions.py) | 严格的官方夹具比较。 |
| [check_binary_accuracy.py](../tools/check_binary_accuracy.py) | 二进制回放观察检查。 |
| [audit_validation_coverage.py](../tools/audit_validation_coverage.py) | 夹具观察和分支覆盖清单。 |
| [validation_inputs.py](../tools/validation_inputs.py) | 捕获输入的预检和完整性检查。 |
| [validation_contract.py](../tools/validation_contract.py) | 输入感知的输出结构和一致性检查。 |
| [validation_runner.py](../tools/validation_runner.py) | 有界的引擎执行和恢复。 |
| [check_worker_parity.py](../tools/check_worker_parity.py) | 持久工作进程比较和隔离。 |
| [check_replay_protocol.py](../tools/check_replay_protocol.py) | JSON/二进制一致性和协议检查。 |
| [check_seed_sampling.py](../tools/check_seed_sampling.py) | 种子批次、输出模式、并发和错误处理。 |
| [check_native_parity.py](../tools/check_native_parity.py) | 原生/工作进程一致性、所有权和句柄隔离。 |
| [check_career_team_rank.py](../tools/check_career_team_rank.py) | 合成队伍排名等价性和验证。 |
| [build_pgo.py](../tools/build_pgo.py) | 配置文件引导的编译器训练和构建。 |
| [train_native.py](../tools/train_native.py) | 预备库配置文件训练。 |
| [benchmark.py](../tools/benchmark.py) | JSON 工作进程延迟。 |
| [benchmark_replay.py](../tools/benchmark_replay.py) | 成对的 JSON/二进制工作进程延迟。 |
| [benchmark_native.py](../tools/benchmark_native.py) | 预备 Python 绑定和工作进程延迟。 |
| [benchmark_throughput.py](../tools/benchmark_throughput.py) | 独立工作进程吞吐量。 |

[C 头文件](../include/globalsim.h)定义导出的句柄和指针
生命周期。[prepared_race.rs](../examples/prepared_race.rs)演示 Rust
集成；[benchmark_prepared.rs](../examples/benchmark_prepared.rs)
测量自有的数值帧或二进制数据包。

## 数据与回归用例

- [赛道定义](../data/course_data.json)和[赛道几何](../data/course_geometry)。
- [运行时参数](../data/global_parameters.json)和[参数参考](PARAMETERS.md)。
- [捆绑的赛马娘国际服（Global）技能](../data/skill_data.json)和[历史基准技能](../data/v70-skill-data.json)。
- [起跑网格](../data/starting_grids.json)。
- [官方回归夹具](../tests/fixtures/accuracy)和[测试指南](TESTING.md)。

将 [global-race.jsonl](../examples/global-race.jsonl) 与捆绑的技能一起使用。
[v78 示例](../examples/v78-race.jsonl)嵌入 v78 表并启用
完整回放。[v77 示例](../examples/v77-race.jsonl)保留
历史基准输入。
