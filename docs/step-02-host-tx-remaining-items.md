# 第 2 步：400GAUI-4 C2M Host TX @ TP1a 剩余测项定界

- 任务标记：`CK-STEP2-06-SCOPING-20261216`
- 核对日期：2026-12-16
- 建议仓库路径：`docs/step-02-host-tx-remaining-items.md`
- 基线：IEEE 802.3ck-2022；本轮仅用公开资料定界，没有访问或绕过付费／会员标准原文。
- 本轮交付：剩余项目地图、证据边界、待核问题和后续顺序；不是完整测量教程，也不是 DUT 合规测试报告。

## 1. 结论先行

**Host TX @ TP1a 仍有 10 个独立参数需要推进，第 2 步尚不能收尾转入 C2M RX。**
这里将 TX enabled／disabled、AC common-mode LF／FB 分开计数；一个参数的上、下限合并计为一项。
这 10 项由 Keysight Host 测试树及总表、Tektronix Host 参数映射、IEEE 公开 Table 120G–1 展示交叉支持，并非根据通用 PAM4 测量菜单推测。[S1][S2][S4][S5]

1. 差分输出峰峰值：TX enabled、TX disabled，共 2 项。
2. DC common-mode、single-ended 输出电压、AC common-mode LF、AC common-mode FB，共 4 项。
3. Steady-state voltage `vf`，1 项。
4. ERL、common-mode to differential return loss `RLdc`、differential termination mismatch，共 3 项。

**建议下一轮第六项实做：TX enabled 状态的 differential peak-to-peak output voltage，上限 750 mV。**
750 mV 已由 Keysight、Tektronix 独立公开资料核对一致，另有 IEEE 接受该数值的评论处理记录；具体波形统计、带宽和状态条件留给该项实做关闭。[S1][S2][S5][S8]

本轮没有发现可新增为独立 Host TP1a 判据的 RLM、SNDR、EW／ESMW／mask-hit、纯 `RLdd`／`RLcc` 曲线或 preset／coefficient 扫描项目。
这个“没有”限定于已核对的 Host 表项和测试树；TX EQ、precoding 是否另有表外功能性要求，仍列待核，不能扩大解释成整份标准对它们毫无要求。

### 1.1 前五项沿用，不重新评估

| 已落仓项目 | 沿用状态 |
| --- | --- |
| Host EH @ TP1a | ≥10 mV；已完成 |
| Host VEC @ TP1a | ≤12 dB；已完成 |
| Transition Time | Short ≥10 ps／Long ≥15 ps；已完成 |
| Signaling Rate | 53.125 GBd ±50 ppm；已完成；标称 UI 沿用 18.823529 ps |
| Output Jitter | N/A／scope closure；公开证据未确认规范性 shall／限值；OJ-01—OJ-11 保留 |

以上是用户给定的仓库冻结基线，不计入本轮 10 个剩余项目，也不因工具内部出现 jitter 计算而重开第五项。

### 1.2 分类与证据口径

| 标记 | 本文含义 |
| --- | --- |
| **N：规范性 shall 判据（公开转述）** | 多类公开资料共同指向 Host output 要求及 Table 120G–1 表项；不代表已经逐字核对出版版原文 |
| **I：informative** | 必须有证据说明标准本身将其列为信息性内容；厂商的 Information Only 标签不能自动证明这一点 |
| **C：厂商 characterization／辅助计算** | 可帮助调试或求解其他指标，本身没有本轮确认的独立 Host 通过判据 |
| **A：邻接口项** | Module TP4、C2C、KR、CR 或其他标准的项目；不套用到本轮 Host TP1a |
| **D：已完成** | 前五项的冻结状态 |
| **U：存疑／待核** | 证据不足以确认适用范围、方法或出版版逐字对应 |

“数值已确认”均指**公开资料交叉一致**。Keysight 与 Tektronix 算两个独立发布方；同一家公司的 datasheet、help、演讲稿不能算三家独立来源。
IEEE 工作组评论记录是其讨论及处理结果的一手资料；展示的表格或条文片段不是完整出版版标准。

## 2. 测试树覆盖核查：分组名不等于新增判据

Keysight 本轮使用的 D90103CKC MOI 为 Version 1.22.0.0，September 2026；但其 Host 章节仍明确引用 P802.3ck/D3.3 草案，因此不能把文档更新日期当作出版版逐字核验凭证。[S1]（p.2、53）

| Keysight Host 分组／位置 | 实际列出的项目 | 本轮处理 |
| --- | --- | --- |
| Main Voltage，Figure 15，p.54–56 | TX disabled／enabled 差分峰峰值、AC CM LF／FB、DC CM、single-ended | 6 个剩余参数，全部保留 |
| Transition Time，Figure 16，p.57 | Rise time、fall time | D；由已完成第三项覆盖 |
| Signaling Rate and Eye Mask，Figure 17，p.58–59 | Signaling Rate、EH、VEC | D；没有据此另加 mask-hit、EW 或 ESMW |
| Output Waveform，Figure 18，p.60 | `vf`、ERL TP1a | 2 个剩余参数；分组名本身不另算一项 |
| Return Loss PNA/ENA，Figure 19，p.61 | Common-mode to Differential Output Return Loss | 1 个剩余参数，即 `RLdc` |
| Utilities，p.73–74 | Auto-tune CTLE／DFE Eye Opening TP1a，以及求解过程中的中间量 | C；服务既有 EH／VEC，不新增 Host jitter／SNDR／COM 判据 |
| Host 总表 Table 3，p.53 | 另列 differential termination mismatch | 测试树没有对应独立自动化叶项，仍须作为第 10 个剩余参数保留 |

TekExpress 400G-TXE 的当前 datasheet 在 IEEE 802.3ck 映射中明确区分 `TP1a C2M Host`、`TP4 C2M Module` 和 `TP0v C2C`；其 Host 电压项目与上述前 7 个参数相符。[S2]
ERL、`RLdc`、端接失配的存在及判据由 Keysight 总表与 IEEE 公开完整表交叉，Tektronix 公开演讲稿的 Host 表另作佐证。[S1][S4][S5]
**示波器软件缺少某个自动化按钮，不等于相应规范表项不存在。**

## 3. 剩余项目盘点总表

所有观察面均为 Host TX 的 TP1a；以下“有”指独立 Host 表项已找到。
表内条款号来自公开表格交叉，出版版全部脚注／PICS／逐字对应统一由 RM-01 跟踪。

| 编号 | 参数 | 有／无／存疑与分类 | 公开交叉一致的通过判据 | 主要交叉来源 | 条款线索及待核 |
| --- | --- | --- | --- | --- | --- |
| M01 | Differential p-p，TX enabled | 有；N | ≤750 mV | Keysight [S1]、Tek [S2]、IEEE [S5][S8] | Table 120G–1；120G.5.1；RM-03 |
| M02 | Differential p-p，TX disabled | 有；N | ≤35 mV | Keysight [S1]、Tek [S2]、IEEE [S5] | Table 120G–1；120G.5.1；RM-04 |
| M03 | DC common-mode output voltage | 有；N | −0.3 V ≤ VCM_DC ≤2.8 V | Keysight [S1]、Tek [S2]、IEEE [S5] | Table 120G–1；120G.5.1；RM-05 |
| M04 | Single-ended output voltage | 有；N | 每根信号线的电压须在 −0.4 V 至3.3 V 范围内 | Keysight [S1]、Tek [S2]、IEEE [S5] | Table 120G–1；120G.5.1；RM-05 |
| M05 | Peak-to-peak AC CM，LF | 有；N | VCM_LF ≤32 mV | Keysight [S1]、Tek [S2]、IEEE [S5][S6] | Table 120G–1；120G.5.1；RM-06 |
| M06 | Peak-to-peak AC CM，FB | 有；N | VCM_FB ≤80 mV | Keysight [S1]、Tek [S2]、IEEE [S5][S6] | Table 120G–1；120G.5.1；RM-06 |
| M07 | Steady-state voltage `vf` | 有；N | vf ≤375 mV；本轮未确认 Host 最小值要求 | Keysight [S1]、Tek [S2][S3]、IEEE [S5][S8] | Table 120G–1；120G.5.3；RM-07 |
| M08 | Effective return loss，ERL | 有；N | ERL ≥7.3 dB | Keysight [S1]、IEEE [S5]；Tek [S4] 佐证 | 120G.3.1.2；RM-08 |
| M09 | Common-mode to differential-mode return loss，RLdc | 有；N | 不低于 Equation (120G–1) 对应的频率曲线；本文不冻结曲线系数及频段 | Keysight [S1]、IEEE [S5]；Tek [S4] 佐证 | 120G.3.1.1；RM-09 |
| M10 | Differential termination mismatch | 有；N | ≤10%；测量频率及定义细节待核 | Keysight [S1]、IEEE [S5]；Tek [S4] 佐证 | 120G.3.1.3；RM-10 |

M01—M10 的存在及表中数值／方向，至少有两个独立发布方支持；M09 只确认公式引用和最小值方向，**没有声称其整条 mask 已双源复核**。
M03、M04 的上下限是各自参数的边界，不能与峰峰值互换；M10 的百分比也不是 PAM4 电平间距失配比例。

## 4. 逐项证据与判据四问

### 4.0 共同边界

- **测谁：**400GAUI-4 C2M Host TX；以 TP1a 为验收参考面，按 lane 分别记录。本项目不接受用四条 lane 的平均结果掩盖单 lane 超限。
- **夹具：**公开 Tek 资料说明以 HCB 接入 Host；Keysight 支持对测试电缆去嵌入。实际去嵌入范围必须维持 TP1a，不能顺手去掉 Host 本身通道而把观察面移到芯片端。[S1]（p.18）[S4]（p.11）
- **激励：**Keysight 主电压组及 `vf` 流程标注 PRBS13Q；这不是“剩余所有测试均以 PRBS13Q 激励”的证明，尤其不能用于 TX disabled 或 VNA 反射测量。[S1]（p.54、60）
- **均衡：**本轮剩余参数不按 EH／VEC 的参考接收机 CTLE＋DFE 统计眼结果验收；DUT 自身 TX EQ、测量滤波、参考面处理仍需按各项核对。
- **共性待核：**各项的 lane／aggressor 状态、规定负载、TX EQ 状态和例外条件尚未完全逐条关闭，统一记录于 RM-02；不得擅填“其他 lane 全关”或“必须 PRBS31Q”。

以上逐 lane 留档是本项目的执行要求；出版条文针对不同测项的具体状态组合及适用脚注，仍以 RM-01／RM-02 关闭结果为准。

### 4.1 M01：TX enabled 差分峰峰值

- **测谁：**已使能 Host 发射输出，保留其实际通道与 TX 设置。
- **给什么激励：**Keysight Host 方法明确使用 PRBS13Q；IEEE 接受新增 `vf` 的评论也说明了 PRBS13Q 下直接峰峰值的依赖性。规定码型的出版版适用范围仍随 RM-03 核对。[S1][S8]
- **在哪观察：**TP1a 差分输出波形；测量峰峰值，不读取 EH／VEC 均衡后眼高作为替代。
- **哪条判据：**≤750 mV；比较方向及数值由 [S1][S2][S5][S8] 一致支持。极值／分布尾部、滤波、记录长度与 TX EQ 状态留 RM-03。

### 4.2 M02：TX disabled 差分峰峰值

- **测谁：**被置为 disabled 的 Host 输出；这是不同于 enabled 的状态测试。
- **给什么激励：**进入被禁用状态，Keysight 要求采集信号没有有效数据跳变；不能因父分组写 PRBS13Q 就要求禁用输出仍发有效 PRBS。[S1]（p.54）
- **在哪观察：**TP1a 残余差分波形；如何进入／验证禁用状态、邻 lane 活动及滤波例外待 RM-04。
- **哪条判据：**残余差分峰峰值 ≤35 mV，见 [S1][S2][S5]；不是 enabled 的另一个幅度档位。

### 4.3 M03：DC common-mode 输出电压

- **测谁：**Host 输出的直流共模，不是 Module 的共模耐受能力。
- **给什么激励：**Keysight 主电压组给出 PRBS13Q；是否所有相关输出状态都要覆盖，仍待 RM-02／RM-05。
- **在哪观察：**TP1a 两根线对规定参考地的 DC 信息；Tek help 说明其 ATI 测量路径不能直接测 DC，需输入外部 DMM 测得的 DC 值。[S3]（“DC common mode output voltage”）
- **哪条判据：**−0.3 V 至2.8 V；上下限由 [S1][S2][S5] 一致支持。经过 DC block 后丢失的基线不能视为已经验证；状态、负载和统计口径待 RM-05。

### 4.4 M04：Single-ended 输出电压

- **测谁：**同一 Host lane 的正、负两根输出线，各自对参考地检查。
- **给什么激励：**主电压组 PRBS13Q 是厂商流程线索；与 M03 的偏置／状态条件一起核对。
- **在哪观察：**TP1a 两根线的单端波形及 DC 基线；Tek help 的方法依赖先有 DC 测量，再结合 AC 波形极值。[S3]（“Single-ended output voltage”）
- **哪条判据：**每根线最低值 ≥−0.4 V、最高值 ≤3.3 V。[S1][S2][S5] 差分峰峰值通过不能代替此项；基线恢复细节待 RM-05。

### 4.5 M05：AC common-mode LF

- **测谁：**Host 输出的低频交流共模分量。
- **给什么激励：**Keysight Host 主电压组 PRBS13Q；邻 lane、DUT TX EQ 的强制状态尚不以通用 PAM4 页面代替。
- **在哪观察：**TP1a 双单端采集所形成的共模信号。Keysight 给出低通及按分布尾部取峰峰值的流程；这些实现参数留 RM-06 在专轮核对。[S1]（p.55）
- **哪条判据：**VCM_LF ≤32 mV，属于峰峰值要求；[S1][S2][S5][S6] 一致，不是 RMS 32 mV。

### 4.6 M06：AC common-mode FB

- **测谁：**Host 输出 full-band 交流共模，不是“只有高频段”的共模。
- **给什么激励：**与 M05 同属厂商 Host 主电压流程；是否可完全复用采集条件，需先关闭 RM-06。
- **在哪观察：**TP1a 共模信号的规定全带宽响应；IEEE R2-20／R2-4 的处理记录已明确由 HF 调整为 broadband／full-band。[S6]
- **哪条判据：**VCM_FB ≤80 mV，峰峰值；[S1][S2][S5][S6] 一致。LF 与 FB 分别满足，不能把两个上限相加生成第三条限值。

### 4.7 M07：Steady-state voltage vf

- **测谁：**Host 输出的线性拟合响应所定义的稳态电压；不是 C2C 的 `dvf`。
- **给什么激励：**Keysight 明确 PRBS13Q；IEEE D2.2 #37 的接受记录给出该方法的 PRBS13Q 背景与实际 TX EQ 条件。[S1][S8]
- **在哪观察：**TP1a 差分波形经 linear-fit 提取脉冲后计算；Tek help 将 `vf` 定义为线性拟合脉冲求和再除以采样归一化量 M。[S3]
- **哪条判据：**vf ≤375 mV。[S1][S2][S5][S8] 不能仅由“750 mV 的一半”推定已经通过；完整积分区间、拟合参数及符号计数待 RM-07。

### 4.8 M08：ERL

- **测谁：**Host 输出在 TP1a 呈现的有效反射特性。
- **给什么激励：**获取适用状态下的反射 S 参数；Keysight 的 ERL 步骤实际读取 S 参数文件，不能沿用所在分组的 PRBS13Q 标题当作 ERL 激励。[S1]（p.60）
- **在哪观察：**以 TP1a 校准／处理后的反射数据计算 ERL；Keysight 调用 COM 工具执行此计算，但这不等于另加 COM 通道裕量通过门限。
- **哪条判据：**ERL ≥7.3 dB。[S1][S5][S4] 完整参数、夹具延迟及引用表组合待 RM-08；不是给一条普通 RL 曲线选一个频点读数。

### 4.9 M09：模式转换反射 RLdc

- **测谁：**Host 输出端的 common-mode to differential-mode 反射转换。
- **给什么激励：**校准后的网络分析测量，建立对应共模激励／差模响应；不是 PRBS 的眼图测量。
- **在哪观察：**TP1a 的混合模式反射响应。Keysight Host Return Loss 项指向 PNA／ENA 及对应模式转换测量。[S1]（p.61）
- **哪条判据：**RLdc 不低于 Equation (120G–1) 的规定曲线。[S1][S5] 曲线系数、频段、端口顺序和符号方向均留 RM-09，不从低清图或 OCR 硬补数字。

### 4.10 M10：Differential termination mismatch

- **测谁：**Host 输出差分端接的不匹配；不是 PAM4 三个眼的电平间距不匹配。
- **给什么激励：**适用于端接测量的方法及频率；本轮证据不足，不能填写 PRBS13Q，也不能直接写成 ck-2022 强制 1 MHz。
- **在哪观察：**TP1a 端接；仪器、偏置、负载、归一化定义及校准方式待 RM-10。
- **哪条判据：**≤10%，由 Keysight 与 IEEE 完整表一致支持，Tek 表亦作佐证。[S1][S5][S4]

IEEE Maintenance Request 1424 明确指出 Annex 120G 的端接失配测量频率未指定，并提议增加“at 1 MHz”；本次检索的官方索引仍显示 Ready for Ballot。[S10][S11]
这证明存在需要追踪的维护问题，不能据此声称 1 MHz 已成为本项目冻结基线中的正式要求。

## 5. 其他候选项：有、无与存疑的边界

| 候选 | 结论与分类 | 测谁／激励／观察的界定 | Host TP1a 通过判据与处理 |
| --- | --- | --- | --- |
| Level linearity／RLM／PAM4 电平失配 | 无已确认独立 Host 表项；A，Host 调试值可为 C | Tek 将 RLM 映射到 C2C TP0v；Host 若记录电平统计，必须注明其采集及处理方法 | 不移植 C2C RLM 门限；端接失配另有 M10，二者不同。[S1][S2][S5] |
| Output waveform | 有测试分组，没有额外同名总体判据 | Host PRBS 波形用于 vf；同组 ERL 另用 S 参数 | 已拆为 M07／M08，不再多算一项。[S1] |
| Eye mask／EW／ESMW | 无已确认新增 Host 独立表项；已有 EH／VEC 为 D | Host 统计眼的方法归前两项；不能由菜单词 Eye Mask 推出新的激励／mask 模板 | IEEE D3.3 R3-13 增加 ESMW 的提案被拒；未采用提案数值不登记为规范限值。[S1][S5][S9] |
| 纯差模反射 RLdd mask | 无已确认独立 Host mask；差模反射相关要求由 M08 检查 | Host 反射 S 参数；与 ERL 计算关联 | 不新增未经证实的频率 mask；不把 ERL 与普通 RLdd 曲线等同。[S1][S5] |
| 纯共模反射 RLcc mask | 无已确认独立 Host mask | 若仪器记录 RLcc，只能按记录目的注明端口、激励和参考面 | 不能以 M09 的 RLdc 冒充 RLcc；未找到 Host 独立通过曲线。[S1][S5] |
| TX EQ preset／coefficient range／step size | 独立 Host 测项未发现；A／U | C2C 的系数扫描在其自身观察点进行；Host 实际 TX EQ 是输出测量的状态条件 | 不导入 C2C preset／步进门限；表外 Host 能力或管理 shall 留 RM-11。[S1][S2][S8] |
| Precoding | 独立 Host 电气测试未发现；功能适用性 U | DUT 功能状态／码型映射问题，不能假设是另一条示波器幅度判据 | D2.0 #234 的 C2M optional precoding 增加提案被拒；最终全篇适用性留 RM-12。[S12] |
| SNDR、SCMR、SNRISI、Rpeak、dvf、dRpeak、dERL 等 | 无已确认独立 Host 表项；A，部分内部计算为 C | 在各自接口／测试流程规定的波形或 S 参数上计算 | 其他菜单有此项不等于 Host 需要过同一门限。[S1][S2][S5] |
| Level PRBS Pattern／Level RMS PRBS Pattern | 厂商其他接口的 Information Only 输出；A／C | 需按所在接口、模式和工具版本解释 | 不因 Information Only 字样将其写成 IEEE 的 informative Host 条款。[S1] |
| Auto-tune CTLE／DFE及其 jitter／noise／pulse 中间量 | 有辅助功能；C | 用于已完成的 EH／VEC 参考接收机求解 | 没有另行确认的 Host 通过限值；保持 Output Jitter 的 scope closure。[S1]（p.73–74） |

**Informative 分类结论：**本轮未确认可新增为独立 IEEE informative Host TP1a 测项的项目；不为了填满分类而虚构一项。
对“独立 Host 项未发现”的判断依赖当前表、两家接口映射及有关评论记录，出版版全篇检索边界仍归 RM-01、RM-11、RM-12。

## 6. 邻接口隔离表

此表仅用于防止误套，不展开邻接口的合规教程；所列数值不加入 Host TP1a 判定。

| 邻接口／来源位置 | 易误移植项目或数值 | 本轮隔离规则 |
| --- | --- | --- |
| Module TX TP4；[S2][S5] | Differential p-p：Short ≤600 mV、Long ≤845 mV | 不代替 Host enabled 的750 mV；Host 总表没有这一双档幅度行 |
| Module TX TP4；[S5] | 共模项涉及 output 与 tolerance 等不同语义 | 不把 Host DC 输出范围直接贴到 Module；不从厂商通用标题推断二者定义相同 |
| C2C TX TP0v；[S1][S2] | RLM ≥0.95，以及 SNDR、SCMR、SNRISI、系数范围／步进等 | RLM 数值只在邻接口栏登记；其他数值不在本轮冻结 |
| C2C 的 TP0v／TP0a 等不同参考面；[S1][S2] | EQ 扫描、波形变化量及 S 参数要求 | 必须先识别具体参考面及接口；不能把它们统一改标 TP1a |
| KR／CR；[S1][S2] | Linearity、jitter、coefficient、training 等 | 属其自身接口方法；本轮不搬运数值或训练流程 |
| CR TX TP2；[S1][S2] | 同名 output voltage／return loss 等 | TP2 在这些 CR 测试条目中属于 CR；不能仅因工具共同展示就标成 C2C Host 点 |
| Host RX TP4a、Module RX TP1 | RX 压力信号、耐受要求 | 不列 Host TX TP1a 剩余项；留第 3 步 |

## 7. 已发现的资料差异及处理

| 差异 | 处理结果 |
| --- | --- |
| IEEE 2021 D2.1 表曾列 enabled 870 mV、AC CM 17.5 mV RMS | 历史草案值；不作为本轮基线。后续接受记录和当前多源表支持750 mV及 LF／FB 峰峰值口径。[S7][S8][S6] |
| D3.2 讨论页及 Tek 2025 演讲表仍出现 HF 名称；当前 MOI／datasheet 使用 FB | 最终 R2-20／R2-4 处理记录及2023 IEEE表支持 FB。名称／范围已可收敛；实际软件是否实现该范围由 RM-06 关闭。[S4][S5][S6][S13] |
| Tek 通用 AC CM 方法段含 TP0v、preset／TX EQ off 条件 | 不能直接移植 Host；IEEE C2M 方法讨论明确存在 EQ-off 例外。Host 专用方法仍须核对。[S3][S13] |
| vf 最初评论建议的子条款号与后期表不同 | 本文使用当前多源表的120G.5.3，不沿用建议栏中的120G.5.4。[S1][S5][S8] |
| TekExpress 自动化目录未覆盖全部网络／端接项目 | 由 Keysight 总表与 IEEE 完整表补齐；软件覆盖范围不裁减规范范围。[S1][S2][S5] |
| 最新 MOI 仍引草案；同一文档部分通用方法沿用不同接口描述 | 仅将相符的 Host 表项与交叉值冻结；不能将整本 MOI 当作出版版逐字替身。[S1][S3] |

上述版本差异没有推翻本轮 10 项的定界；涉及操作细节或正式生效状态的部分继续保留待核。

## 8. 待核清单：RM-01—RM-12，共 12 项

每项均为未关闭；“值已由公开资料一致确认”和“全部规范条件已关闭”是两种不同状态。

| 编号 | 待核问题／缺少的证据 | 关闭条件 |
| --- | --- | --- |
| RM-01 | 出版版 Table 120G–1、全部引用条款、脚注与 PICS 未逐字核对；负面判断不涵盖全篇 | 合法获得适用出版版或足够的正式公开对照材料，完成表项、脚注和 PICS 对照，记录版本及适用更正 |
| RM-02 | 每项 TP1a 夹具／负载／去嵌入边界，lane／aggressor 及输出模式条件未全部核齐 | 在各实做文档给出接口专属出处，明确保留的 Host／HCB 路径、移除的测量路径及所有 lane 状态；禁止以跨 lane 平均代替逐 lane 留档 |
| RM-03 | Enabled 750 mV 的规定码型、记录长度、极值或概率统计、滤波及 TX EQ 条件未完整双源闭合 | 至少两份适用于 Host TP1a 的方法资料对齐；区分标准要求与厂商默认值，写出完整比较量后关闭 |
| RM-04 | Disabled 状态进入／验证方法、残余波形的带宽及邻 lane 条件；通用无滤波描述与 ck 特定滤波提示未厘清 | 获取 Host disabled 专用状态和测量条件，解释滤波适用例外；给出可复现的35 mV 比较量 |
| RM-05 | DC CM／single-ended 的基线、参考地、负载、状态覆盖及极值统计；AC-coupled 仪器的 DC 恢复 | 对齐 Host 方法并说明 DMM／DC 路径与 AC 波形如何组合，分别形成 DC 区间和两根线电压边界的判定 |
| RM-06 | LF／FB 的具体滤波、尾部概率、采集时长与 TX EQ 条件；旧 HF 实现能否代表最终 FB | 用最终公开评论记录和当前 Host 专用方法核对名称、带宽、统计及 EQ 例外；确认软件配置不再采用旧 HF／RMS 口径 |
| RM-07 | vf 的线性拟合参数、求和区间、码型周期／symbol 计数及实际 TX EQ 条件尚未全部核齐 | 取得适用于120G.5.3的完整参数链并与第二来源校对；解释 MOI 中 bit／symbol 用词，形成可执行计算说明 |
| RM-08 | ERL 的完整参数表组合、S 参数参考面、夹具延迟和数据处理规则未冻结 | 核对120G.3.1.2的全部引用及 Host 参数；使用明确版本的实现／配置文件重现计算，确认7.3 dB 的适用范围 |
| RM-09 | Equation (120G–1) 曲线系数、频段、混合模式端口约定及校准面未双源核完 | 两份可靠公开方法或合法出版版加公开方法一致，逐段列曲线并校核方向；与 RLdd／RLcc／RX 相反方向区分 |
| RM-10 | 端接失配定义、归一化分母、测量方法／频率，以及 Maintenance1424最终适用状态 | 确定采用的正式基线及1424是否已被纳入；若用1 MHz作方法约定，显式区分约定与 ck-2022 原要求，并给出10%的完整计算口径 |
| RM-11 | Host 是否在 Table120G–1之外另有 TX EQ／preset／coefficient 能力、控制或扫描 shall | 完成适用条款与功能边界核查，给出存在／不存在独立测试义务的证据；存在时再增加明确项目，不先套 C2C 门限 |
| RM-12 | Precoding 的最终 C2M 功能适用范围及其对测试序列的影响；#234 被拒不能穷尽全篇 | 核对最终 PMA／C2M 功能条文和测试码型状态；明确哪些必须、可选或不适用，并区分功能检查与 TP1a 电气判据 |

OJ-01—OJ-11 是前一项已有的待核集合，不计入本轮 RM 的12项，也未在本轮宣告关闭。

## 9. 后续顺序建议

以下是项目推进顺序，不是 IEEE 规定的测试顺序；每个独立参数预计一轮，遇到关键证据缺口时先关闭问题，不伪造完成状态。
本轮“定界”不占一个新增参数的完成名额。

| 后续项目序号 | 参数 | 预计 | 排序理由 |
| --- | --- | --- | --- |
| **第六项** | **M01：TX enabled differential p-p ≤750 mV** | **1轮** | 独立限值及码型线索最清楚，先建立输出波形、TP1a和电压测量条件 |
| 第七项 | M02：TX disabled differential p-p ≤35 mV | 1轮 | 紧接 enabled，明确状态切换与残余输出测量 |
| 第八项 | M03：DC common-mode | 1轮 | 先确定 DC 路径、参考地和基线，为单端电压提供基础 |
| 第九项 | M04：Single-ended voltage | 1轮 | 复用已核清的 DC 基线，分别检查两根线的上下边界 |
| 第十项 | M05：AC common-mode LF | 1轮 | 转入共模信号的滤波与统计口径 |
| 第十一项 | M06：AC common-mode FB | 1轮 | 复用共模连接，重点排除旧 HF 与 full-band 的混用 |
| 第十二项 | M07：Steady-state voltage vf | 1轮 | 在直接电压量之后引入线性拟合，说明为何不是简单峰峰值换算 |
| 第十三项 | M08：ERL | 1轮 | 转入 S 参数及参考模型计算，独立核清参数链 |
| 第十四项 | M09：RLdc | 1轮 | 沿用网络分析连接经验，核清混合模式方向与整条频率曲线 |
| 第十五项 | M10：Differential termination mismatch | 1轮 | 单独处理端接定义和维护请求的基线问题，避免被自动化树遗漏 |

RM-11／RM-12 作为范围核查线索并行跟踪；只有找到明确的 Host 独立测试义务才追加轮次。
第 2 步转入 C2M RX 前，应完成上述参数的文档与判读口径，逐项处置 RM；对仍无法关闭的事项明确保留，而非把工具未实现或资料不足改写成 Pass。

## 10. 来源清单与支撑范围

页码指 PDF 页码；网页无固定页码时给可检索章节名。本轮使用公开网页、厂商文档和 IEEE 工作组公开文件，没有使用非授权标准镜像。

### 10.1 厂商公开资料：均为二手总结、非原文

- **[S1] Keysight — Methods of Implementation, D90103CKC IEEE 802.3ck Test Application。** 厂商公开；**二手总结、非原文**。Version1.22.0.0／September2026见p.2；Host总表p.53，Figure15–19及方法p.54–61，Utilities p.73–74，测试电缆去嵌入p.18。支持完整测试树、10项的表项映射、全部 Host 数值及厂商方法线索；不能据其D3.3引用宣称已读出版原文。
- **[S2] Tektronix — TekExpress 400G Transmitter Test Datasheet，61W-61202-6。** 厂商公开；**二手总结、非原文**。定位“IEEE802.3ck100GAUI-1,200GAUI-2,400GAUI-4 measurements”。支持前7项的独立数值核对及 Host／Module／C2C 区分；网页其他标准的表格不混入本轮。
- **[S3] Tektronix — TekExpress 400G-TXE Electrical Compliance Solution for Real Time Oscilloscope Application Help。** 厂商公开；**二手总结、非原文**。定位 DC common mode output voltage、Single-ended output voltage、Steady state voltage、Peak-peak AC common mode voltage。支持 DC／单端路径、vf 定义和通用方法的接口边界；与[S2]同一发布方，不另算独立第二家。
- **[S4] Tektronix／Jimmy Chung — Ethernet 400G/800G 解決方案。** 厂商公开；**二手总结、非原文**。封面日期2025-03-19；p.11为HCB说明，p.12转述Host应满足Table120G–1，p.17展示Host表。支持规范性类别及网络／端接项目的厂商佐证；该表AC项仍见HF旧标签，不用于推翻当前FB命名。网页解析标题可能显示模板名称，以封面题名为准。

### 10.2 IEEE 官方公开材料：一手工作记录，非出版版全文

- **[S5] IEEE802.3df／Adee Ran — Details and possible resolutions for fault signaling comments，May2023。** 官方公开工作组材料；p.10完整展示Table120G–1及Table120G–3。支持当前Host项目地图、限值方向及邻接口区分。只使用其展示的120G表，不将df故障信令提案并入ck基线。
- **[S6] IEEE P802.3ck D3.2 final closed comments，2022-06-02。** 官方公开评论处理记录。p.2 R2-20、p.10 R2-4支持LF32mV／FB80mV及名称变更；p.4 R2-6提供ERL引用表补充线索。R2-6并非R2-7，且该条显示Response W，不能只因文件名含closed就宣称该条所有问题已闭合。
- **[S7] IEEE802.3ck／Matt Brown — Annex120G comments，D2.1阶段公开材料，2021年7月目录。** 官方公开工作组材料；p.13完整历史Host表。仅用于解释870mV／17.5mV RMS等旧口径及项目演进，不作为当前数值基线。
- **[S8] IEEE P802.3ck D2.2 final closed comments，2021-10-13。** 官方公开评论处理记录；p.7 comment#37。最终接受结果支持vf375mV及differential p-p750mV；同时提供PRBS13Q／linear-fit／实际TX EQ的由来。区分建议栏与最终响应，未采用的450mV等不作现行限值。
- **[S9] IEEE P802.3ck D3.3 final closed comments，2022-07-11。** 官方公开评论处理记录；p.1–2 R3-13。支持新增ESMW提案被拒的事实；Comment R／Response U。它不授权把提议的ESMW数值变成验收线。
- **[S10] IEEE802.3 Maintenance Request1424 — Add measurement frequency。** 官方公开维护请求；p.1，针对IEEE802.3ck-2022／Annex120G。支持端接失配测量频率缺失及1MHz修订提议，不证明提议已经正式生效。
- **[S11] IEEE802.3 Revision Requests — All requests。** 官方公开状态索引；定位1424。本次检索显示Ready for Ballot；作为维护状态快照，不替代最终出版／生效证明。
- **[S12] IEEE P802.3ck D2.0 final unsatisfied comments。** 官方公开评论处理记录；p.11 comment#234。支持为C2M新增optional precoding的该项提案被拒，Comment R／Response U；不能据此推断所有最终C2M precoding功能均不存在或被禁止。
- **[S13] IEEE802.3ck／Matt Brown — Annex120G comments，D3.2阶段，2022年6月目录。** 官方公开工作组材料；p.4展示120G.5.1讨论线索，支持关注共模统计及TX EQ-off例外；其HF标签须结合[S6]的最终处理理解，不能单独作为现行FB方法依据。

[S1]: https://www.keysight.com/pr/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf
[S2]: https://www.tek.com/en/datasheet/tekexpress-400g-txe
[S3]: https://www.tek.com/en/sitewide-content/manuals/t/e/k/tekexpress-400g-txe-electrical-compliance-solution-for-real-time-oscilloscope-application-help
[S4]: https://map-assets.tek.com/map-assets/taiwan/PDF/20250320_TEK%20DAY-Hsin-Chu_Ethernet_400G-800G_solution.pdf
[S5]: https://www.ieee802.org/3/df/public/23_0523/ran_3df_01_230523.pdf
[S6]: https://www.ieee802.org/3/ck/comments/draft3p2/8023ck_D3p2_final_closedcomments.pdf
[S7]: https://www.ieee802.org/3/ck/public/21_07/brown_3ck_02b_0721.pdf
[S8]: https://www.ieee802.org/3/ck/comments/draft2p2/8023ck_D2p2_final_closedcomments.pdf
[S9]: https://www.ieee802.org/3/ck/comments/draft3p3/8023ck_D3p3_final_closedcomments.pdf
[S10]: https://www.ieee802.org/3/maint/requests/maint_1424.pdf
[S11]: https://www.ieee802.org/3/maint/requests/all.html
[S12]: https://www.ieee802.org/3/ck/comments/draft2p0/8023ck_D2p0_final_unsatisfiedcomments.pdf
[S13]: https://www.ieee802.org/3/ck/public/22_06/brown_3ck_01_0622.pdf

## 11. 本轮冻结结论

- 保留10个独立剩余Host参数；规范性类别依据公开转述交叉，出版版逐字对应继续待核。
- 下一轮第六项实做为TX enabled differential p-p，公开一致上限750mV；本轮不把其完整测量流程提前宣告关闭。
- 数值已双源核对的项目按第3节登记；RLdc仅冻结公式引用及方向，完整曲线不冻结。
- AC common-mode采用LF／FB峰峰值分类；保留vf与端接失配，避免由自动化菜单造成遗漏。
- RLM、独立eye mask／ESMW、纯RLdd／RLcc、系数扫描及precoding不在证据不足时补造Host电气判据。
- 前五项保持仓库冻结状态；本轮新增待核为RM-01—RM-12，共12项。
