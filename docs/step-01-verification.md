# IEEE 802.3ck 第 1 步收尾核对

核对日期为 2026-12-09。技术基线为 IEEE Std 802.3-2022 及其 Amendment 4（IEEE Std 802.3ck-2022），范围是 100G／200G／400G 的 C2M、C2C、KR 和 CR 电接口。本文使用公开的 IEEE 目录、工作组文件和厂商资料。下文引用后续项目材料时，只取其中明确回顾 ck 的部分。

**证据怎么读。** “已确认”表示发布目录、发布后对 ck 条文的直接引述或相互支持的公开证据足以回答该问题。“草案交叉支持”表示多个来源支持同一数值或规则，但数字、比较符或脚注尚缺发布版的直接佐证。“存疑”列出缺哪项证据。草案页码和表号只用于找到所引资料。前三项是文献核对，设备激励均不适用。

## 1. 正式发布日

**已确认。2022-09-21 批准，2022-12-28 正式发布。** IEEE SA 把两日分别列在 Board Approval 与 Published 字段，IEEE 802.3 工作组致 ITU-T 的公函也同时列出这两个日期，并明确写为 Amendment 4。IEEE Xplore 的出版元数据同为 12 月 28 日。未找到支持 12 月 26 日为正式发布日期的同级证据。[IEEE SA 标准目录][sa-ck] · [IEEE 工作组公函，第 2 页][liaison] · [IEEE Xplore][xplore]

**核对对象与判据。** 对象为 ck 出版记录；激励不适用。观察发布机构的日期字段与公函的出版记录，两者一致即可确认发布日期。26 日说法的出处仍不明，不影响发布日期结论。

## 2. Clause 161 的主题

**已确认。Clause 161 定义 100GBASE-P PHY 的码字交织 Reed–Solomon 前向纠错子层（RS-FEC-Int）。** 在本轮的 ck 基线中，适用对象是 100GBASE-CR1 和 100GBASE-KR1。Clause 91 是默认 RS-FEC 路径，支持交织选项的 PHY 可通过 Clause 73 自动协商选择工作模式。200G／400G 即使采用码字交织，其 PCS/FEC 应查 Clause 119。[IEEE 维护请求 1417 的正式章名][cl161] · [IEEE 对 ck 协商条文的回顾，第 13 页][fec-an] · [Ultra Ethernet 规范的分速率对照][uec]

**核对对象与判据。** 对象是子层、PHY 和模式；激励不适用。观察章名、PHY 类型和协商结果，仅在选择相应 FEC 模式时引用相应计数器。本项已关闭。维护请求在此仅用来核对章名。

## 3. Cor 1 与 Cor 2 的直接影响

| 勘误 | 已确认的直接修改 | 对本专题的影响和来源 |
|---|---|---|
| IEEE 802.3-2022/Cor 1-2024 | 更正 Clause 149、165 中多千兆汽车以太网 PHY 的 MDI 回波损耗规格。 | 两条均在本专题四类接口的电气条款之外。不能依据这项修改更换 ck 的 ERL 门槛。[IEEE SA][cor1] · [IEEE Xplore][cor1x] |
| IEEE 802.3-2022/Cor 2-2026 | 已发布。更正 Clause 166 中汽车光以太网发射机失真优值 TDFOM 的归一化系数。 | 直接修订对象为光发射机计算。ck 的 C2M、C2C、CR、KR 电测限值不因这一勘误而改写。[IEEE SA][cor2] · [ANSI 出版条目][ansi2] |

**核对对象与判据。** 对象是两项基础标准勘误；激励不适用。观察各勘误的正式范围是否点名本专题条款。两者均未直接修改 Clause 161–163 或 Annex 120F、120G、162A–D、163A–B。本结论限于这两项勘误直接改动的范围，未对其他维护请求、后续修正案及所有间接引用做全文审计。[ck 新增条款目录][sa-ck] · [Cor 1][cor1] · [Cor 2][cor2]

## 4. COM 的 3 dB 判给谁

COM（Channel Operating Margin，通道工作裕量）以直通和串扰路径的 S 参数、规定的参考收发机及封装模型为输入，从参考接收机采样处的有效信号和等效噪声得到 dB 裕量。配置相同才能比较结果。接收机干扰容限试验也会用 COM 校准激励，但 DUT 要通过的是第 7 节的错误率测试。[IEEE 计算与试验关系][com-why] · [Keysight 方法说明，第 11 页][ks-rxapp]

| 测谁 | 激励或计算输入 | 观察点 | 通过判据与证据 |
|---|---|---|---|
| 100GBASE-CR1、200GBASE-CR2、400GBASE-CR4 的无源线缆组件 | 各被测 lane 的直通、规定的 NEXT／FEXT 串扰路径；按规定模型分别做 Test 1、Test 2，两者的封装传输线长度不同 | 两端线缆组件测试夹具之间，TP1 至 TP4；逐 lane、逐模型记录 COM | **162.11.7 对组件规定最低 COM ≥ 3 dB**，每条 lane 的两次计算各自达标。公开审议文本明确用 `shall`，工作组表和发布后产品资料分别复核了最低数值。本文见到的逐字措辞来自公开草案摘录。[含 shall 的摘录][cable-shall] · [组件表][cable-table] · [厂商发布后资料，仅引第 4 页 COM 行][cable-data] |
| CR 整通道（两端主机 PCB、连接器、线缆组件） | 级联整个互连的 S 参数及主机模型 | TP0 至 TP5 | **162.10 所引 Annex 162A 为资料性附录。** 工程公开资料把 3 dB 用作整通道验证目标；不能凭此判定两端 PMD 通过，也不能取代组件测试。附录最终稿对应 3 dB 的逐字表述仍存疑。[IEEE 资料属性说明，第 6 页][cr-info] · [Samtec 整通道与组件两个实例，第 4、7、15 页][samtec] |
| 芯片间 C2C（100GAUI-1、200GAUI-2、400GAUI-4）与背板 KR（100GBASE-KR1、200GBASE-KR2、400GBASE-KR4）的通道 | 各自的通道 S 参数、封装和参考接收机配置 | TP0 至 TP5 的通道 | **草案交叉支持。** 120F.4.1 与 163.10.1 各列最低 COM 3 dB；同表把建议性插损单独标出。两类接口要各用本条款的参数。KR 有直接展示强制措辞的工作组文本；C2C 发布版逐字措辞待核。[两类通道参数，第 10–11 页][channel-table] · [KR、CR、C2C 的 COM 配置对照，第 10–12 页][com-config] · [KR 条文沿革][kr-com] · [处理三处封装模型的审议记录][cable-shall] |
| C2C 接收机干扰容限校准；C2M 收发端 | C2C 在规定测试通道加入宽带噪声；C2M 按方向使用输出眼或已校准的压力输入 | C2C 表 120F–5 的 COM **Target** 栏；C2M 的输出眼或接收错误计数 | C2C 校准目标也是 3 dB，DUT 另读 FEC 符号错误比。对 C2M 主机或模块端口，公开的 120G 表不支持设通用 COM ≥ 3 dB 门槛。[C2C 校准目标与 Max 列并排的表][rx-ran] · [另一版试验表，第 5 页][rx-kr] · [C2M 输出表][tx-tables] |

## 5. ERL 的定义、参数与参考值

ERL（Effective Return Loss，有效回波损耗）量化指定端口看到的反射对数据信号的影响。用 VNA 扫频或等效方法取得该参考面的差模反射 S 参数，按 93A.5 形成带限脉冲时域反射响应，再按规定的门控、加权与统计条件换算为 dB。一次特定频率的回波损耗读数不能代入 ERL 栏。表中的绝对下限、相对参考值的差和算法输入各有不同用途。[IEEE 的 ERL 方法说明][erl-method] · [ck D3.2 的参数引用修订，第 4 页][erl-tables] · [Keysight 的 S 参数测量说明][ks-tx]

| 测谁 | 激励／输入与观察点 | 通过判据与证据 |
|---|---|---|
| C2M 主机 TX、RX | 测端口反射。TX 观察 TP1a，RX 观察 TP4a | **两端口各自 ERL ≥ 7.3 dB**。[发布后对 ck 的回顾，第 42 页][erl-recap] · [主机输出表][tx-tables] · [主机和模块输入表][rx-erl] |
| C2M 模块 TX、RX | 同法。TX 观察 TP4，RX 观察 TP1 | **两端口各自 ERL ≥ 8.5 dB**。[发布后对 ck 的回顾][erl-recap] · [模块输出表][tx-tables] · [模块输入表][rx-erl] |
| CR 主机 TX、RX | 用主机一致性测试板（HCB）测端口反射；TX 看 TP2，RX 看 TP3 | **两端口各自 ERL ≥ 7.3 dB**。[发布后对 ck 的回顾][erl-recap] · [IEEE 公开 TX/RX 对照表，第 4 页][cr-host] |
| CR 线缆组件 | 按组件参数，分别从 TP1 和 TP4 看入组件 | **适用时两端 ERL 均 ≥ 8.25 dB**。公开表注给出组件 COM **> 4 dB** 时豁免此项。早期正文仅明确 COM **< 4 dB** 时必须满足；**恰等于 4 dB 时，最终正文与脚注如何界定仍存疑**。豁免只涉及这一组件 ERL 项。[组件参数表及脚注][cable-table] · [正文与脚注并列，第 4 页][erl-boundary] · [发布后对数值的回顾][erl-recap] |
| C2C、KR 收发器端口 | 在夹具外侧，TX 看 TP0v、RX 看 TP5v；用实际夹具 S 参数及规定参考模型求参考 ERL | 比较 **dERL = 实测 ERL − 参考 ERL**，公开资料支持下限 **−3 dB**。163A 给参考计算，163B 给示例；换夹具要重算参考值。[IEEE 对 TX/RX 的对照][derl] · [RX 已关闭评议第 67 项][derl-ballot] · [Keysight 差值定义及 TX 表][ks-tx] |
| C2C、KR 通道本身 | 以对应输入参数从通道两端评价反射 | 120F.4.3 和 163.10.3 的**通道 ERL 下限 9.7 dB** 有两份工作组资料支持。CR 组件的 COM 豁免不能据此外推。[通道参数表][channel-table] · [ck 已接受的通道 ERL 处置][erl-channel] · [有关豁免的评议][exception] |

**已核的算法参数示例。** C2M 主机使用表 120G–2、模块使用表 120G–6，另从表 120F–8 补齐 93A.5 所需参数。反射信号长度 N 分别为**主机 800 UI、模块 400 UI**。N 是参与计算的反射记录长度。脉冲过渡时间、夹具门控时延、窗函数及目标错误比也影响结果；它们应连同参考面记录。各接口的完整参数组以及最终夹具门控取值仍待核，本笔记未给出通用时延常数。[D3.2 已接受的参数表引用][erl-tables] · [ck 参数表，第 13 页][erl-n] · [发布后对两项 N 值的回顾][erl-n2]

## 6. 四类参考通道与夹具

| 测谁 | 激励或参考通道 | 观察点／夹具 | 该步怎样判读 |
|---|---|---|---|
| C2M 主机和模块，Annex 120G | 主机输出按规定参考接收机评价。模块输出先在 TP4 捕获波形，再嵌入规定的主机 PCB 响应，分别评价所测输出模式的近端、远端眼。RX 用已校准的压力信号。 | HCB 对应主机 TX **TP1a**、RX **TP4a**。模块一致性测试板（MCB）对应模块 TX **TP4**、RX **TP1**。模块近／远端是对同一采集波形使用的参考路径。 | TX 按该端口的眼高（EH）、垂直眼闭合（VEC）等输出表判读；RX 先验压力，再读第 7 节的 BER。[源自 ck 的两张测试点图，第 6 页][c2m-tp] · [模块通道嵌入法][c2m-near] · [输出表][tx-tables] |
| C2C 芯片间电通道，Annex 120F | 通道 COM 使用本接口模型。接收机干扰容限另设低损、高损测试通道，并用规定的宽带噪声校准。 | 通道边界 TP0、TP5；收发器测试夹具外侧 TP0v、TP5v。记录夹具 S 参数，使实测与参考模型位于同一测试面。 | 通道看 120F.4；端口反射看 dERL；干扰容限看 120F.3.2.4 的错误计数。[通道与夹具说明][channel-table] · [测试点和夹具评议][derl] · [接收参数表][rx-ran] |
| KR 背板，Clause 163 | 通道包括背板与相连板路、连接器。COM 计算和 RX 的低／高损干扰测试分别保留配置。 | TP0 至 TP5 代表封装与板的接口之间的通道；TX 在夹具输出 TP0v，RX 在夹具输入 TP5v。163A 给出随夹具计算参考值的方法，163B 提供示例夹具。 | 163.10 看通道；端口和 RX 干扰容限分别回到 163.9.2、163.9.3。示例夹具参数不可代替实物夹具的表征。[背板与线缆测试点图][channel-fig] · [夹具说明，第 12–13 页][channel-table] · [KR 接收试验][kr-rxmethod] |
| CR 主机、无源线缆组件与整通道，Clause 162 | 主机配 HCB；线缆组件两端配 MCB 或规定的等效夹具。整通道还应计入两端主机板路与连接器。夹具的规定损耗要保留在指定参考面。 | 主机 TX **TP2**、RX **TP3**；组件 **TP1 至 TP4**；整通道 **TP0 至 TP5**。162B 查夹具，162C 查 MDI，162D 查主机及组件外形资料。 | 162.9 判主机端口；162.11 判组件；162A 用于整通道预算。一次组件测试不能覆盖主机的 TX/RX。[Ethernet Alliance 夹具图，第 12 页][ea] · [IEEE 对附录分工的说明][cr-annex] · [资料性整通道，第 6 页][cr-info] |

**存疑。** 上轮用语“A 参考通道”缺少可定位的标准全称、接口及图表号。能确认的是上表四套具体方法。目前没有证据将它们统称为一条跨接口通用的“A 参考通道”。工作组公开的示例通道文件可用于仿真；引用前应注明文件对应哪项测试。[IEEE ck 模型与工具目录][models]

## 7. RX 的误码与 FEC 判据

**压力校准与 DUT 判定各有观察点。** C2M 在校准链上看压力眼的 EH、VEC 等量，再接入 DUT 计错。C2C、KR 的干扰容限试验用带噪声的测试通道完成压力校准。误比特数、出错 FEC 符号数、不可纠码字数和丢帧数各有分母，记录中应写清计数位置、lane 范围和测试时长。[C2M 与 C2C 判据摘录][rx-ran] · [实际计数方法讨论，第 11、17–19 页][rx-healey]

| 测谁 | 激励 | 观察点与统计口径 | 通过判据与证据 |
|---|---|---|---|
| C2M 主机 RX，120G.3.3.5 | 主机适用的短或长模式、规定正弦抖动及速率范围；主压力信号在 **TP4 校准**，从 **TP4a 施加**。 | 接入被测主机后读所测 AUI 的错误计数。用 PRBS31Q 时，对该 AUI 各 lane 的 BER 取平均。 | **BER < 10⁻⁵**，覆盖该模式要求的各压力条件。[发布后摘录][rx-ran] · [另一组作者对 ck 的预算复核][rx-nicholl] · [校准点与施加点][rx-cal] · [AUI 的计数范围][rx-count] |
| C2M 模块 RX，120G.3.4.3 | 高损、低损**分别校准、两种都测**，并覆盖规定的正弦抖动与速率范围；主压力信号在 **TP1a 校准**，从 **TP1 施加**。 | 接入被测模块后统计本 AUI 的 BER。有效 BASE-R 码流可按规定用 FEC 解码器的错符号数除以接收**比特数**估计 BER。 | 两种损耗条件均须 **BER < 10⁻⁵**。压力眼校准通过只说明可以开始测 DUT。[发布后摘录][rx-ran] · [Keysight 接收说明，第 11 页][ks-rxapp] · [校准与施压][rx-cal] · [计数程序][rx-count] |
| C2C RX 干扰容限，120F.3.2.4 | 对各被测接收 lane 施加低／高损测试通道和已校准的宽带干扰。 | 读被测 lane 的 FEC 符号错误比；120F.3.2.4 i) 另允许用 PRBS31Q 直接计比特。 | 表 120F–5 的 FEC 符号错误比 **最大值为 10⁻⁴**。选择该 PRBS31Q 方法时，BER 门槛为规定的符号错误比除以 10，即 **10⁻⁵**。此换算限于该试验路径。[表 120F–5][rx-ran] · [发布后独立作者复引，第 11 页][rx-healey] |
| CR PMD RX 干扰容限，162.9.5.3 | 低／高损通道，规定信号和干扰；公开表列 FEC 编码的扰码空闲序列。 | 主机 RX 处于 TP3 一侧。在相邻 FEC 或 PCS 读取各 lane 的错符号计数，**所有 lane 的错符号数之和 ÷ 所有 lane 传送的 FEC 符号总数**（162.9.5.3.5）。 | **草案交叉支持 10⁻³**。公开旧版表写 **< 10⁻³**。发布后资料确认正式表 162–16 的计数定义，缺该版完整数值行，严格比较符保留待核。[ck 试验表摘录，第 17 页][rx-cr] · [ck 已关闭评议第 201 项][rx-ballot] · [发布后对计数定义的直接引述，第 19 页][rx-healey] |
| KR PMD RX 干扰容限，163.9.3.5 | 按 93C 方法和 163 的例外，分别在低／高损通道对接收 lane 施加校准干扰。 | 针对各被测接收 lane 计 FEC 符号错。多 lane 实现应核对物理 lane 与 PCS／FEC 计数器的映射。 | **草案交叉支持最大值 10⁻³**。较晚公开材料定位到表 163–9；正式表的完整数值行与等号仍待核。公开回顾指出 KR/C2C 的 lane 计数归属有歧义。[低／高损试验表，第 5 页][rx-kr] · [已关闭评议第 201 项][rx-ballot] · [较晚条款定位][kr-rxmethod] · [发布后计数讨论][rx-healey] |

**完整链路另行观察。** CR/KR 的 PMD 链路 BER 分配值 **2.4 × 10⁻⁴** 与上表的干扰容限错误符号比是两个指标。到完整 400GbE PHY 的 MAC 服务接口，可用最小帧间隙的 64 字节帧测丢帧率（FLR），对应目标 **< 6.2 × 10⁻¹¹**。从 FEC 前 BER 推算 FEC 后表现还要考虑错误是否成串及其在码字中的分布，不能只用一个平均 BER 推出实测 FLR。[IEEE 对 ck 的 PMD BER 与整 PHY 要求的说明，第 32 页][link-budget] · [Keysight 的接口对照表，第 11 页][ks-rxapp] · [IEEE 对 MAC 服务接口与帧条件的说明，第 5 页][flr]

**仍存疑。** CR 与 KR 干扰容限表最终版的严格比较符、KR/C2C 在具体架构下逐物理 lane 的计数归属、各码型下可执行的统计时长及置信判定，均未达到本轮双源核对条件。不能把“零个不可纠码字”或“仪器没有报警”用作统一通过判据。

[sa-ck]: https://standards.ieee.org/ieee/802.3ck/7322/
[xplore]: https://ieeexplore.ieee.org/document/9999414
[liaison]: https://ieee802.org/3/minutes/mar23/outgoing/IEEE_802d3_to_ITU_SG15_OTNT_0323_Redacted.pdf#page=2
[cl161]: https://www.ieee802.org/3/maint/requests/maint_1417.pdf#page=1
[fec-an]: https://www.ieee802.org/3/dj/public/23_1128/brown_3dj_01a_2311.pdf#page=13
[uec]: https://ultraethernet.org/wp-content/uploads/sites/20/2026/01/UE-Specification-1.0.2-1.pdf#page=548
[cor1]: https://standards.ieee.org/ieee/802.3-2022_Cor_1/11529/
[cor1x]: https://ieeexplore.ieee.org/document/10841976
[cor2]: https://standards.ieee.org/ieee/802.3-2022_Cor_2/12048/
[ansi2]: https://webstore.ansi.org/standards/ieee/ieee8022022cor2026
[com-why]: https://www.ieee802.org/3/ck/public/19_03/healey_3ck_01_0319.pdf#page=2
[cable-shall]: https://www.ieee802.org/3/ck/public/21_05/heck_3ck_02_0521.pdf#page=3
[cable-table]: https://www.ieee802.org/3/cy/public/sep21/diminico_kadry_3cy_01a_9_28_21.pdf#page=5
[cable-data]: https://www.formericaoe.com/files/TCP-K1632-42E%20V0.1.pdf#page=4
[cr-info]: https://grouper.ieee.org/groups/802/3/dj/public/23_11/diminico_3dj_01_2311.pdf#page=6
[samtec]: https://suddendocs.samtec.com/notesandwhitepapers/samtec-paper_validation-of-achieving-100-gbs-signaling-per-electrical-lane-over-2-meters-of-passive-twinaxial-copper-cable_designcon-2020.pdf
[channel-table]: https://www.ieee802.org/3/ck/public/21_05/sun_3ck_01b_0521.pdf#page=10
[com-config]: https://www.ieee802.org/3/ck/public/adhoc/jun30_21/mellitz_3ck_adhoc_01_063021.pdf#page=10
[kr-com]: https://www.ieee802.org/3/ck/public/21_01/brown_3ck_05_0121.pdf#page=3
[tx-tables]: https://www.ieee802.org/3/df/public/23_0523/ran_3df_01_230523.pdf#page=10
[erl-method]: https://www.ieee802.org/3/ck/public/20_01/healey_3ck_01a_0120.pdf#page=8
[erl-tables]: https://www.ieee802.org/3/ck/comments/draft3p2/8023ck_D3p2_final_closedcomments.pdf#page=4
[ks-tx]: https://www.keysight.com/tr/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf
[erl-recap]: https://www.ieee802.org/3/dj/public/24_11/ran_3dj_01a_2411.pdf#page=42
[rx-erl]: https://www.ieee802.org/3/ck/public/21_07/brown_3ck_02b_0721.pdf#page=15
[cr-host]: https://www.ieee802.org/3/cy/public/sep21/diminico_kadry_3cy_01a_9_28_21.pdf#page=4
[erl-boundary]: https://www.ieee802.org/3/ck/public/21_01/diminico_3ck_02_0121.pdf#page=4
[derl]: https://www.ieee802.org/3/ck/public/20_10/kochuparambil_3ck_04_1020.pdf
[derl-ballot]: https://www.ieee802.org/3/ck/comments/draft1p3/8023ck_D1p3_final_closedcomments_sortedByNumber.pdf#page=19
[erl-channel]: https://www.ieee802.org/3/ck/comments/draft1p4/8023ck_D1p4_final_closedcomments.pdf#page=3
[exception]: https://www.ieee802.org/3/ck/public/21_09/sun_3ck_01_0921.pdf#page=2
[erl-n]: https://www.ieee802.org/3/ck/public/21_07/brown_3ck_01a_0721.pdf#page=13
[erl-n2]: https://ieee802.org/3/dj/comments/D1p1/8023dj_D1p1_closedcomments_clause_240918.pdf#page=44
[c2m-tp]: https://grouper.ieee.org/groups/802/3/dj/public/adhoc/electrical/23_0223/lusted_3dj_elec_230223.pdf#page=6
[c2m-near]: https://www.ieee802.org/3/ck/public/21_05/brown_3ck_02a_0521.pdf#page=31
[channel-fig]: https://www.ieee802.org/3/ck/public/adhoc/mar23_22/mellitz_3ck_adhoc_01a_032322.pdf#page=2
[ea]: https://ethernetalliance.org/wp-content/uploads/2023/06/30607-EA-2023-Tech-Webinar-Ethernet-in-DesignPostEvent_final.pdf#page=12
[cr-annex]: https://www.ieee802.org/3/ck/public/19_09/diminico_3ck_01_0919.pdf#page=2
[models]: https://www.ieee802.org/3/ck/public/tools/
[rx-ran]: https://www.ieee802.org/3/dj/public/23_07/ran_3dj_01_2307.pdf#page=4
[rx-nicholl]: https://www.ieee802.org/3/dj/public/23_07/nicholl_3dj_01_2307.pdf#page=5
[rx-healey]: https://www.ieee802.org/3/dj/public/23_11/healey_3dj_01a_2311.pdf#page=11
[rx-cal]: https://www.ieee802.org/3/ck/public/21_09/brown_3ck_02_0921.pdf#page=38
[rx-count]: https://www.ieee802.org/3/ck/public/22_01/brown_3ck_02b_0122.pdf#page=9
[rx-cr]: https://www.ieee802.org/3/ck/public/21_07/dawe_3ck_01_0721.pdf#page=17
[rx-kr]: https://www.ieee802.org/3/ck/public/20_07/brown_3ck_02_0720.pdf#page=5
[rx-ballot]: https://www.ieee802.org/3/ck/comments/draft1p3/8023ck_D1p3_final_closedcomments.pdf#page=12
[kr-rxmethod]: https://www.ieee802.org/3/ck/public/21_07/brown_3ck_01a_0721.pdf#page=10
[link-budget]: https://www.ieee802.org/3/df/comments/D1p1/8023df_D1p1_comments_final_id.pdf#page=32
[ks-rxapp]: https://www.keysight.com/content/dam/keysight/en/doc/gate/application-notes/Conformance-Testing-of-800G-Ethernet-Links-for-the-Data-Center.pdf#page=11
[flr]: https://ieee802.org/3/400GPL/public/2605/brown_400GPL_01b_2605.pdf#page=5
