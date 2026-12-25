# 比赛数学

这些是实现方程，并不声称每个操作都是官方服务器的方程。距离为米，时间为秒，速度为 m/s，加速度为 m/s²。HP 是模拟器的耐力资源，不是距离。车道（横向位置）坐标使用赛道宽度单位。令 `D` 为赛道长度；`S,T,P,G,W` 是调整后的速度、耐力、力量、根性和智力。`clamp(x,a,b)` 限制 x。确切的浮点操作顺序位于链接的源码中。

## 1. 原始、基础与调整后属性

在 [`race_solver_builder.rs`](../src/race_solver_builder.rs) 中：

```text
overcap(x) = x                         if x <= 1200
             1200 + (x - 1200)/2       otherwise
moodFactor = f32(10000 + 200*clamp(mood,-2,2)) * f32(.0001)
base(x) = clamp(f32(f32(overcap(x)) + teamBonus)*moodFactor, 1, 2000)
careerBonus = 400 if singleMode else 0
S = clamp(baseSpeed*courseModifier + groundSpeed + careerBonus, 1, 2000)
T = clamp(baseStamina + careerBonus, 1, 2000)
P = clamp(basePower + groundPower + careerBonus, 1, 2000)
G = clamp(baseGuts + careerBonus, 1, 2000)
W = clamp(baseWisdom*strategyAptitude + careerBonus, 1, 2000)
```

当 `teamRank` 省略/为零时，`teamBonus` 为零。正排名使用第一个严格大于的 `race_single_mode_team_status` 阈值：6 → 50，11 → 30，16 → 20，21 → 10，26 → 0，99999 → 0；未匹配的排名给出零。这是比赛属性查表，与育成毕业奖励分开。该奖励影响全部五项基础属性、技能条件基础属性、智力抽选、队伍属性总和以及蓄脚（力量温存）的基础组成部分。已保存的原始属性保持不变。这些排名规则有合成覆盖；其确切边界仍需要官方育成捕获。

奇数超出属性保留半点。例如，心情 +2 时原始值 1201 在后续调整之前变为近似 1200.5 × 1.04 = 1248.52；引擎使用 float32 主数据倍率系数，而不是确切的十进制运算。原始属性条件和特殊的蓄脚输入与这些调整值分开。对于速度，将 float32 基础属性和赛道系数在更宽的运算中相乘，加上场地调整和育成奖励，然后将组合值存储为 float32。智力同样在其 float32 存储之前结合其跑法适性乘积和育成奖励。中间存储可能使调整后属性跨越指数边界并改变后续移动。

初始根性/智力结果排名比较受限的调整后属性。当 `abs(a-b) < max(1e-6 * max(abs(a),abs(b)), 8 * min_subnormal_f32)` 时，值 `a,b` 并列；该比较使用 float32 运算，并以马娘身份打破并列。否则较大的属性排名靠前。`raw_stamina = rawStamina*moodFactor`；蓄脚输入是 `base(rawPower) + max(rawPower-1200,0)/2`。

对于每个非零的赛道指定阈值属性 x，当 x <= 300 时贡献为 .05，当 x <= 600 时为 .10，当 x <= 900 时为 .15，当 x <= 2000 时为 .20，否则为 0。从 float32 的 1 开始，按顺序加入每个贡献除以非零指定属性的数量。没有指定属性意味着 1。见 [`course_speed_modifier`](../src/course_data.rs)。

场地状况按良、稍重、重、不良排序：

| 调整 | 良 | 稍重 | 重 | 不良 |
|---|---:|---:|---:|---:|
| 草地速度 | 0 | 0 | 0 | -50 |
| 泥地速度 | 0 | 0 | 0 | -50 |
| 草地力量 | 0 | -50 | -50 | -50 |
| 泥地力量 | -100 | -50 | -100 | -100 |

当请求时，育成 +400 在普通调整之后适用于所有参赛者。它不会改变已保存的原始属性。绿技能和运行时属性效果有其自己的发动/接收者生命周期；并非所有预先计算的默认路径量都会在较晚的属性变化之后重新计算。

## 2. 阶段与跑法

赛道有 24 个区段。边界是第 4 区段（D/6）、16（2D/3）、20（5D/6），然后是终点。重建路径在 float32 中计算 `section=D/24` 并乘以 4,16,20。直接计算分数可能以不同方式舍入。缓存的 AI 阶段和当前位置速度表阶段在跨越时是不同的概念。

默认阶段系数，序盘/中盘/终盘：

| 跑法 | 速度系数 | 加速度系数 | HP 系数 |
|---|---|---|---:|
| Nige / 逃 | 1 / .98 / .962 | 1 / 1 / .996 | .95 |
| Senkou / 先 | .978 / .991 / .975 | .985 / 1 / .996 | .89 |
| Sasi / 差 | .938 / .998 / .994 | .975 / 1 / 1 | 1 |
| Oikomi / 追 | .931 / 1 / 1 | .945 / 1 / .997 | .995 |
| Oonige / 大逃 | 1.063 / .962 / .95 | 1.17 / .94 / .956 | .86 |

重建路径从 `global_parameters.json` 读取相应的 Start/Middle/End/Last 数组；速度表值是百分比并乘以 .01。[参数参考](PARAMETERS.md)包括每个捕获值。

按等级顺序 **S,A,B,C,D,E,F,G** 的适性倍率：

| 用途 | 倍率 |
|---|---|
| 距离，速度 | 1.05, 1, .9, .8, .6, .4, .2, .1 |
| 场地，加速度 | 1.05, 1, .9, .8, .7, .5, .3, .1 |
| 距离，加速度 | 1, 1, 1, 1, 1, .6, .5, .4 |
| 跑法，智力 | 1.1, 1, .85, .75, .6, .4, .2, .1 |

## 3. 速度与加速度

[`race_solver.rs`](../src/race_solver.rs) 定义了常规说明性方程：

```text
B = 20 - (D - 2000)/1000
lateBonus = sqrt(500*S)*distanceSpeedAptitude*.002
baseTarget = B*stylePhaseSpeed + (late phase ? lateBonus : 0)
maxSpurt = (lateBaseTarget + .01*B)*1.05
           + lateBonus + (450*G)^.597*.0001
baseAcceleration = K*sqrt(500*P)*stylePhaseAcceleration
                   *surfaceAccelerationAptitude*distanceAccelerationAptitude
K = .0004 uphill, .0006 otherwise
```

例如 D=2000 给出 B=20。当 S=1000 且距离适性为 A 时，lateBonus 约为 1.4142 m/s；先的终盘基础约为 20.9142 m/s。这不是最终速度：配速、坡度、区段变化、技能、HP 和封堵仍适用。

重建的 [`retail_physics.rs`](../src/retail_physics.rs) 读取系数，而不是硬编码上述十进制近似。其目标速度流水线为：

```text
target = (base + sectionVariation)*paceMultiplier + forceIn
target = ordered_add(target, active target-speed modifiers)
if movingLaneSkill: target += sqrt(clamp(P,1,2000)*.0002)
if uphill: target -= slope*(UpSlopeAddSpeedVal1/clamp(P,1,2000))
if downhill mode: target += DownSlopeAddSpeedVal1 + abs(slope)/DownSlopeAddSpeedVal2
target += spotStruggleTerm
target += otherLateBonus
if HP depleted: target = minimumSpeed
target = clamp(target, TargetSpeedMin, 30)
```

最低值是 `B*MinSpeedRate + sqrt(G*MinSpeedGutsCoefSqrt)*MinSpeedGutsCoef`。起跑冲刺使用第一项作为其阈值。前方封堵者使用 `r=clamp(gap/FrontBlockDistanceGap,0,1)` 和 `max(minimumSpeed, blockerSpeed*(rateMin+r*(rateMax-rateMin)))` 单独限制速度。

重建的加速度按该顺序将力量平方根、坡度系数、场地适性、距离适性和跑法/阶段系数相乘，加入有序的普通技能修正，然后是决斗奖励和蓄脚（力量温存）奖励，在起跑冲刺期间加入 StartAccelAdd，并以 0 为下限。每个修正加法舍入为 float32；当最后两个奖励重叠时，交换它们可能改变移动。默认阶段减速度值为 -1.2, -.8, -1 m/s²。朝向目标的加速、从过高速度的减速和瞬时当前速度效果是不同的操作。

## 4. HP 与耐力消耗

见 [`hp_policy.rs`](../src/hp_policy.rs) 和 `retail_physics.rs`。普通模型中的初始 HP 是 `D + .8*T*styleHpCoefficient`。重建形式在 float32 存储之前保留双精度中间乘积/总和，并使用捕获的 `HpInitialVal1` 和 `HpMaxCoef*`。

确切的参数化消耗方程为：

```text
gap = (currentSpeed-B) + SpeedGapParam1
lossPerSecond = gap² / SpeedGapParam1Pow * HpDecBase * stateRate * groundRate
if phase >= 2:
    lossPerSecond *= 1 + HpGutsCoef / sqrt(G*HpGutsCoefSqrt)
lossThisTick = lossPerSecond * effectiveDt
```

草地的场地速率为 1,1,1.02,1.02；泥地为 1,1,1.01,1.02。状态速率选择器区分普通奔跑、放缓、焦躁、前方竞争以及焦躁加竞争（包括大逃变体）。下坡乘以所选速率。当实现选择其组合条目时，不要将独立的焦躁和竞争速率相乘。恢复/消耗技能通过其效果接收者改变 HP；负恢复是一种消耗，不是成功治疗发动的证据。

## 5. 终盘冲刺规划

普通 HP 策略和重建搜索是不同的算法。后者在 [`retail_spurt.rs`](../src/retail_spurt.rs) 中完整指定：

1. 将剩余距离预算为 `max(D-position-60,0)`。
2. 如果 HP 无法支付 `remaining/baseSpeed * consumption(baseSpeed)`，返回失败结果 4。如果最大速度可负担，立即开始（结果 1）。
3. 否则以 30 m 增量向下搜索冲刺距离。每个候选方案支付 `slowTime*baseCost + fastTime*sprintCost`，且必须在 D-100 之前开始。
4. 以 .1 m/s 步长降低速度，两个单独的循环限制为 101 次尝试。没有可行候选方案给出结果 8。行程时间是 float32。将正常配速成本 `slowTime*baseCost` 存储为 float32，然后在加上双精度 `fastTime*sprintCost` 乘积之前将其加宽。将该更宽的总和与当前 HP 比较。此舍入点可以在 HP 边界准入或拒绝计划，即使随机抽取不变，也能改变可行计划的顺序。
5. 按基于将 `(timeA-timeB)*10000` 截断为整数的比较对可行候选方案排序。排序实现/并列很重要。
6. 按排序顺序，当 [0,100) 中的整数抽取严格小于 `15+.05*W` 时接受；如果全部失败，使用最后一个候选方案（结果 2）。

恢复可以标记重试待处理。较晚不成功的重试不会抹除有效的现有计划；开始保留由 `SpurtState::update` 处理。

## 6. 积分、几何与完赛时间

常规移动使用求解器的 velocity-Verlet 式序列；重建路径有意将中间速度和移动值舍入为 float32。在复现轨迹时，见 `step_forward` 和 `step_forward_retail`，而不仅仅是目标方程。

启用几何时，采样的赛道变换将纵向距离和横向位置映射到世界位置。实际世界位移可以限制允许的赛道前进。车道宽度、弯道/坡度路段、四元数插值和舍入影响修正；赛道距离不仅仅是世界向量长度。[`retail_geometry.rs`](../src/retail_geometry.rs) 和捆绑的赛道几何提供那些操作和资产。

对于相邻 tick 位置 x0 和 x1 之间的跨越：

```text
finish = frameTime - clamp((x1-D)/(x1-x0),0,1)*dt
```

只有实际相邻的跨越 tick 有效。在下采样的回放帧之间插值会改变答案。完赛时间误差、确切名次一致性和逐帧位置一致性衡量不同的属性。

工作进程将此插值跨越暴露为 `finishTimeRaw`，将包含 tick 结束暴露为 `finishTime`。它不会将 `FinishTimeCoef` 应用于任一字段；任何显示时钟转换都属于消费者。

## 7. 精度与边界

运行时是混合精度的。基础目标速度、最低速度、封堵速率、冲刺速度、初始 HP、加速度、坡度修正和冲刺可行性有明确的 float32 存储边界和更宽的中间表达式。确切的表达式顺序在 `retail_physics.rs` 中。

默认决斗退出比率加宽已存储的 HP 值，并在双精度中比较 `remainingHP / maximumHP < 0.05`。官方回放 HP 是量化的，因此比较确立的是观察到的行为，而不是每个隐藏的 HP 位。

默认领先竞争进入截止点是 `6 * (D / 24)`，保留小数米。向下取整截止点可能拒绝位置低于小数边界的参与者。进入比较严格为 `position < cutoff`。

对于内侧超车走廊，令 `L` 为马娘的 float32 车道，`C = 0.04444444924592972f` 和 `S = 0.0555555559694767f`。将这些已存储值加宽为 float64，评估 `L - C - S` 和 `L + C - S`，然后将每个完成的边界存储为 float32。同伴车道与那些舍入边界进行包含性比较。先舍入 `L +/- C` 是不同的操作。

超车路线成本是 `abs((ownerLane - candidateLane) * weight * skillWeight)`，每个乘积存储为 float32。内侧权重在阶段 0 为 100，在阶段 1 为 1，在较晚阶段为 `1.149999976158142f`；外侧权重为 1。适用的车道偏好权重为 1.5，否则为 1。确切的成本并列还取决于缓存的目标位置、身体间隙和障碍物侧方向，如[全场机制](FIELD-MECHANICS.md)中所述。

几何插值保留未舍入的 x/z 差。弯道结束处理、坡度修正之后的 Spot Struggle 奖励以及技能持续时间延长顺序可能影响边界结果。冲刺可负担性使用第 5 节指定的混合精度正常成本存储和更宽总和。已完赛的马娘最低速度为 5 m/s。仍在比赛的耗尽马娘被已完赛的马娘封堵时，可以解析为目标最低值 13 m/s；这与已完赛马娘的最低值 5 不同。
