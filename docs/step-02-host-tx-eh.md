# Step 02-01｜C2M Host TX Eye Height（EH）at TP1a

> 专题：IEEE 802.3ck 一致性测试  
> 当前阶段：Step 02 — C2M TX  
> 当前测项：Host TX eye height EH at TP1a  
> 目标文件：`docs/step-02-host-tx-eh.md`  
> 证据状态：判据值与主要测量口径已交叉确认；若干实现细节仍待核

## 1. 范围与结论先行

本项只回答一个问题：在 IEEE 802.3ck 的 400GAUI-4 C2M 接口中，host TX 在 TP1a 处的 eye height（EH）如何测量、如何判读，以及 `EH ≥ 10 mV` 这一线索是否成立。

结论如下：

- **EH ≥ 10 mV 成立。** Keysight 的 802.3ck C2M host TX MOI 明确把 host output eye height 的最小值列为 10 mV；Tektronix 的 400GAUI-4 C2M module TX 资料在区分 host 与 module 时，也把 host EH 列为 10 mV。[S1][S2]
- **观察点是 TP1a，不是 host 芯片引脚，也不是模块输入端。** TP1a 是 host compliance board（HCB）一侧的测试参考面；信号先经过 host 板与 HCB 的受控通道，再进入测试夹具和示波器。[S2][S3]
- **EH 不是原始眼图的直接垂直开口。** 它是在参考接收机均衡之后，根据 PAM4 三只眼在 10⁻⁵ 眼缘概率下得到的最小垂直开口。[S1][S3][S4]
- **受测主路码型为 PRBS13Q。** Keysight MOI 与 Tektronix C2M 资料均以 PRBS13Q 作为 host TX 眼图类测项的受测码型。[S1][S2]
- **EH 与 VEC 是同一参考接收机设置下的两个不同判据。** EH 用 mV 表示绝对垂直开口；VEC 用 dB 表示相对眼闭合。EH 合格不能代替 VEC 合格，反之亦然。[S1][S3]

本文只使用公开资料。IEEE 802.3ck 出版原文未被绕过或直接引用；涉及 Annex 120G 条文结构、表号和参数的内容，均来自公开的 IEEE 工作组材料、评议记录或厂商 MOI，并按二手总结处理。

## 2. 判据意识四问

| 问题 | 本项答案 |
|---|---|
| 测谁 | 400GAUI-4 C2M host 的 TX 输出；DUT 边界止于 host 与 HCB 的合规测试界面 |
| 给什么激励 | 受测 lane 主路使用 PRBS13Q；其余 lane 按测试配置运行串扰码型 |
| 在哪观察 | TP1a 参考面，经 HCB、测试夹具/线缆进入示波器，再经参考接收机均衡与统计眼处理 |
| 哪条判据定通过 | 每条 lane 的三眼最小 EH 均须满足 EH ≥ 10 mV |

### 2.1 测谁：DUT 边界与 TP1a

本项的 DUT 是 **host TX**，不是 module TX，也不是完整 C2M 链路。

沿用上一轮已确认的测试点关系：

- host TX：TP1a
- host RX：TP4a
- module TX：TP4
- module RX：TP1

TP1a 位于 host 一侧的合规测试参考面。实际采集时，host 输出经 host 板走线、连接器界面和 HCB 到达 TP1a，再由测试夹具、线缆和示波器采集。Tektronix 的 C2M 资料把 TP1a 描述为 host TX 的合规测试点，并说明 host 眼图在 HCB 输出侧评价。[S2]

因此，TP1a 处的波形已经包含 host 板与 HCB 通道的影响。不能把芯片封装引脚、板上探针点或模块输入端的眼图直接当作 TP1a 结果。

还要注意：

- HCB 不是任意转接板，其通道损耗、回波和连接器界面属于测试条件的一部分。
- 示波器输入端看到的是经夹具传输后的波形；报告应说明是否做了夹具去嵌入、通道嵌入或参考面校正。
- 若报告只写“host TX eye height”，却没有写 TP1a、HCB 和参考面处理，不能视为证据完整的 120G EH 结果。

### 2.2 给什么激励：PRBS13Q 与串扰配置

受测 lane 的 TX 主路使用 **PRBS13Q**。Keysight MOI 对 host output eye height 的测试配置明确写为 PRBS13Q；Tektronix 的 C2M 资料也把 PRBS13Q 用于 TX 眼图与 VEC 类测量。[S1][S2]

这里需要区分两个层面：

1. **受测 lane 的主路码型**：PRBS13Q。
2. **其余 lane 的串扰码型**：应按具体测试配置运行，以模拟多 lane 同时工作时的串扰环境。

公开厂商资料对串扰 lane 的具体码型、相位去相关方式和启停状态的表述并不完全一致。本文只确认主路 PRBS13Q；串扰配置的完整规范要求列入待核清单。

不要把 PRBS31Q 直接套到本项。PRBS31Q 在 802.3ck 其他接口或 RX 压力测试中常见，但本项公开 MOI 指向的是 PRBS13Q。若一份报告在 host TP1a EH 中使用 PRBS31Q，必须要求其说明依据；否则不能与本项判据直接比较。

### 2.3 在哪观察：示波器与参考接收机

观察链可概括为：

```text
Host TX
  → host board / connector
  → HCB
  → TP1a
  → test fixture / cable
  → oscilloscope acquisition
  → reference receiver equalization
  → statistical eye / CDF processing
  → EHlow, EHmid, EHupp
  → EH = min(EHlow, EHmid, EHupp)
```

示波器负责采集差分波形；最终 EH 不是在原始采集波形上用游标量出的开口，而是在参考接收机处理后得到的统计眼结果。

公开资料显示，参考接收机处理至少涉及：

- 连续时间线性均衡（CTLE）；
- 可调均衡参数的搜索或优化；
- PAM4 三只眼的统计分布；
- 10⁻⁵ 眼缘概率；
- 以采样时刻为中心的高斯加权统计窗。

Keysight MOI 把 host EH 描述为参考均衡后、在规定眼缘概率下测得的眼高；IEEE 工作组公开材料也把 EH 与 VEC 放在同一参考接收机框架下讨论。[S1][S3]

**DFE 是否参与：存疑/待核。** 本轮公开二手资料足以确认 CTLE/参考均衡参与，但不足以无条件断言 host TP1a EH 的参考接收机包含或不包含 DFE。报告若写明 DFE taps、DFE 优化或 DFE 关闭状态，应要求其给出标准依据或仪器 MOI 依据，不能仅凭“reference receiver”一词推断。

### 2.4 哪条判据定通过：EH ≥ 10 mV

本项通过条件为：

```text
对每条受测 lane：
EH = min(EHlow, EHmid, EHupp) ≥ 10 mV
```

判定要点：

- 10 mV 是**最小值**，不是典型值，也不是三眼平均值。
- 三只眼中任意一只低于 10 mV，该 lane 的 EH 即不通过。
- 多 lane 产品应逐 lane 判定；不能用平均 EH 或最佳 lane 代替最差 lane。
- 恰好等于 10 mV 时，按 `≥` 判为通过；但应同时检查测量不确定度、重复性和原始精度，避免把四舍五入后的 10.0 mV 当作无条件通过。
- EH 通过只说明本项通过，不说明 VEC、ERL、RLdc、共模、过渡时间等相邻测项通过。

上一轮给出的线索为 120G.3.1.5、Table 120G–1。本轮公开二手资料支持 EH ≥ 10 mV 这一数值与 host TP1a 语境；但由于未直接核对出版原文，条款号与表号的最终逐字核验仍保留在待核清单中。

## 3. EH 定义与测量口径

### 3.1 PAM4 三眼与最小值

PAM4 有四个电平，形成 low、mid、upper 三只眼。EH 不是只测中间眼，而是分别得到三只眼的垂直开口，再取最小值：

```text
EH = min(EHlow, EHmid, EHupp)
```

若用相邻电平分布的上下眼缘表示，可写为：

```text
EHlow = Vmid,lower − Vlow,upper
EHmid = Vupp,lower − Vmid,upper
EHupp = Vtop,lower − Vupp,upper
```

其中各 `V` 不是电平均值，而是规定眼缘概率下的统计分位点。

因此，报告至少应给出：

- EHlow；
- EHmid；
- EHupp；
- 最终 EH；
- 单位 mV；
- 每条 lane 的结果。

只给出一个 EH 数值、却不给三眼分量，仍可做初步判读，但证据完整性不足。

### 3.2 10⁻⁵ 眼缘概率与 CDF 口径

公开 IEEE 评议材料显示，EH 的眼缘概率为 **10⁻⁵**。其含义是：在参考接收机均衡后的统计眼中，按 10⁻⁵ 尾部概率确定每只眼的上下边界，再计算垂直开口。[S4]

用 CDF 分位点表达时，单只眼的开口可概念化为：

```text
EH = min{
  V(10⁻⁵) − V(0.5 − 10⁻⁵),
  V(0.5 + 10⁻⁵) − V(1 − 10⁻⁵)
}
```

上式只用于说明“尾部概率决定眼缘”的口径，不应被当作出版原文的逐字公式。不同公开材料对 CDF 归一化、双侧尾部和三眼分位点的写法可能不同；精确算法列入待核清单。

必须避免以下误读：

- **10⁻⁵ 不是实测 BER。** 它是统计眼的眼缘概率参数。
- **EH 不是 BER = 10⁻⁵ 时的实测眼高。** 本项不要求在 TP1a 直接统计误码。
- **EH 不是示波器眼图在某个任意概率密度阈值下的开口。** 概率口径改变，EH 数值也会改变。
- **不能把 EH 的 10⁻⁵ 与 C2M RX 压力测试的 BER < 10⁻⁵ 混为一谈。** 两者数值相同，但物理含义和测试对象不同。

### 3.3 高斯加权统计窗

公开材料给出的统计窗为采样时刻附近 **±0.05 UI**，并采用标准差 **σr = 0.02 UI** 的高斯加权。[S4][S5]

可概念化表示为：

```text
w(u) ∝ exp[−u² / (2 × 0.02²)]，当 |u| ≤ 0.05
              0，                     当 |u| > 0.05
```

其中 `u` 是相对采样时刻的归一化时间偏移，单位为 UI。

这意味着 EH 不是只取眼中心一个瞬时切片的电压分布，而是把采样时刻附近一个小时间窗内的样本按高斯权重纳入统计。报告若只写“eye height at BER 1e-5”，却不写统计窗和加权方式，口径仍不完整。

### 3.4 均衡参数选择

EH 与 VEC 应在同一组参考接收机均衡参数下评价。公开工作组材料讨论了通过调整参考均衡参数来优化眼图指标的方法，并强调 EH 与 VEC 的联合关系。[S3][S5]

判读时应确认：

- CTLE 参数或等效均衡设置；
- 是否还有其他可调均衡级；
- 参数搜索范围与步进；
- 优化目标是 EH、VEC，还是联合目标；
- 最终 EH 与 VEC 是否来自同一组参数；
- 三只眼是否使用同一组参数和同一采样时刻基准。

若报告为 EH 和 VEC 分别选择不同的最优均衡参数，却把两者并列为同一合规结果，应标记为口径存疑。

### 3.5 采样、带宽与夹具处理

EH 对以下因素敏感：

- 示波器模拟带宽与采样率；
- 差分探头或线缆的损耗与相位响应；
- HCB 与夹具的去嵌入/嵌入处理；
- 时钟恢复方式与抖动分离；
- 采集样本数与统计外推方法；
- PAM4 电平归一化和线性度；
- TX 预加重、摆幅和均衡配置。

公开 MOI 能确认测试框架，但不同仪器对滤波、去嵌入和统计外推的实现细节可能不同。本文不把某一厂商软件的默认设置等同于标准原文要求；具体实现差异列入待核清单。

## 4. 与 VEC、ERL 的边界

### 4.1 EH 与 VEC

EH 与 VEC 都来自参考接收机均衡后的 PAM4 统计眼，但回答的问题不同：

| 指标 | 单位 | 回答的问题 | 本项关系 |
|---|---:|---|---|
| EH | mV | 三只眼中最小的绝对垂直开口有多大 | 本项判据：≥ 10 mV |
| VEC | dB | 眼闭合相对理想开口有多严重 | 相邻判据，不能代替 EH |

VEC 是相对量。即使 VEC 相同，绝对摆幅不同，EH 也可能不同；即使 EH 相同，电平分布和理想开口不同，VEC 也可能不同。

因此：

- EH ≥ 10 mV 不自动推出 VEC 合格；
- VEC 合格不自动推出 EH ≥ 10 mV；
- 两者应在同一参考接收机设置下分别报告、分别判定。

### 4.2 EH 与 ERL

ERL（effective return loss）评价的是端口反射与通道回波的综合影响，单位为 dB。上一轮已确认：C2M host ERL ≥ 7.3 dB，module ERL ≥ 8.5 dB。

EH 与 ERL 的边界是：

- EH 看 TX 输出波形经参考接收机后的垂直开口；
- ERL 看端口阻抗不连续与反射对链路的影响；
- ERL 合格不能证明 EH 合格；
- EH 合格也不能证明 ERL 合格。

两者可能通过同一 HCB/夹具环境相互影响测量条件，但判据对象不同，不能合并成一个“眼图/回波综合通过”结论。

### 4.3 EH 与 RX BER

EH 的 10⁻⁵ 是统计眼眼缘概率；RX 压力测试的 BER 是接收机在规定干扰和通道条件下的实际误码结果。

所以：

- TP1a EH 通过，不等于 host RX 或 module RX 压力测试通过；
- RX BER 通过，也不能反推 TP1a EH 一定 ≥ 10 mV；
- 报告中出现 10⁻⁵ 时，必须先确认它指的是 EH 眼缘概率，还是 RX BER 门槛。

## 5. 证据交叉核对

| 关键结论 | 来源 1 | 来源 2 | 状态 |
|---|---|---|---|
| Host EH ≥ 10 mV | Keysight MOI 列 host EH 最小值 10 mV [S1] | Tektronix C2M 资料区分 host/module EH，host 为 10 mV [S2] | 已交叉确认 |
| 观察点为 TP1a | Tektronix 说明 host TX 合规点为 TP1a [S2] | IEEE 工作组 C2M 材料使用 TP1a 评价 host 输出 [S3] | 已交叉确认 |
| 主路码型 PRBS13Q | Keysight MOI 指定 PRBS13Q [S1] | Tektronix C2M TX 资料使用 PRBS13Q [S2] | 已交叉确认 |
| 参考均衡后评价 | Keysight MOI 描述参考均衡后的 EH [S1] | IEEE 工作组材料讨论参考接收机与 EH/VEC [S3] | 已交叉确认 |
| 眼缘概率 10⁻⁵ | IEEE 评议记录讨论 10⁻⁵ 眼缘 [S4] | IEEE 工作组后续材料沿用相同统计眼口径 [S5] | 已交叉确认 |
| ±0.05 UI、σr = 0.02 UI | IEEE 评议记录给出统计窗参数 [S4] | IEEE 工作组材料给出高斯加权窗说明 [S5] | 已交叉确认 |
| 条款号与表号逐字对应 | 上一轮线索为 120G.3.1.5、Table 120G–1 | 本轮未直接核对出版原文 | 存疑/待核 |
| DFE 是否参与 | 公开资料确认参考均衡 | 未找到足够明确的 DFE 包含/排除证据 | 存疑/待核 |

## 6. 判读一份测试报告时的清单

拿到一份 host TX TP1a EH 报告时，逐项核对：

### 6.1 对象与参考面

- [ ] DUT 明确为 host TX，而不是 module TX。
- [ ] 接口明确为 400GAUI-4 C2M。
- [ ] 观察点明确为 TP1a。
- [ ] 使用 HCB，并记录 HCB 型号或通道标识。
- [ ] 说明夹具、线缆、探头和参考面校正方法。
- [ ] 每条 lane 分别报告，不以平均值代替逐 lane 结果。

### 6.2 激励与 DUT 配置

- [ ] 受测 lane 主路码型为 PRBS13Q。
- [ ] 其余 lane 的串扰状态和码型有记录。
- [ ] TX 摆幅、预加重或均衡配置有记录。
- [ ] 确认 TX 预加重或均衡设置属于被测 host 配置，未被测试软件擅自优化。
- [ ] 报告注明符号率、lane 编号和工作模式。

### 6.3 参考接收机与统计口径

- [ ] 明确使用参考接收机均衡，而不是原始眼图游标测量。
- [ ] 记录 CTLE 或等效均衡参数。
- [ ] 说明 DFE 是否参与；若参与，给出 taps 与依据。
- [ ] 明确最终均衡参数的选择规则。
- [ ] 三只眼使用同一组均衡参数和共同采样时间基准。
- [ ] 眼缘概率采用 10⁻⁵，并注明是 Probability、SER 或 BER 模式。
- [ ] 核对 ±0.05 UI 统计窗口和 σr = 0.02 UI 的高斯权重。
- [ ] 采样覆盖和样本数量足以支持目标概率，注明是否使用外推。

### 6.4 结果与判据

- [ ] 分别报告 Vlow、Vmid、Vupp 及其单位。
- [ ] 报告中的 EH 与三眼最小值一致。
- [ ] 每条 lane 均按 EH ≥ 10 mV 判读。
- [ ] 临界值检查原始精度、重复性及测量不确定度。
- [ ] EH 和 VEC 来自同一组最终参考接收机设置。
- [ ] EH、VEC、ERL 分别给出结果，并明确单项与总体结论。

报告缺少关键配置时，优先标记为“证据不足，无法复核”。缺少测试记录与 DUT 实测不达标应分别处理。

## 7. 常见误判

1. **把 module TX 的 TP4 EH 套到 host TP1a。** 两者 DUT、参考面和限值语境不同。
2. **把原始眼图开口当作 EH。** 本项 EH 是参考均衡后的统计眼结果。
3. **只看中间眼。** EH 取 low、mid、upper 三眼最小值。
4. **把 10⁻⁵ 写成实测 BER。** 本项是眼缘概率，不是 TP1a 误码统计。
5. **使用 PRBS31Q 却不说明依据。** 本项公开 MOI 指向 PRBS13Q。
6. **EH 与 VEC 分别优化均衡参数。** 两者应共享同一最终参考接收机设置。
7. **用 VEC 或 ERL 代替 EH。** 三者判据对象不同，必须分别判定。
8. **只报告平均 lane。** 合规判读应逐 lane 进行，最差 lane 决定该项风险。

## 8. 待核清单与关闭条件

| 编号 | 存疑/待核事项 | 关闭条件 |
|---|---|---|
| EH-01 | 120G.3.1.5 与 Table 120G–1 的逐字对应关系 | 取得合法访问的出版原文或 IEEE 官方公开勘误/摘录，核对条款、表号、参数名和限值 |
| EH-02 | 参考接收机是否包含 DFE | 找到明确写明 DFE 包含、排除或 taps 约束的公开标准材料或两家独立 MOI |
| EH-03 | CTLE 及其他均衡参数的完整范围、步进和约束 | 取得公开参数表或两家仪器 MOI 对照，确认搜索空间一致 |
| EH-04 | 均衡参数优化目标的精确规则 | 确认是最大化 EH、最小化 VEC，还是联合优化，并核对三眼共同参数要求 |
| EH-05 | CDF 分位点的精确定义与归一化方式 | 取得公开公式或算法说明，核对双侧尾部、三眼分位点和 10⁻⁵ 的归一化 |
| EH-06 | 串扰 lane 的码型、相位和启停要求 | 找到公开测试配置表或两家 MOI 一致说明 |
| EH-07 | HCB、夹具去嵌入和参考面校正的强制要求 | 核对公开 HCB/夹具规范与仪器 MOI，区分标准要求和厂商实现 |
| EH-08 | 示波器带宽、滤波和时钟恢复的实现差异 | 对照至少两家仪器 MOI，记录等效条件和不可比项 |
| EH-09 | 样本数、统计外推和不确定度要求 | 找到公开方法说明，或以实验室重复性数据建立内部判读规则 |

在上述事项关闭前，本文可用于判据理解和报告审查，但不应被表述为 IEEE 802.3ck 出版原文的逐字复述。

## 9. 来源清单

### 9.1 官方公开资料

以下为 IEEE 工作组公开材料。它们属于公开技术材料，但不等于 IEEE 802.3ck 出版原文。

- [S3] IEEE 802.3ck 工作组公开材料，C2M host 输出与参考接收机讨论。  
  https://www.ieee802.org/3/ck/public/19_01/heck_3ck_01_0119.pdf
- [S4] IEEE 802.3ck Draft 2.1 评议记录，EH 眼缘概率与统计窗讨论。  
  https://www.ieee802.org/3/ck/comments/draft2p1/8023ck_D2p1_final_closedcomments_sortedByClause.pdf
- [S5] IEEE 802.3 工作组公开材料，统计眼、EH/VEC 与参考接收机口径。  
  https://www.ieee802.org/3/dj/public/23_07/ran_3dj_01a_2307.pdf
- [S6] IEEE 802.3ck Annex 120G 公开草案材料。  
  https://www.ieee802.org/3/ck/public/18_11/annex120G_D1p2.pdf
- [S7] IEEE 802.3 工作组公开材料，C2M 测试点与眼图评价背景。  
  https://www.ieee802.org/3/dj/public/23_09/ran_3dj_01b_2309.pdf

### 9.2 二手总结、非原文

以下为厂商公开 MOI/应用资料，用于交叉核对限值、码型和测试配置；它们是二手总结、非 IEEE 原文。

- [S1] Keysight, *Methods of Implementation, N1091CKCA IEEE 802.3ck Test Application*.  
  https://www.keysight.com/us/en/assets/3123-1090/methods-of-implementation/3123-1090.pdf
- [S2] Tektronix, *Testing IEEE 802.3ck 400GAUI-4 C2M Module Transmitter Tests*.  
  https://www.tek.com/en/documents/application-note/testing-ieee-8023ck-400gaui-4-c2m-module-transmitter-tests

[S1]: https://www.keysight.com/us/en/assets/3123-1090/methods-of-implementation/3123-1090.pdf
[S2]: https://www.tek.com/en/documents/application-note/testing-ieee-8023ck-400gaui-4-c2m-module-transmitter-tests
[S3]: https://www.ieee802.org/3/ck/public/19_01/heck_3ck_01_0119.pdf
[S4]: https://www.ieee802.org/3/ck/comments/draft2p1/8023ck_D2p1_final_closedcomments_sortedByClause.pdf
[S5]: https://www.ieee802.org/3/dj/public/23_07/ran_3dj_01a_2307.pdf
[S6]: https://www.ieee802.org/3/ck/public/18_11/annex120G_D1p2.pdf
[S7]: https://www.ieee802.org/3/dj/public/23_09/ran_3dj_01b_2309.pdf
