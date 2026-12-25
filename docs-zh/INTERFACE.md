# JSON-lines 接口

JSON 是默认输出。可选的[二进制回放接口](BINARY-REPLAY.md)
接受相同的请求，并以更低的输出成本返回精确的数值帧。

该二进制程序读取 stdin 直到 EOF，并为每个非空输入行输出一条紧凑的 JSON 回复，在每条回复后刷新。多行美化打印的 JSON 不是一个请求。不需要命令行模式标志。

使用 [global-race.jsonl](../examples/global-race.jsonl) 可获得带随附 `data/skill_data.json` 的结果与技能事件。省略 `skillData` 即可使用该表。提供 `skillData` 会为该请求替换整张表。

[v78 示例](../examples/v78-race.jsonl) 使用同一马群，带完整回放帧，并内嵌 v78 技能表。其[设置](../examples/v78-settings.json)
包含该版本技能文件的 SHA-256，作为 `dataSignature`。worker 会原样回显该字段而不验证它。[历史 v77 示例](../examples/v77-race.jsonl)
内嵌 `data/v70-skill-data.json`，该表早于 Grand Masters 与进化。

## 必填字段

| 字段 | 含义 |
|---|---|
| `seed` | 整数种子；重构的初始化需要有符号 32 位 |
| `courseId` | 随附 `data/course_data.json` 中的键 |
| `groundCondition` | Good（良）、Yielding（稍重）、Soft（重）、Heavy（不良） |
| `weather` | Sunny（晴）、Cloudy（多云）、Rainy（雨）、Snowy（雪） |
| `season` | Spring（春）、Summer（夏）、Autumn（秋）、Winter（冬）、Sakura（樱花） |
| `horses` | 马娘对象的非空数组，按可复现顺序排列 |

每匹马娘都需要数值型的 `speed`、`stamina`、`power`、`guts`、`wisdom`；
`strategy`（使用规范的 Nige（逃）、Senkou（先）、Sasi（差）、Oikomi（追）、Oonige（大逃））；以及
`distanceAptitude`、`surfaceAptitude`、`strategyAptitude`（S 至 G）。
即使解析接受别名/大小写变体，规范的跑法拼写对输出元数据也很重要。

可选的马娘字段包括 `mood`（默认 0，通常为 -2 至 +2）、
`gateIndex`（默认数组下标）、`popularity`（0）、`teamId`（0）、`charaId`（0）、
`fans`（0）、`careerWins`（0）、`teamRank`（0）与 `skills`（空）。
技能可以是 ID，或形如 `{"skillId":"123456","level":1,"isUnique":false}` 的对象。
使用已习得的技能 ID，包括未激活的被动、固有、继承技能与已完成的进化。每个升级只包含已习得的版本。引擎按所提供的配置原样接受。

`popularity` 是从 1 开始计数的赛前名次。正值具有权威性。
对于缺失或非正的值，引擎会估算马群顺序，跳过已提供的名次，并用闸位顺序打破平局。如果两匹提供的马娘名次都为第一，则跑法检查没有明确的人气第一。参见[名次如何影响技能](SKILLS.md)。

`teamRank` 接受非负 32 位整数。
0 表示无队伍加成。比赛加成为：第 1–5 名 +50，第 6–10 名 +30，
第 11–15 名 +20，第 16–20 名 +10，第 21 名起为 0。它作用于每个基础属性，在超过上限折半之后、心情（干劲）修正之前，包括技能抽选智力与队伍属性技能值。提供捕获的名次，而不是自己把加成加到原始属性上。单独的 `singleMode` 加成在调整后属性阶段仍为 +400。JSON worker 与预备好的 API 都支持名次。
非零名次有合成回归覆盖；官方生涯捕获验证，包括确切的档位边界，仍未完成。

## 可选请求字段

| 字段 | 默认值 / 用途 |
|---|---|
| `time` | midday（正午）；另有 morning（早晨）、evening（傍晚）、night（夜晚）、none（无） |
| `grade` | g1；支持的名称见 `parse_grade` |
| `isDirtGrade` | 可选的布尔覆盖 |
| `paddockGroundKnown` | true。当场地状态在人气确定之后才抽取时使用 false。比赛仍使用 `groundCondition` |
| `playerHorseIndex` | 0；阵容内的整数，控制玩家遥测 |
| `wisdomChecks` | true |
| `singleMode` | false；生涯调整后属性加成 |
| `skillData` | 与随附技能数据同形的替换表 |
| `dataSignature` | 在输出中回显，供调用方记账 |
| `includePopularity` | false。为每个结果添加 `popularity`、`popularityEstimated` 与 `estimatedMarkRanks` |
| `includeSkillEffects` | false。添加带发动时能力值的 `skillEffectEvents` |
| `traceConservePower` | 可选的布尔诊断时间线 |
| `retainAllFrames` | false；true 返回密集帧 |
| `experimentalRetailInitialization` | false；重构的初始化 |
| `experimentalRetailSections` | false；重构的区段，蕴含初始化 |
| `experimentalRetailRuntime` | false；重构的整个运行时，蕴含初始化 |
| `experimentalRetailStartup` | false；需要重构的运行时 |
| `experimentalRetailGeometry` | false；需要重构的运行时与标准闸位 |
| `experimentalLaterStaminaMechanics` | false；启用额外的近似机制 |
| `experimentalGrid` | 可选的 `{"columns":20,"rowSpacing":3.0}`，用于 21–120 匹马娘 |

标志选择模拟行为。几何需要该赛道的随附几何资产。超大闸位是自定义行为，没有官方超大马群基准测试。当请求中省略某项设置时，应用默认值。

## 独立比赛请求

在启动 worker 之前设置 `GLOBALSIM_RACE_THREADS`。默认值为 1。
使用 0 表示可用的逻辑 CPU，或使用 1 至 256 的整数。worker 会在启动时拒绝其他值。此设置适用于可执行文件。

发送多行 JSON，不要等待每一行的响应。在写入 stdin 的同时读取 stdout。worker 按输入顺序一次返回一条回复，包括错误。发送一行并等待回复的客户端可以保持 stdin 打开。它从额外的比赛线程中获益甚微。

每个 worker 线程保留自己最近一次的设置。这些线程共享不可变的随附技能定义。带 `skillData` 的请求使用其自身的定义。worker 限制排队请求的数量。随着线程增加，大型全帧响应仍可能使用更多内存。

## 种子采样

worker 接受三个采样键。它们在请求被读作比赛之前被移除。

| 字段 | 默认值 / 用途 |
|---|---|
| `seeds` | 缺失。非空数组：每个条目一条回复，按顺序排列，每条与单独发送该 `seed` 的请求相同 |
| `threads` | 1。共享一个 `seeds` 批次的线程数（1–256；0 使用每个核心） |
| `omitFrames` | false。true 省略 `frames`、`finishFrames`、`rawFrameCount`、`framesDownsampled` 与 `gateFrameNeeded`，并跳过捕获它们。二进制包随后携带零帧 |

失败的批次回复，包括超出正式版 32 位范围的种子，是位于该种子位置的 `{"error":...}` 回复，因此读取方总是每个种子收到一条回复。格式错误的采样键返回一条错误回复。worker 还会在最近一次设置（请求减去 `seed`）重复时将其保持预备好，因此只改变 `seed` 的单独请求也会复用它。每条回复与逐请求路径逐字节一致。

带 `seeds` 的请求使用其自身的 `threads` 设置。主写入方在输出下一行的回复之前，先原地输出该批次。
每个种子线程为每个批次预备一次阵容，并为每个种子重置模拟状态。当你只发送种子批次时，将 `GLOBALSIM_RACE_THREADS` 保持为 1。

## 回复

`results` 保留马娘数组的身份，并包含完赛/名次元数据；
`frames` 包含按时间索引的马娘观测。`skillEvents`、
`skillDetailEvents`、`skillTargetEvents`、`additionalTargetEvents`、
`competitionEvents` 与 `conservePowerEvents` 暴露受支持的事件。
`playerLastSpurtTime` 与 `playerHorseIndex` 描述玩家遥测。

使用 `includePopularity` 时，每个 `results` 行给出赛前名次以及它是否由 GlobalSim 填充。`estimatedMarkRanks` 包含三个从 1 开始计数的亮相圈名次，按速度、耐力、力量顺序排列。即使总体名次来自调用方，这些也始终是估算值。

每个可选的 `skillEffectEvents` 条目以从 0 开始计数的 `horseIndex`（按请求顺序）命名发动者。它包括数值型 `skillId`、从 0 开始计数的 `detailIndex` 与 `abilityIndex`、以秒为单位的发动时间 `t`、数值型能力 `type`、发动者以米为单位的 `distance`、缩放后的 `value` 与以秒为单位的 `duration`。负的持续时间保留永久效果哨兵值。这些是施放时的值，在受影响对象免疫或其他针对受影响对象的处理之前。按发动者、ID、detail 与时间与 `skillTargetEvents` 匹配，以检查受影响对象。
两种诊断选项都可与 `omitFrames` 一起使用。

版本字段描述输出行为。与官方捕获的比较见[准确度](ACCURACY.md)。
每个字段请查阅 [`lib.rs`](../src/lib.rs) 中的序列化块。

正常输出包括 `framesDownsampled`、`gateFrameNeeded` 与保留的完赛样本。编码回放数据的调用方不得第二次抽稀帧。在提供时，使用 `finishTimeRaw` 进行数值比较；四舍五入的显示时间与编码的场景值是单独的产物。

`finishTimeRaw` 是插值的已用时过线时间。`finishTime` 是包围它的模拟 tick 结束时间。两个字段都不应用 `FinishTimeCoef` 参数；需要显示时钟转换的消费者必须单独处理它。

可恢复的解析/构建错误返回 `{"error":"..."}`，处理继续。worker **不是加固过的验证边界**：某些无效输入，例如到达 `get_course` 的未知赛道，可能会 panic。Release 构建使用 panic=abort。集成时请验证用户输入、限制请求大小、检查进程退出并重启 worker。
