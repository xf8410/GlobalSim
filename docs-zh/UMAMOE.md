# 将 GlobalSim 与 uma.moe 进行比较

采集器会准备合成的参赛阵容，通过可见的构建代码（build-code）对话框逐个导入，并在
[uma.moe 比赛模拟器](https://uma.moe/simulator/race)上使用 **Run** 和 **Download data**。这些工具不需要 API 密钥。网站检查和登录都留在浏览器中进行。
仅在获得许可的情况下使用该服务，并尊重其限制。

## 离线准备队列

在仓库根目录下使用 Python 3.10 或更新版本运行。

```powershell
python tools/umamoe_batches.py --all-evolutions
```

这会适配本地的 GlobalSim Race Collection Helper 0.4.8，它来自
`../UmamusumePS/tools/umamoe_browser_helper`。如果它位于其他位置，请向打包器和 Playwright 运行器传入
`--source PATH`。原始助手及其之前的队列保持不变。该命令会打印解包后扩展的路径，并在该文件夹旁写入一个 ZIP 和一张构建代码表。
它绝不会联系该网站。

默认探针集包含 20 个 9 匹马娘的阵容。`--all-evolutions`
会针对这张赛马娘国际服（Global）表将其扩展为 49 个阵容。每个阵容请求 1,000 场比赛，
因此请预留数 GB 空间。使用 `--runs 10` 进行小规模试点。初始
阵容比较的是同一个 Grand Masters 技能单独使用、与一个被动技能一起使用，以及与一个固有技能一起使用的情况。其他阵容测试从 0 到 22 的技能数量、排名第三
与第四、最受欢迎马娘的跑法、依赖排名的抽签、
差距奖励以及进化条件。确切的马娘和赛道见[生成器](../tools/umamoe_batches.py)。

要在本地运行相同的阵容设计，而不使用任何浏览器或旧助手，
请构建 GlobalSim 并运行探针套件。它使用连续的本地种子。
网站则生成其自己抽样的种子。

```powershell
cargo build --release --locked
python tools/check_global_skills.py --engine .\target\release\race_engine_rs_v2.exe --sweep --report .local\local-skills.json
```

## 使用一种浏览器方法采集

**Chrome 扩展。**在 Chrome 的扩展页面中，启用开发者模式，
并对打印出的 `extension` 文件夹使用 **Load unpacked**。在它自己的窗口中选择
模拟器。从工具栏打开 **GlobalSim skill probes**，启用 **Continue remaining lobbies automatically**，并选择
**Prepare and run**。助手会检查显示的阵容和
导出的输入。它会在出现错误、切换标签页或验证问题时停止。
导出内容位于 `Downloads/UmamoeRaceExports/<queue label>` 下。在运行另一批之前，请查看
保存的报告。

**Playwright。**将此替代方法与 Python Playwright 包
和已安装的 Chromium 测试浏览器一起使用。它通过一个专用的、可见的 Chromium 配置文件运行同一个助手。它不会导入 Chrome 或
Codex 的 cookie。请让该配置文件远离版本控制。使用打包器打印出的路径来设置 `$ext`。

```powershell
$ext = (Resolve-Path .local\umamoe\GlobalSkills-36aeae8f175c\extension).Path
$out = Join-Path $HOME 'Downloads\UmamoeRaceExports\GlobalSkills-36aeae8f175c'
python tools/run_umamoe_batches.py $ext --out $out
python tools/run_umamoe_batches.py $ext --out $out --run
```

第一条命令检查该包并统计之前的结果，而不
打开浏览器。第二条命令仅为待处理的阵容打开网站。
它会等待你解决任何可见的通知或验证检查。
每个队列使用单个采集器。要在当前作业后暂停，请在导出目录中创建一个名为 `STOP` 的文件。将其删除即可恢复。

运行器会在重启时跳过每个已保存的 `simulation-<job>.json` 之前先验证它。一个 `.started` 文件记录运行意图。如果一次运行
被中断，请在决定是否重新运行之前检查其报告和任何 `.partial` 文件。采集器绝不会自动重复
一次不确定的提交。Chrome 扩展有其自己的进度存储。
在采集途中切换方法可能会导致重复提交。

`python tools/check_umamoe_browser.py` 会在禁用网络的情况下，针对一个本地页面测试 Playwright 路径。它检查两种存储模式、
恢复、一个损坏的存档、一个浏览器通知以及一份不匹配的报告。

## 保存更小的比较文件

对于未来的 Playwright 运行，添加 `--compact` 可将每份新报告保存为
`simulation-<job>.json.gz`。浏览器仍会下载一份完整报告。
采集器会验证输入和计数，写入紧凑副本，
将其读回并比较其内容，然后才丢弃临时
下载。请为浏览器和当前文件的暂存副本预留空间。默认保留完整 JSON。两种模式在
重启时都能识别已完成的文件。

```powershell
python tools/run_umamoe_batches.py $ext --out $out --run --compact
```

对于现有的下载内容，包括来自 Chrome 的文件，请向离线比较传入 `--compact-dir`。这会让每个原始文件保持原位，并
按面板摘要（panel digest）命名新存档。第二条命令直接检查
这些存档。

```powershell
python tools/compare_umamoe.py $out --engine .\target\release\race_engine_rs_v2.exe --compact-dir .local\compact --report .local\from-originals.json
python tools/compare_umamoe.py .local\compact --engine .\target\release\race_engine_rs_v2.exe --report .local\from-archives.json
```

紧凑文件保留完整的输入、引擎构建、样本计数、
返回的种子、闸位、存在时的干劲、完赛顺序、所用时间
以及带有效果的原始技能事件。它们省略回放图形和
其他遥测数据。对于移动或帧分析，请保留完整导出。
压缩可节省磁盘空间。它不会改变网站验证、
网络流量或运行了哪些阵容。可见的摘要无法
转换为逐场比赛的存档。

对于 12 月检查中的四份完整导出，191,329,162 字节的
JSON 变成了磁盘上的 2,879,334 字节。重放这些存档重现了
2,021 场比赛的全部比较计数和差异。节省量取决于
阵容和技能事件的数量。

## 当下载需要提示时使用保存的摘要

该包在扩展旁包含 `codes.html`，其中每个合成阵容都有一个可复制的构建代码。这些代码也可以在
已经登录的浏览器中使用。加载一个代码会替换当前阵容。
选择 **Run one race** 可测试一个特定种子。一个编号样本使用
网站自己的种子。

12 月的比较使用了一份完整导出和 48 份可见报告。操作员可以通过 **Results**、每匹马娘的技能
表以及 **Setup, clocks and engine** 捕获一份报告。保持显示的输入（包括
种子）不变。可见摘要存储聚合计数。它无法
恢复单个种子、确切的发动时间或目标掩码。

对于保存的摘要，将 `$out` 指向队列的导出文件夹。将
`$master` 设置为提供技能名称的已安装赛马娘国际服（Global）`master.mdb` 的路径。使用上面创建的本地扫描报告。

```powershell
python tools/compare_umamoe_summaries.py "$out\visible" --master $master --sweep .local\local-skills.json --out .local\skill-comparison
```

读取器期望在 `gm-test` 对照之后，每个阵容都有一个 `visible/<job>-1000.json`。它写入 `skill-comparison.csv` 和 `summary.json`。
CSV 报告的百分点差异为 GlobalSim 减去
网站。正值意味着本地发动更多。样本是独立的。
标准化差异使用合并标准误。CSV 还
报告发动率（`activationP`）和马娘胜率（`winP`）的双侧 Fisher 精确 p 值。这些将
发生该事件的比赛数与未发生的比赛数进行比较。它们
假设样本独立。每匹马娘在其所有技能行上都有相同的胜率。在 `summary.json` 中，`screening` 对该测试按每匹马娘计数一次，并为每个发动行计数一个单独的测试。它标记
小于或等于 0.05 除以该比较中测试总数的数值。
将这些用作重放检查的线索。稀有触发可能
仍因观察太少而无法检测出差异。

一份可见报告具有以下键。

| 键 | 值 |
|---|---|
| `job`, `runs`, `build` | 该阵容的队列 ID、样本计数以及完整显示的引擎构建 |
| `input` | 来自报告设置部分的 JSON |
| `field` | 按马娘输入顺序排列的每个结果行的无障碍文本，从详情按钮开始 |
| `details` | 每匹马娘一个对象，包含 `counts`（已发动技能 / 已学技能）、`rows`（无障碍技能表行）、`labels`（技能描述）和 `procs`（可选备注） |
| `clock` | 显示的回放时间（如果有） |

示例见[解析器测试](../tests/test_umamoe_summaries.py)。
在六个计数阵容中，捕获 Grand Masters 行及其完整
描述。这些阵容中其余的技能是不发动的填充技能。
其他阵容需要所有技能行。比较会在报告差异之前检查原始
阵容、本地输入摘要、马娘顺序、样本计数、发动
总数和获胜总数。一份保存的可见报告
会阻止 Playwright 采集器再次提交同一阵容。
完整导出比较仍将其计为缺少一份完整导出。

### 检查更大的本地样本

要在不向网站提交更多作业的情况下调查差异，
请选择一组单独的本地种子。以下命令对相同的 49 个输入中的每一个使用 10,000 个
本地样本。该比较使用 48 份
各含 1,000 场比赛的网站摘要。额外的本地运行使
原始网站的样本量和不确定性保持不变。

```powershell
python tools/check_global_skills.py --engine .\target\release\race_engine_rs_v2.exe --sweep --resample 10000 --report .local\resample.json
python tools/compare_umamoe_summaries.py "$out\visible" --master $master --sweep .local\resample.json --resampled --out .local\resampled-comparison
```

工作进程将阵容索引 `i` 的额外本地样本从
`100000000 + 1000000 * i` 开始计数，并将对照计为零。它测试
原始阵容和每个新种子。在 CSV 中，`siteSamples` 和
`localSamples` 给出发动和获胜的分母。
`localProcs` 计数发动次数，包括重复发动。`localStdMetres`
是本地发动距离的样本标准差，
当可用事件少于两个时为空。

新的本地比较重用原始网站计数。将两次
比较视为相互关联。要调查持续存在的差距，请重放相同的
种子，或在相同条件下比较一场已记录的比赛。

## 离线比较保存的报告

```powershell
python tools/compare_umamoe.py $out --queue $ext --engine .\target\release\race_engine_rs_v2.exe --report .local\comparison.json
```

离线比较接受 `simulation-*.json` 和
`simulation-*.json.gz` 文件或目录。它处理每份报告最多 10,000 个
样本。一项测试在一个存档中将一个 1,000 场比赛的面板重放了十次，
并验证了每个聚合计数。重复的种子不会增加
独立观察。采集器仍将每个作业限制为 1,000 场比赛。对于无关的导出，省略 `--queue`。使用队列时，比较
会检查每个阵容的输入和计数，报告缺失的作业，并在
数据缺失或被拒绝时以非零状态退出。重复的面板只计数一次。

比较为每个面板启动一个本地工作进程。它将相同的闸位
和干劲分配分组为种子批次。独立的分配并行运行。
报告保留每个样本在原始文件中的索引。
使用 `--threads N` 设置工作进程数量。默认值为 6。使用 0 表示所有
可用的逻辑 CPU。`check_global_skills.py` 上的同一选项设置
`--sweep` 的种子工作进程数量。

每份 schema-5、report-v2 导出都使用其返回的种子、
闸位分配和干劲进行重放。对于较旧的固定干劲报告，输入
提供缺失的干劲数组。缺失的随机干劲是一个错误。
比较使用模拟时钟上源优先（source-major）的 `report.telemetry.finish_seconds`
数组。`finish_order` 按名次顺序列出马娘索引。它还比较施放者、技能、详情、发动
时间、能力、数值、持续时间和接收者掩码。空的发动行
在原始计数中仍然可见。见[实测结果](ACCURACY.md)。

请对下载的报告和 Chromium 配置文件保密。比较
输出包含聚合计数和有限的不匹配示例。将
模拟器构建与任何结论一起记录，并在可用时对照游戏捕获内容确认机制。
