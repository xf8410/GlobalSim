# 测试

从仓库根目录运行命令。使用明确的引擎路径，以便验证器检查预期的构建。已发布的验证结果及其范围在[准确率与覆盖范围](ACCURACY.md)中说明。

## 构建与单元测试

Python 验证工具需要 NumPy（`python -m pip install numpy`）。

```sh
cargo test --release --locked
cargo build --release --locked
python -m unittest discover -s tests
```

在 Rust 测试之后构建发布版产物，以便验证二进制文件具有预期的发布版配置。要测试平台分配器而不是默认的 mimalloc 分配器：

```sh
cargo test --release --locked --no-default-features --lib
```

单元测试涵盖物理边界、技能状态、随机数消耗、排序、移动、回放编码和预备比赛隔离。实现快照测试防止意外的变化；它们与同官方比赛观测结果的比较是不同的。

## 采集比赛的回归测试夹具

```sh
python tools/check_accuracy_regressions.py --engine target/release/race_engine_rs_v2.exe --report target/accuracy.json
python tools/audit_validation_coverage.py --report target/coverage.json
```

在 Linux 或 macOS 上省略 `.exe`。默认的测试夹具目录是 `tests/fixtures/accuracy`。每个压缩的测试夹具都包含其输入和预期的官方观测结果。使用 `--fixtures path/to/fixtures` 选择另一个测试夹具集合。

默认检查器包括严格的事件顺序和完赛后观测结果。`--legacy` 选项选择一种较窄的比较，必须报告为不同的范围。报告将引擎和检查中所用的确切测试夹具文件绑定在一起。一个集中的测试夹具集合并不能确立整个语料的准确率。

## Worker 与预备库检查

使用涵盖不同赛道、技能、阵容和种子的 JSONL 输入。保留一个单独的已验证引擎作为基线。

```sh
python tools/check_worker_parity.py --engine path/to/candidate --baseline path/to/baseline --inputs path/to/races.jsonl --isolation --report target/worker-parity.json
python tools/check_replay_protocol.py --engine path/to/candidate --baseline path/to/baseline --inputs path/to/races.jsonl --isolation
python tools/check_seed_sampling.py --engine path/to/candidate --baseline path/to/baseline --inputs path/to/races.jsonl --report target/seed-sampling.json
python tools/check_race_threads.py --engine path/to/candidate -v
python tools/check_native_parity.py --library target/release/globalsim.dll --baseline path/to/baseline --inputs path/to/races.jsonl --isolation --report target/native-parity.json
```

在其他平台上对原生库使用 `libglobalsim.so` 或 `libglobalsim.dylib`。这些检查涵盖变化的输入、JSON 与二进制回放的一致性、串行和并发的种子批次、单独的句柄、重复运行、输出所有权，以及在无效请求之后恢复。比赛线程检查还比较混合输入的 JSON 和二进制输出，验证错误顺序，并检查交互式读取器在关闭 stdin 之前就能得到回复。计时检查见[批次基准测试](PERFORMANCE.md)。

有意的准确率修正可能改变输出字节。在将其归类为修复或回归之前，将该变化与其参照观测结果进行比较。仅字节相等并不能确立官方准确率。

## 重新检查冻结的数据集

对于一个单独准备的、不可变的验证包，将其数据集适配器与并行原生运行器一起使用：

```sh
python tools/recheck_pack.py --pack path/to/pack --adapter path/to/adapter.py --library path/to/candidate-library --output path/to/new-audit --workers 20
```

适配器将规范输入、参照观测结果和严格验证器绑定到一份已验证的清单上。每一次模拟都保留该包所请求的帧，并对其完整输出做哈希。只有相同且先前已验证通过的结果才能复用其结果；已变化的输出、先前的失败和可疑案例都会得到全新的严格比较。加上 `--force-strict` 可重新比较每一个案例。运行器保留每个 worker 的执行历史和已变化的数据包，在 worker 进程中隔离原生崩溃，并在完成时检查数据集成员资格。未完成的运行不是通过的审计。为每次运行使用一个新的输出目录，并将官方和第三方观测范围分开。

所保留的输入、完整的输出数据包和比较细节存储在每个 worker 的证据包中，每条记录之后都有校验和和刷盘。用 `python tools/audit_evidence.py path/to/audit/changed/worker.gsb --output path/to/extracted --case CASE_ID` 提取一个案例。对于被中断的 worker，`--recover-partial` 会提取不完整的尾随记录之前的完整记录。在运行器上使用 `--evidence-format files` 可得到单独的 gzip 和 JSON 文件。`python tools/check_audit_evidence.py` 检查往返、损坏检测以及进程中止之后的恢复。

摘要默认包括至多 100 个失败或可疑样本。设置 `--summary-detail-limit N` 可改变该上限，或使用 `0` 省略样本。`detailsTotal`、`detailsIncluded` 和 `detailsTruncated` 描述该样本；所有计数仍然涵盖完整的运行。`fullResultArtifacts` 指向完整的结果文件，每一个所保留的输入、数据包和诊断信息在证据包中仍然可用。

## 更广泛的验证

对于机制变化，保留种子、完整的马娘输入、赛道数据、运行时设置和参照观测结果。添加一个集中的回归测试和附近的边界案例，然后检查受影响的语料。将不可获得的观测结果与实际相符分开，并调查未解决案例以及先前通过的案例中的输出变化。

`tools/check_official_promotion.py` 检查测试夹具报告和完整语料审计收据的完整覆盖范围和新的官方失败：

```sh
python tools/check_official_promotion.py --baseline-fixtures path/to/baseline/fixtures.json --candidate-fixtures path/to/candidate/fixtures.json --inventory path/to/frozen/jobs.jsonl --baseline-practice path/to/baseline/audit --candidate-practice path/to/candidate/audit --report target/promotion.json
```

每个审计目录都提供 `config.json`、`jobs.jsonl`、`results.jsonl` 和 `summary.json`，包括引擎和数据身份。清单必须代表完整的预期比较范围。省略语料参数会提供一个测试夹具筛选，但使晋级门保持关闭。该命令报告其决定，并不发布或部署构建。

将[实验性功能](EXPERIMENTAL.md)的结果与默认构建的结果分开。使用相同的输入、输出模式和构建设置，独立地衡量[性能](PERFORMANCE.md)。
