# IEEE 802.3ck 第 2 步（400GAUI-4 C2M）
## Host TX 在 TP1a 的输出抖动（output jitter）核对笔记

- **文档状态**：第 2 步第 5 项；本轮冻结为“规范适用性与判据边界核对”，不重做前四项。
- **接口对象**：400GAUI-4 C2M，Host TX，TP1a。
- **关联仓库基线**：`mopaaa5/compliance-8023ck`，用户给定 README commit `a72991f`。
- **前置冻结条件**：
  - EH @ TP1a：`EH ≥ 10 mV`（commit `3e2073b`）。
  - VEC @ TP1a：`VEC ≤ 12 dB`（commit `82d0a26`）。
  - Transition Time：Short `≥ 10 ps`、Long `≥ 15 ps`（commit `f38dc79`）。
  - Signaling Rate：`53.125 GBd ±50 ppm`，逐 lane 取均值判定（commit `7a08467`）。
  - 本文换算固定使用 `UI = 1/53.125 GBd = 18.823529 ps`。
- **资料边界**：IEEE 802.3ck-2022 正文/附件是付费或会员资料，本笔记不绕过访问控制；凡采用厂商 MOI、厂商帮助页、IEEE 802.3 工作组公开文件或行业文章，均在来源处注明性质。本文不把草案、工具默认值或 RX 压力眼校准目标写成出版版 Host TX 判据。

> **先给结论**：目前可公开核到的证据一致显示，802.3ck C2M Host TP1a 的测试树和 `Table 120G–1` 主机输出参数中没有 JRMS、J4u/J4u03、J3u、EOJ、TJ/RJ/DJ 等 output-jitter 判据行。因此，本项不能冻结一个“Host TP1a 抖动 ≤ 某个 UI/ps”的合规 PASS/FAIL 数字。J4u/JRMS/EOJ 的公开数值可以作为 C2C TP0v、CR TP2 或 stressed-input 校准的邻接口/方法参考，但不能套用于 C2M Host TP1a。正式出版版逐字表行仍需在具备合法访问权限时关闭 OJ-01、OJ-02。

---

## 1. 范围与本轮冻结结论

### 1.1 本轮只处理什么

本轮只核对以下问题：

1. Host TX 在 C2M TP1a 是否存在 802.3ck-2022 的规范性 output-jitter 判据；
2. 如果实验室仍要采集 output jitter，应该如何标注 J4u、JRMS、EOJ 等报告量，以及哪些方法只能当邻接口方法线索；
3. 这些报告量与 EH、VEC、Transition Time、Signaling Rate、Module TX TP4 之间的边界；
4. 哪些数字能由两个独立公开来源交叉，哪些数字只来自某一工具/草案版本而必须标存疑。

本轮不重做下列已经冻结的项目：EH、VEC、Transition Time、Signaling Rate，也不展开 ERL、输出幅度、眼图或 RX 压力眼。

### 1.2 规范性适用性判定

| 检查对象 | 公开证据 | 本轮结论 | 合规判定状态 |
|---|---|---|---|
| 400GAUI-4 C2M Host TP1a | Keysight N1091CKCA/D90103CKC 的 Host TP1a 选择树列出 Main Voltage、Transition Time、Output Waveform、Signaling Rate/Eye Mask、Return Loss 等，但没有 Jitter 子项；TekExpress 的 Uncorrelated J3/J4/JRMS 表只列 TP0v、TP2、KR/TP0a 等 | 两家厂商公开实现均未把 Host TP1a output jitter 列为 802.3ck 合规测试 | **无公开 Host 抖动限值可冻结** |
| `Annex 120G, 120G.3.1, Table 120G–1` | IEEE 工作组公开材料明确把 TP1a（host output）映射到 `120G.3.1, Table 120G–1`，公开展示内容是 EH/VEC 等主机输出参数；ballot 响应又说明把 jitter 参数加入 `Table 120G–1` 可能被误解为校准结果 | 公开材料支持“表中不应把 stressed-input 校准目标当 Host output 结果”；但未取得出版版逐字表 | **结构结论高置信；逐字核对待关闭** |
| C2C TP0v | Keysight/Tek 都有 JRMS、J4u/J4u03、EOJ 方法和限值 | 属于邻接口 C2C 输出抖动，不是 C2M Host TP1a | **不可套用** |
| CR TP2、KR TP0a | Tek 表和 Keysight MOI 有 J3u/J3u03、JRMS、EOJ 等 | 属于 CR/KR 发射机判据或工具支持项 | **不可套用** |
| Module TX TP4 | 公开 C2M Host/Module 测试树列出电压、Transition Time、Signaling/Eye、波形、RL 等，没有 Host TX 同名 jitter 合规行；`Table 120G–8/11` 的 jitter 是 stressed-input 校准语境 | 不能从 Host TP1a 推导 Module TP4 output-jitter 限值 | **需单独核对，不能默认同值** |

### 1.3 “没有限值”在本项目中的含义

- 本文的“没有公开限值”是**证据边界结论**，不是声称任何合法取得的出版版文字都绝对不可能存在例外。
- 在当前证据下，测试报告可以列出 `J4u`、`JRMS`、`EOJ` 等**表征量（characterization/reporting quantities）**，但报告不得把它们标成“802.3ck C2M Host TP1a conformance PASS/FAIL”。
- 若项目方希望保留这项工作，应把测试名称写成“Host TP1a output-jitter characterization（非 802.3ck 规范判据）”，并同时写明码型、OJTF/CRU、滤波器、样本量、去嵌入和边沿选择。
- 若以后拿到合法的 802.3ck-2022 出版版表行，本文的 N/A 结论应由具体条款替换，而不是用邻接口数字补洞。

---

## 2. 判据意识四问

### 2.1 测谁：DUT 边界、TP1a 与 lane 判定

**被测对象**：400GAUI-4 C2M 的 Host TX，四个独立 lane，各 lane 为 53.125 GBd PAM4；观察面是 Host 输出的 TP1a。TP1a 经过规定的 host compliance test fixture/host channel 后，才是可访问的主机输出参考面。本文沿用前四项的 TP1a 定义，不把 TP0/芯片内部点、TP4 Module TX 或 TP4a Host RX 混为一处。

**lane 判定**：

- 由于当前没有 Host TP1a output-jitter 规范行，标准没有可引用的“逐 lane 最大值/平均值/最差值”判定规则。
- 若作非规范性表征，建议四 lane **逐 lane 报告**，并同时给出每 lane 的最大值、最小值、均值和测量不确定度；不要只给四 lane 平均值。
- 若实验室另行定义内部门限，必须在报告首页写“项目内部门限”，不得写成 IEEE 802.3ck 判据。

### 2.2 给什么激励：码型、串扰、Short/Long、均衡状态

**码型**：

- 公开 Keysight C2C/CR/KR jitter MOI 使用 `PRBS13Q`，Tek 的 12-edge J3/J4/JRMS 说明也明确使用 PRBS13Q 的 12 个特定 transition。`PRBS13Q` 因而是本轮 Host TP1a 表征的首选可比码型。
- 但是，公开 Host TP1a 选择树没有 Host jitter 子项，所以不能把“PRBS13Q”写成已经被出版版 802.3ck 明确要求的 Host TP1a output-jitter 激励。该点列入 OJ-03，关闭条件见第 11 节。
- PRBS9Q 在 Keysight 的 C2C jitter 工具中另有 EOJ 测量入口；它不能自动替代 C2M Host 的规范码型，也不能用来证明 Host TP1a 合规。

**串扰 lane**：

- 当前公开证据没有给出“Host TP1a output jitter 必须打开哪些 aggressor lane、使用什么相关性或扰动序列”的规范性配置。
- 因而本轮不冻结“有串扰/无串扰”任一配置为合规条件。表征报告应把配置写清：四 lane 是否全开、victim/aggressor lane、lane 间相位/码型相关性、是否启用外加 crosstalk。

**Short/Long mode**：

- 802.3ck C2M Host 的 Transition Time 有 Short/Long 两套最小值；公开 Host TP1a 的 output-jitter 测试树没有对应的 Short/Long jitter 行。
- 不得因为 Transition Time 分为 Short/Long，就推导出两套 Host jitter 限值。若内部表征分别测量，报告中将其标为 mode 条件而非标准判据。

**TX EQ/预加重与参考接收机**：

- EH/VEC 的参考接收机 `CTLE + 四抽头 DFE` 是统计眼判据的一部分；它不应被带入 output-jitter 的时间分解。
- 对于公开的 C2C/CR/KR output-jitter 方法，仪器使用 OJTF/CRU、12-edge 分类和概率统计，通常保持一个规定/选定的 TX equalization 状态；这与 EH/VEC 的参考接收机搜索不同。
- C2M Host TP1a 没有公开的专属 jitter EQ 搜索规则。表征时应锁定 DUT 的管理接口 TX EQ/预加重设置，并把每个 lane 的状态记录下来。不要用“为了让 J4u 最小”去调 EQ 后再声称 conformance。

### 2.3 在哪观察：TP1a 波形、夹具、去嵌入、时钟恢复

**观察点**：在 TP1a 参考面采集差分波形。探头/连接器/host compliance fixture 的 S 参数、去嵌入或夹具补偿必须在报告中注明；不能把 TP0、DUT 引脚、TP4 或经过 RX reference receiver 的波形冒充 TP1a。

**模拟前端**：

- Keysight/Tek 的公开 output-jitter 方法对相邻接口使用第四阶 Bessel–Thomson 低通，带宽按接口规定设置；Keysight C2C 方法示例为 40 GHz、3 dB。该设置是 C2C/CR/KR 方法线索，不能在没有 C2M 专属条款的情况下写成 Host TP1a 的强制过滤器。
- output jitter 不是 EH/VEC 的“参考接收机之后的眼高”。对于 Host 表征，先记录原始 TP1a 差分波形和模拟前端设置，再做 OJTF/时间标记；不要启用 EH/VEC 用的 CTLE+DFE 后再把结果命名为 Host output jitter。

**时钟恢复**：

- 公开 C2C/EOJ 工作组与 Keysight MOI 例子使用一阶 PLL/OJTF，标称 53.125 GBd、环路带宽 4 MHz；IEEE 工作组公开幻灯片还给出 20 dB/dec 的 CRU 斜率。
- 这些参数属于公开的 C2C/EOJ 方法背景。当前没有找到“C2M Host TP1a output jitter 必须使用同一 CRU 带宽/斜率”的出版版证据，因此在 Host 表征中必须把它们标为待核，而不是冻结要求。

### 2.4 哪条判据定通过：本轮没有可冻结的 Host TP1a jitter PASS/FAIL

**本轮结论**：没有找到可合法引用且能与 Host TP1a 对应的 `J4u/JRMS/EOJ/J3u/TJ/RJ/DJ` 限值；故：

- `PASS/FAIL = N/A（802.3ck C2M Host TP1a output-jitter 判据未在公开证据中确认）`；
- 不得使用 C2C `0.023 UI`、`0.128 UI`、`0.118 UI`、`0.025 UI`，也不得使用 CR/KR `J3u` 数字来替代 Host 限值；
- 不得把 RX stressed-input 校准目标（例如 Table 120G–8/11 中用于生成压力输入的抖动参数）写成 Host TX 输出验收结果；
- 只要报告明确“characterization only / non-normative”，可以保留 J4u、JRMS、EOJ 等测量值；若项目内部要求阈值，应单列“内部工程门限”。

---

## 3. 输出抖动的分量、数学口径与概率关系

### 3.1 802.3ck 公开实现中实际出现的量

| 量 | 公开定义/作用 | 公开出现的接口 | 本轮对 C2M Host TP1a 的状态 |
|---|---|---|---|
| `JRMS` | 12 个指定 PAM4 transition 的未相关时间误差分布 `fJ(t)` 的标准差 | C2C TP0v、CR TP2、KR TP0a 等 | 无 Host TP1a 规范限值；可作表征量 |
| `J4u` | `fJ(t)` 中除去总计 `10^-4` 尾部的时间区间，即 0.005%～99.995% 分位区间 | C2C TP0v；其他 PAM4/CEI 工具 | 无 Host TP1a 规范限值；不可套 C2C |
| `J4u03` | 与 J4u 相同的概率口径，但只使用 `R03` 与 `F30` 三电平跃迁 | C2C/某些后续方法 | 无 Host TP1a 规范限值；不可由 dj 文章倒推 ck |
| `J3u` | `fJ(t)` 中除去总计 `10^-3` 尾部，即 0.05%～99.95% 分位区间 | CR TP2、KR TP0a 等 | 无 Host TP1a 规范限值 |
| `J3u03` | J3u 的 R03/F30 子集版本 | CR/KR 等工具表 | 无 Host TP1a 规范限值 |
| `EOJ` | Even–Odd Jitter；同类 transition 的偶/奇位置时间差，通常取规定 12 个 transition 中的最大值 | C2C TP0v、CR TP2、KR 等 | 无 Host TP1a 规范限值 |
| `RJ/DJ/TJ` | 仪器常见的随机/确定性/总抖动模型输出；模型、拟合和 BER 外推依赖工具实现 | 各种通用抖动分析 | 不是当前公开 120G Host TP1a 判据行 |
| `J2` | 通用 JnU 软件可能支持 J2u，但本轮未找到 802.3ck C2M Host TP1a 采用 J2 的公开规范证据 | 通用 PAM4 工具 | **存疑/不纳入判据** |

Tektronix 的公开帮助页明确把 J3u/J4u/JRMS 限值表绑定到 200GAUI-4/400GAUI-8 的 TP0a、802.3ck AUI-C2C TP0v、CR TP2、KR TP0a；该表没有 C2M Host TP1a。Keysight 的公开 N1091CKCA 选择树同样把“Jitter and Signaling Rate Measurements”放在 TP0v 或 TP2，而 Host TP1a 只列电压、Transition Time、Signaling Rate/Eye Mask、波形和 RL。

### 3.2 `fJ(t)`、J4u、J3u、JRMS、EOJ 的含义

设某一指定 PAM4 transition 的理想参考 crossing time 为 `t0`，实际测量 crossing time 为 `ti`，则时间误差可写为：

```text
ji = ti - t0
```

经过规定的 edge 分类、参考时钟恢复、滤波和去除相关成分后，所有被纳入统计的 `ji` 形成概率分布 `fJ(t)`。在 12-edge 方法中，12 个 transition 代表四个 PAM4 电平的不同跃迁组合，而不是把所有随机波形直接混成一个未分类直方图。

- `JRMS = std(fJ(t))`：`fJ(t)` 的标准差，单位通常为 UI。
- `J4u`：取 `fJ(t)` 的第 0.005 百分位到第 99.995 百分位，等价于两端总共排除 `10^-4` 的尾部概率。
- `J3u`：取第 0.05 百分位到第 99.95 百分位，等价于两端总共排除 `10^-3` 的尾部概率。
- `J4u03/J3u03`：仍按相应的概率区间，但只保留三电平 `R03`、`F30` transition。
- `EOJ`：比较同一 transition 类型在 even/odd 位置的时间差；公开 IEEE 工作组材料指出，PRBS13Q 的 EOJ 计算使用 12 个规定 transition，并采用 4 MHz CRU/20 dB/dec 的方法背景。

**概率与 BER 的边界**：

- `10^-4` 或 `10^-3` 是 J4u/J3u 的分布尾部概率口径，不等于“链路 BER = 10^-4/10^-3”。
- J4u/J3u 的区间是时间误差分布的统计区间；是否能映射到系统 BER，还需要噪声、接收判决门限、相关性和模型假设。
- 由于当前 Host TP1a 没有公开规范 jitter 限值，不能把 `J4u ≤ X UI` 解释为某个 BER 保证，也不能以 BER/FEC 结果替代 output-jitter 判据。

### 3.3 为什么不能只报一个 `TJ`

`TJ` 常常是仪器根据 `RJ/DJ` 模型在目标 BER 外推的总抖动；不同仪器的拟合带宽、双狄拉克模型、尾部外推和 CDR 设置可能不同。802.3ck 相邻接口公开方法直接指定 `JRMS`、`J4u/J3u`、`EOJ` 及 12-edge 处理，不能把一个未说明模型的 `TJ@BER` 当作等价判据。对于 Host TP1a，本轮更不能用 `TJ` 填补规范表中未确认的缺口。

---

## 4. 关键数值核对与 UI 换算

### 4.1 本项目固定 UI

本项目已冻结符号率 `53.125 GBd`，所以：

```text
UI = 1 / (53.125 × 10^9 s^-1)
   = 18.823529 ps
```

任意仅用于表征/邻接口对照的 UI 值换算为时间：

```text
J(ps) = J(UI) × 18.823529 ps/UI
```

### 4.2 邻接口公开值（不得套用）

下表只用于说明公开工具中出现的数量级和口径，不是 Host TP1a 的验收表。由于不同公开版本/工具表存在差异，数字全部保留来源和适用接口。

| 接口/测试点 | 量 | 公开数值 | 按冻结 UI 换算 | 公开来源与状态 |
|---|---:|---:|---:|---|
| AUI-C2C TP0v | `JRMS` | `0.023 UI` | `0.432941 ps` | TekExpress 公开帮助；Keysight MOI 也列 `0.023 UI`；两家一致，但**仅 C2C** |
| AUI-C2C TP0v | `J4u` | Tek：`0.128 UI`；Keysight N1091CKCA 公开表：`0.118 UI` | Tek：`2.409412 ps`；Keysight：`2.221176 ps` | **双源不一致**；版本/表格口径需核，不作为任何 Host 判据 |
| AUI-C2C TP0v | `J4u03` | Tek：`0.118 UI` | `2.221176 ps` | Tek 公开帮助；Host 不适用 |
| AUI-C2C TP0v | `EOJ` | Keysight MOI：`0.025 UI`；IEEE 工作组早期公开演示曾展示 `19 mUI`（草案/讨论资料） | `0.470588 ps`（0.025 UI）；`0.357647 ps`（19 mUI） | **版本/阶段不一致**；均非 Host TP1a |
| CR TP2 | `JRMS` | `0.023 UI` | `0.432941 ps` | Tek 公开帮助；仅 CR |
| CR TP2 | `J3u` | `0.125 UI` | `2.352941 ps` | Tek 公开帮助；仅 CR |
| CR TP2 | `J3u03` | `0.115 UI` | `2.164706 ps` | Tek 公开帮助；仅 CR |
| KR TP0a | `J3u` | `0.106 UI` | `1.995294 ps` | Tek 公开帮助；仅 KR |

**处理原则**：

1. `0.023 UI`、`0.128 UI`、`0.118 UI`、`0.025 UI` 等数字在本文只作为 C2C/CR/KR 对照，不能改名为“Host TP1a limit”。
2. C2C `J4u` 的 Tek/Keysight 公开表有 `0.128` 与 `0.118 UI` 差异；在获得对应出版版表行和工具版本说明前，标为存疑，不选其中一个填入 C2M。
3. 公开 IEEE 工作组资料中的 `19 mUI`、`358 fs` 等是工作组讨论/草案阶段的 EOJ 例子，不能覆盖出版版核对，也不能用来证明 C2M Host 存在同值限值。

---

## 5. 激励与测试条件的可执行记录格式

即使本项最终按“无规范判据”关闭，若实验室继续做表征，报告至少要记录以下字段：

| 字段 | 建议记录 | 是否已确认是 802.3ck Host 规范要求 |
|---|---|---|
| Pattern | `PRBS13Q`；若使用 PRBS9Q，注明原因 | **未确认**；仅邻接口方法有公开支持 |
| Symbol rate | `53.125 GBd`，并记录实际测得 mean/min/max | 符号率本身已由前项冻结；不等于 jitter 判据 |
| Lane | lane 0～3，各 lane 独立采集 | 逐 lane 报告是工程建议，不是已确认 jitter 条款 |
| Crosstalk | aggressor lane 开关、码型、相位、幅度 | 无 Host jitter 强制配置证据 |
| TX EQ | 管理接口 TX FFE/预加重档位、是否固定 | Host jitter 专属档位未核实 |
| Fixture | HCB/host compliance fixture 型号、S 参数、参考面 | TP1a 观察点必须可追溯；具体 jitter 去嵌入规则待核 |
| Analog filter | Bessel–Thomson 类型、带宽、阶数、增益 | 40 GHz 是 Keysight C2C 方法示例，不冻结为 Host 要求 |
| Clock recovery | OJTF/CRU 类型、环路带宽、斜率 | 4 MHz/20 dB/dec 是邻接口公开方法线索，Host 待核 |
| Data volume | transition 数、采样时间、波形数、每条波形记录长度 | Tek 给出 3500 指定 transition 的实现线索，Host 待核 |
| Jitter output | JRMS、J4u/J4u03、EOJ；如有 TJ/RJ/DJ，写清模型 | 仅作为表征量，不得标成 Host conformance |

### 5.1 码型和 12-edge 的关系

Tek 帮助页给出：J4u、J3u、JRMS 从 PRBS13Q 中 12 个特定 transition 计算，以排除相关抖动；这些 transition 对应四个相同符号后跟两个不同相同符号的序列。Keysight 的 C2C/CR/KR MOI 也把 PRBS13Q 与 12-edge output-jitter 方法放在相应 TP0v/TP2 测试入口。

这只能证明“PRBS13Q + 12-edge 是 802.3ck 相关 output-jitter 方法的公开实现习惯”，不能证明“Host TP1a 必须使用该方法”。Host 专属结论仍等待 OJ-02/OJ-03 关闭。

### 5.2 CDR/CRU 与采样量

- Tek 公共帮助给出其实现至少收集 3500 个指定 transition；实现可能采集 10 条、每条 8M 的波形，不足时继续收集。这是软件实现要求，不是已确认的 Host TP1a 标准要求。
- Keysight 公开 C2C 方法使用 OJTF 一阶 PLL、53.125 GBd、4 MHz，并配合第四阶 Bessel–Thomson 40 GHz/3 dB 的示例。该组合可用于复现实验室的 C2C 对照，但不能在 Host TP1a 报告中隐去“方法来自 C2C”。
- 当前没有公开 C2M Host 专属的采样时长、最小样本数、置信度或 CDR 带宽要求。对内部表征，至少应报告样本数和结果随样本数变化，以免把统计不确定度误认为 DUT 抖动。

---

## 6. 与相邻测项的边界

### 6.1 与 EH/VEC 的边界

- EH 是经参考接收机均衡后的 PAM4 眼高绝对开口（mV）；VEC 是眼闭合的相对/dB 量。两者依赖统计眼和参考接收机设置。
- Output jitter 关注 crossing time 的时间误差分布；使用 OJTF/CRU、边沿分类和概率统计。它不把 CTLE+DFE 眼搜索结果当时间抖动。
- 因而不能用“EH 达标后最小 VEC”的均衡设置直接计算 Host output jitter，也不能用 `J4u` 结果替换 EH/VEC。

### 6.2 与 Transition Time 的边界

- Transition Time 测 20%～80% 的电压边沿时间，前项已冻结 Short `≥10 ps`、Long `≥15 ps`。
- 抖动测 crossing time 的离散/分布；边沿越慢，垂直噪声可能转化为更大的时间误差，但这只是物理关联，不把一个测项的限值转移给另一个测项。
- Short/Long 不自动产生两套 jitter limit；公开 Host TP1a jitter 行未确认。

### 6.3 与 Signaling Rate 的边界

- Signaling Rate 是符号率的频率/平均速率判据，前项冻结为 `53.125 GBd ±50 ppm`，并按逐 lane 均值判定。
- 抖动的 UI 单位需要一个符号率基准，所以本项目固定使用 `18.823529 ps/UI`；这只是换算基准，不是把 signaling-rate 误差并入 J4u/JRMS。
- 若仪器把 CDR 频率漂移、SSC 或时基误差计入结果，报告应单列时基/速率误差，不能把其统称为 DUT output jitter。

### 6.4 与 RX 压力眼/FEC 的边界

- RX 压力眼、BER/FEC 是接收端容限或误码判据；Host TX output jitter 即便做表征，也不等价于 RX 压力输入校准结果。
- 公开 ballot 响应明确讨论在 `Table 120G–8`（host stressed input）和 `Table 120G–11`（module stressed input）中使用 JRMS/J4u/EOJ 参数作为校准语境；把这些参数加入 `Table 120G–1` 可能被误解为校准的最终结果。该材料支持“校准目标不能冒充 Host TX output limit”的边界。

---

## 7. Module TX TP4、C2C、KR、CR 的同名参数是否同值

### 7.1 Module TX TP4

- 公开 Keysight C2M 选择树将 Module Output at TP4 分成 Main Voltage、Transition Time、Signaling Rate/Eye Mask、Output Waveform、Return Loss；没有与 C2C TP0v 相同的 J4u/JRMS/EOJ 合规子项。
- 公开 IEEE ballot 响应中的 `Table 120G–8/11` jitter 参数处在 Host/Module **stressed input calibration** 语境；它们用于生成 RX 压力输入或校准起点，不能解释为 TP4 Module TX output acceptance。
- 因而本笔记不为 Module TP4 冻结任何 output-jitter 数字。需要在 Module TX 专项步骤中单独核对。

### 7.2 C2C/KR/CR

| 接口 | 公开 output-jitter 量 | 公开测试点 | 能否代替 C2M Host TP1a |
|---|---|---|---|
| C2C | JRMS、J4u/J4u03、EOJ | TP0v | 不能 |
| KR | JRMS、J3u/J3u03、EOJ（工具表） | TP0a | 不能 |
| CR | JRMS、J3u/J3u03、EOJ | TP2 | 不能 |
| C2M Host | 公开工具树未列 output-jitter 子项 | TP1a | 本轮无可冻结判据 |

Tek 的公开帮助页将各行明确绑定到不同接口和测试点；这正是不能跨接口套用的证据。行业二手文章还指出，后续 IEEE P802.3dj 才在 TP1a 引入 jitter specifications；该文章不是 802.3ck 原文，只能作为演进背景。

---

## 8. 条款/表号地图（公开证据可核到的范围）

| 条款/表 | 公开可核内容 | 本轮用途 | 状态 |
|---|---|---|---|
| `Annex 120G, 120G.3.1, Table 120G–1` | IEEE 工作组公开材料将 TP1a 标为 host output；公开厂商 Host TP1a 测试树列 EH/VEC、Transition Time、Signaling Rate/Eye Mask、波形、RL 等 | 判断 Host TP1a 参数集合是否含 jitter | 结构可核；出版版逐字表行待 OJ-01 |
| `120G.3.1.4` | 前一项 Transition Time 所在的 Host TP1a 子条款线索 | 与 jitter 分开 | 不在本轮重核 |
| `120G.3.1.5` | 前两项 EH/VEC 所在的 Host TP1a 子条款线索 | 与 jitter 分开 | 不在本轮重核 |
| `Annex 120G, 120G.3.2, Table 120G–3` | Module TP4 公开测试树 | 检查是否有 Module TX jitter 行 | 公开树未见，出版版待 OJ-08 |
| `Annex 120G, Table 120G–8/11` | Host/Module stressed-input 的校准参数语境 | 防止把校准目标当 TX 输出验收 | 公开 ballot 响应可核；非 Host output limit |
| `Annex 120F, 120F.3.1, Table 120F–1` | AUI-C2C TP0v output jitter 的公开引用位置 | 给出邻接口方法/数字对照 | 可由 IEEE 工作组和厂商资料交叉；不适用 Host |
| `120D.3.1.8.1` | 12-edge J4u/JRMS 方法引用位置 | 解释公开 C2C/CR 方法 | 公开 IEEE 工作组/厂商资料可核；Host 专属适用性待核 |
| `120D.3.1.8.2` | EOJ 方法引用位置 | 解释 EOJ 的 CRU/PRBS13Q 背景 | 公开 IEEE 工作组资料可核；Host 专属适用性待核 |
| `Clause 162.9.4, Table 162–11` | CR TP2 output jitter 的公开引用位置 | 与 Host 区分 | Tek/Keysight公开资料可核；不适用 Host |

**注意**：没有把早期草案中的表号、数字或工作组提案当作 802.3ck-2022 出版版逐字结论。工作组公开 ballot 响应的用途是说明设计讨论和校准语境，不能替代付费出版文本。

---

## 9. 可执行的测试报告判读清单（checklist）

拿到一份声称“802.3ck Host TX output jitter”的报告时，按以下顺序检查：

1. **接口和测试点**：报告是否明确写 `400GAUI-4 C2M / Host TX / TP1a`，而不是 `C2C TP0v`、`CR TP2`、`KR TP0a` 或 `Module TP4`？
2. **规范性标签**：报告是否把该结果标成 conformance PASS/FAIL？若是，要求提供出版版 `Annex 120G` 的具体表行；目前公开证据下应改成 characterization/N/A。
3. **lane 处理**：是否逐 lane 保存原始结果？若只报均值，要求补充 lane 最大/最小和样本量。
4. **码型**：是否记录 PRBS13Q/PRBS9Q、PAM4 映射、码型长度及是否有训练序列？PRBS13Q 可作公开方法线索，但不能掩盖 Host 专属要求未核实。
5. **串扰**：是否写清四 lane 的 victim/aggressor、相位和是否外加串扰？没有这些字段时，结果不可复现。
6. **TX EQ**：是否锁定并记录 TX FFE/预加重档位？报告不能在每个 lane 选择“最小 J4u”档位后又称其为标准默认状态。
7. **参考面与去嵌入**：是否说明 TP1a、HCB/fixture、探头、S 参数、去嵌入参考面和差分极性？
8. **模拟滤波**：是否记录 BT 滤波器阶数、带宽和增益？若写 40 GHz，是否说明这是 C2C 方法示例而非已确认 C2M 规定？
9. **时钟恢复**：是否记录 OJTF/CRU 类型、标称速率、环路带宽、斜率和是否做频率跟踪？
10. **边沿集合**：是否列出 12 个 transition 的定义、各类边沿的样本量、R03/F30 是否单独统计？
11. **概率口径**：J4u 是否明确 0.005%～99.995%（总尾部 `10^-4`），J3u 是否明确 0.05%～99.95%（总尾部 `10^-3`）？
12. **量的名称**：是否区分 JRMS、J4u/J4u03、J3u/J3u03、EOJ 与 TJ/RJ/DJ？不得把一个工具的 `Jnu` 标签直接当作标准行名。
13. **UI 换算**：所有 ps 是否由 `18.823529 ps/UI` 算出，并保留 UI 原值？
14. **统计量**：是否给出采集时长、transition 数、波形条数、每条记录长度、置信区间或重复测量离散度？
15. **判定句**：若没有出版版 Host TP1a jitter 表行，报告最后是否写 `N/A — no confirmed 802.3ck Host TP1a output-jitter criterion`，而非“PASS”？
16. **相邻项目隔离**：是否把 EH/VEC 的 CTLE+DFE、Transition Time 的 Short/Long、Signaling Rate 的 ±50 ppm、RX 压力眼/FEC 结果分开列？
17. **模块/邻接口防串值**：是否防止把 C2C 的 0.128 UI、CR 的 0.125 UI、KR 的 0.106 UI 复制到 Host TP1a？
18. **工具版本**：是否记录 Keysight/Tek 软件版本；不同版本公开表出现 J4u 0.118/0.128 UI 差异时，是否保留存疑标记？

---

## 10. 常见误读

1. **把 C2C 的 `J4u ≤ 0.128 UI` 当成 C2M Host TP1a 的判据**：Tek 帮助把该数值明确放在 AUI-C2C TP0v 行，不能跨接口套用。
2. **把 stressed-input 校准目标当成 TX 输出验收值**：IEEE ballot 响应说明把 jitter 参数放入 `Table 120G–8/11` 是校准语境，并警告加入 `Table 120G–1` 可能误解为校准最终结果。
3. **把 J4u 的 `10^-4` 尾部概率写成 BER = `10^-4`**：J4u 是 `fJ(t)` 的分位区间，不是误码或 FEC 判据。
4. **把 EH/VEC 的 CTLE+DFE 参考接收机用于 output-jitter**：EH/VEC 的均衡眼统计与 OJTF/CRU 的 crossing-time 统计不同。
5. **把 `TJ@BER`、RJ、DJ 与 JRMS/J4u/EOJ 当成同一列**：模型、带宽和外推定义可能不同，必须逐量报告。
6. **把四 lane 平均值当作逐 lane 规范判定**：Host jitter 规范行当前未确认；表征也应保留每 lane 和最差值。
7. **把 Short/Long Transition Time 两档推导成两档 jitter limit**：公开 Host TP1a jitter 行未见，不能由相邻测项推导。
8. **把 Module TP4、CR TP2、KR TP0a 的同名量复制到 Host TP1a**：不同参考面、通道和条款，必须按接口单独核对。
9. **把 802.3dj 的 TP1a jitter 讨论倒灌到 802.3ck**：行业二手文章明确把 TP1a jitter 说成 802.3dj 的新变化；这不能反推 802.3ck 已有同一判据。
10. **把工作组草案或工具默认值当出版版**：公开工作组材料能说明演进和方法，但不能代替合法取得的 802.3ck-2022 逐字表格。

---

## 11. 待核清单

| 编号 | 待核问题 | 当前缺失证据 | 关闭条件 |
|---|---|---|---|
| OJ-01 | 802.3ck-2022 出版版 `Annex 120G, 120G.3.1, Table 120G–1` 是否确实没有 Host TP1a output-jitter 行？ | 无合法出版版逐字表；目前只有公开工作组材料和厂商测试树 | 取得合法出版版并逐字核对表头、行名、脚注；记录页码/版本 |
| OJ-02 | `120G.3.1` 的其他子条款是否在表外另设 Host TP1a jitter shall？ | 公开资料没有完整出版版全文 | 合法全文检索 `jitter/JRMS/J4u/J3u/EOJ/TJ/RJ/DJ` 并确认无 C2M Host 例外，或记录明确条款 |
| OJ-03 | Host TP1a output-jitter 若存在，规范指定 PRBS13Q、PRBS9Q 还是其他码型？ | PRBS13Q 只由邻接口 MOI/12-edge 方法支持 | 取得 C2M Host 专属条款或两家独立厂商同版本 C2M MOI 明确写出码型 |
| OJ-04 | Host TP1a 是否规定 12-edge 集合、R03/F30 子集、rise/fall 分开以及最差/平均规则？ | 未找到 Host 专属公开方法 | 合法条款或两家独立 C2M MOI 给出同一边沿集合和统计规则 |
| OJ-05 | Host output-jitter 是否要求外加串扰 lane、特定 aggressor 码型/相位？ | 公开 Host 测试树未列 jitter，缺少 crosstalk 配置 | 合法条款或 C2M 专属 MOI 给出可重复串扰配置 |
| OJ-06 | Host output-jitter 的 TX EQ/预加重是否固定管理档位，是否允许优化？ | 只有相邻接口“单一 TX EQ 设置”的公开方法线索 | C2M Host 专属条款/MOI 明确 TX EQ 状态、允许范围和判定方式 |
| OJ-07 | Host TP1a 专属 OJTF/CRU 带宽、斜率、CDR/SSC 条件是什么？ | 4 MHz/20 dB/dec 只在 C2C/EOJ 公开方法中出现 | C2M Host 条款或两个独立 C2M MOI 给出同一时钟恢复参数 |
| OJ-08 | Module TP4 是否存在独立 output-jitter shall，和 stressed-input Table 120G–8/11 如何区分？ | 公开树未见 TP4 jitter，出版版表未逐字核 | 合法出版版同时核对 Table 120G–3 与 120G–8/11，并保留“输出 vs 校准”语境 |
| OJ-09 | C2C `J4u` 的 `0.118`/`0.128 UI` 差异来自版本、脚注还是工具错误？ | Keysight 与 Tek 公开表不一致 | 取得对应出版版 Table 120F–1 和两家工具版本说明，逐项解释差异 |
| OJ-10 | Host 表征所需最小 transition 数、采样时长、置信度和不确定度预算是什么？ | Tek 的 3500 transition/10×8M 是实现线索，不是 Host 标准证据 | C2M Host 专属条款/MOI 给出统计要求，或项目批准一套明确的内部表征方案并标为非规范 |
| OJ-11 | 802.3ck-2022 与后续 802.3dj TP1a jitter 的边界是否在项目规范基线中有明文说明？ | 目前只有行业二手文章和未来标准讨论 | 收集正式发布版 802.3dj/相关修正案与项目基线，记录不得回溯套用的版本界线 |

> 本轮待核项共 **11 项（OJ-01～OJ-11）**。其中 OJ-01/OJ-02 决定“是否 N/A”，OJ-03～OJ-10 决定“若做非规范表征时如何保证可复现”，OJ-11 负责版本隔离。

---

## 12. 来源清单与支撑关系

### 12.1 IEEE/工作组公开资料（原始公开材料；不是出版版全文）

1. **IEEE P802.3ck D1.4，Annex 120G EH/VEC Values，Matt Brown，2021-01-27**（工作组公开文件）：
   <https://www.ieee802.org/3/ck/public/21_01/brown_3ck_01a_0121.pdf>
   - 第 2 页公开把 `TP1a (host output)` 对应到 `120G.3.1, Table 120G–1`，并列出 TP4/TP4a 的其他表。
   - 该文件用于条款/测试点结构佐证，不作为出版版完整表格替代。

2. **IEEE P802.3ck Draft 2.0 ballot comments/proposed responses**（工作组公开 ballot 响应，非出版版标准）：
   <https://www.ieee802.org/3/ck/comments/draft2p0/8023ck_D2p0_comments_proposedResponses.pdf>
   - 公开响应说明：把 jitter 参数加入 `Table 120G–8` 可能被误解为校准最终结果；另有响应指出加入 `Table 120G–1` 可能被误解为校准最终结果。用于“stress-input calibration ≠ Host TX output conformance”的边界判断。
   - 这是草案阶段讨论，不能代替 802.3ck-2022 出版版逐字条款。

3. **IEEE P802.3ck Task Force, May 2021 Annex 120G comment resolution**（工作组公开演示）：
   <https://www.ieee802.org/3/ck/public/21_05/brown_3ck_02a_0521.pdf>
   - 第 16～18 页展示 HI/MI stressed-input jitter calibration 的讨论，以及拟向表中加入 JRMS/J4u/EOJ 的草案意见；用于说明校准语境和版本演进。

4. **John Calvin 等，Review current EOJ measurement methodology**（IEEE 802.3 工作组公开演示，2020）：
   <https://www.ieee802.org/3/ck/public/20_10/calvin_3ck_01_1020.pdf>
   - 公开说明 `Table 120F–1` 与 `Table 162–10` 的 EOJ 位置、PRBS13Q、CRU 4 MHz/20 dB/dec，以及 12-edge 背景；用于邻接口方法，不用于 C2M Host 限值。

### 12.2 厂商公开资料（二手总结、非原文）

5. **Keysight N1091CKCA IEEE 802.3ck FlexDCA Conformance Application Methods of Implementation**（Keysight 厂商 MOI；二手总结、非 802.3ck 原文）：
   <https://www.keysight.com/cf/en/assets/9921-02964/reference-guides/N1091CKCA-IEEE-ck-Test-Software-MOI-1-10-0-0.pdf>
   - Host TP1a 选择树（约第 54～56 页/搜索结果页码）列出 Main Voltage、Transition Time、Output Waveform、Signaling Rate/Eye Mask、Return Loss，没有 Jitter 子项。
   - C2C TP0v/CR TP2/KR TP0v 章节另列 Jitter and Signaling Rate；C2C 的 JRMS/J4u/EOJ 表值用于邻接口对照。
   - 公开 MOI 中 C2C `J4u` 与其他版本/工具存在 `0.118`/`0.128 UI` 差异，故本文标存疑。

6. **Keysight D90103CKC IEEE 802.3ck Test Application MOI**（Keysight 厂商 MOI；二手总结、非 802.3ck 原文）：
   <https://www.keysight.com/us/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf>
   - 其目录/测试树将 Jitter and Signaling Rate 放在 TP0v/相邻接口；Host TP1a 部分仍是电压、Transition Time、Signaling Rate/Eye Mask、Output Waveform、RL。
   - 用于与 N1091CKCA 交叉验证“Host TP1a 未列 jitter 子项”。

7. **TekExpress 400G-TXE Electrical Compliance Solution 在线帮助**（Tektronix 厂商帮助；二手总结、非 802.3ck 原文）：
   <https://www.tek.com/en/sitewide-content/manuals/t/e/k/tekexpress-400g-txe-electrical-compliance-solution-for-real-time-oscilloscope-application-help>
   - `Uncorrelated jitter RMS and uncorrelated J3/J4 Jitter` 小节：J4u/J3u/JRMS 使用 PRBS13Q 的 12 个特定 transition；J4u/J3u 分位定义；至少 3500 个指定 transition、10 条 8M 波形的实现线索。
   - 限值表绑定 200GAUI-4/400GAUI-8 TP0a、AUI-C2C TP0v、CR TP2、KR TP0a，没有 C2M Host TP1a；这是第二个独立厂商对“Host TP1a 无 jitter 子项”的交叉证据。

8. **Keysight FlexDCA Output Jitter (PAM4) help**（Keysight 仪器帮助；通用实现资料、非 802.3ck 条文）：
   <https://helpfiles.keysight.com/scopes/FlexDCA-UG/Content/Topics/Jitter-Mode/Toolbar-Meas-Tables/a_OJitter_panel.htm>
   - 说明 PAM4 工具可显示 EOJ、J4u、JRMS，且 Jnu/JRMS/EOJ 是 12-edge output-jitter 量；用于解释工具报告量与规范行的区别。

### 12.3 行业二手资料（明确非原文）

9. **Electronic Design / Ethernet Alliance：How Emerging Ethernet Standards Will Propel Hyperscale Data Centers and ML Apps**（行业文章，二手总结、非 IEEE 原文）：
   <https://www.electronicdesign.com/technologies/communications/wired/ethernet/article/55267242/ethernet-alliance-how-emerging-ethernet-standards-will-propel-hyperscale-data-centers-and-ml-apps>
   - 文章称后续 P802.3dj 在 TP1a 引入 jitter specifications，并介绍 J4u、JRMS、EOJ 和 PRBS13Q 12-edge 背景。
   - 只能作为标准演进背景，不能把 802.3dj 草案/文章数字回填到 802.3ck C2M Host TP1a。

---

## 13. 本轮冻结结论

1. **判据状态**：对 400GAUI-4 C2M Host TX TP1a，当前公开证据未确认 802.3ck-2022 的规范性 output-jitter 限值；本项在现阶段冻结为 `N/A / scope closure`，而不是某个 UI 或 ps 的 PASS/FAIL。
2. **双源交叉**：Keysight N1091CKCA/D90103CKC 与 TekExpress 两个独立厂商公开测试树都把 J4u/J3u/JRMS/EOJ 放在 TP0v/TP2/KR 等邻接口，未列 C2M Host TP1a；关于“Host TP1a 无公开 jitter 子项”的方向一致。IEEE 工作组公开 ballot 响应进一步支持“校准参数不能冒充 Host output result”的边界。
3. **邻接口数字**：`JRMS 0.023 UI` 在 Tek/Keysight C2C 公开资料中一致；C2C `J4u` 在公开版本间出现 `0.118`/`0.128 UI`，因此不作单一数值冻结。所有换算均以 `UI = 18.823529 ps` 为基准，并明确标注“非 Host 判据”。
4. **激励与方法**：PRBS13Q、12-edge、4 MHz OJTF/CRU、BT 滤波和 3500 transition 等均可作为相邻接口/工程表征线索；尚未核到 C2M Host 专属 shall，不能写成 conformance 要求，也不使用 EH/VEC 的 CTLE+DFE 统计眼设置。
5. **下一动作**：先合法获取 802.3ck-2022 `Table 120G–1` 与 `120G.3.1` 完整文本，关闭 OJ-01/OJ-02；在此之前，报告模板把 Host TP1a output jitter 标为 characterization-only，并保留 OJ-03～OJ-11 待核。

---

## 14. 变更记录

- **2026-12-15**：第 2 步第 5 项建立；依据公开 Keysight/Tek MOI/帮助页和 IEEE 802.3 工作组资料，冻结“Host TP1a output-jitter 规范限值未公开确认”的范围结论；建立 OJ-01～OJ-11 待核项。
