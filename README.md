# IEEE 802.3ck 一致性测试

100 Gb/s 每通道电接口（100G/200G/400G 以太网）的一致性测试专题：AUI C2M/C2C、KR 背板、CR 铜缆的发射/接收一致性。形式为教程与交互仿真，长期逐渐迭代，每次只推进一小步。

- 专题：802.3ck 一致性测试（side chat）
- 第一轮 ChatGPT 对话：https://chatgpt.com/c/6b18d527-6ef8-83e9-872c-6dbe43eb1ab6（2026-12-09，目标与路线图）
- 仓库：https://github.com/mopaaa5/compliance-8023ck

## 目标

1. **接口—测项映射**：对 AUI C2M/C2C、KR、CR 四类接口，讲清各自 TX/RX 测项、测试点与判据来源。
2. **方法学**：TX 眼图/抖动/波形/ERL，RX 压力眼/灵敏度/干扰容限/误码，通道/COM/参考通道，夹具/参考面/去嵌入/校准。
3. **可复现的测试与判读能力**：能区分 DUT、通道、夹具与配置造成的问题，不把仿真结果当作实测结论。
4. **交互仿真与教学工具**：Three.js/SVG 形式，做 TX 眼图/抖动、ERL、COM/参考通道、RX 压力眼、夹具等交互演示，明确标注不是认证结果。

## 范围

覆盖：AUI C2M、C2C，KR 背板，CR 铜缆；TX/RX/通道/夹具四条方法线。

不覆盖：替代 IEEE 原文或编造限值；为商业产品做认证；把仿真当作测量；与一致性测试无直接关系的深层 PHY 数字逻辑/FEC 内部实现或 MAC 实现；光接口测试（光功率、OMA、TDECQ）不作为主线。

## 与 802.3dj 的对照（要点）

- 802.3ck：100 Gb/s 每通道，PAM4，约 53.125 GBd；802.3dj：200 Gb/s 每通道，PAM4，约 106.25 GBd。53.125/106.25 GBd 是 PAM4 符号率，不直接等同于净数据速率。
- 速率翻倍后：模拟带宽约 40 GHz 级变为约 80 GHz 级；TX/RX 信号完整性、压力眼与容限测试在更高频率下更严格；FEC 符号错误统计更受关注；通道损耗/串扰/均衡挑战更大；对示波器、误码仪、信号源的带宽要求更高；夹具带宽/损耗/校准更严格。
- 先把 802.3ck 本身学扎实，dj 对照以后需要时再单独立章。

## 八步路线图

每步统一结构：测谁 → 激励 → 观察点 → 判据。

### 第 1 步：标准基线与接口索引（本轮规划落点）

- 测谁：标准定义的 C2M、C2C、KR、CR 接口。
- 激励：梳理标准规定的信号模式、通道和测试条件。
- 观察点：条款、附录、测试点 TP、测试参数表。
- 判据：每个接口都能追溯到正式标准条款，能够区分规范性要求与推荐值。

### 第 2 步：400GAUI-4 C2M 发射机测试

- 测谁：Host 输出端和 Module 输出端。
- 激励：PAM4 测试序列及规定的工作模式。
- 观察点：TP1a、TP4a，输出波形、眼图、抖动、ERL 等。
- 判据：Annex 120G 中的发射机参数、测试条件和限值。

### 第 3 步：400GAUI-4 C2M 接收机测试

- 测谁：Host 输入端和 Module 输入端。
- 激励：校准后的压力眼、抖动及规定的干扰条件。
- 观察点：TP4a、TP1a，接收机输入容限和误码表现。
- 判据：Annex 120G 中相应接收机压力输入、容限及误码要求。

### 第 4 步：400GAUI-4 C2C 收发测试

- 测谁：芯片到芯片的双向发射机和接收机。
- 激励：规定的测试码型、参考通道及干扰条件。
- 观察点：C2C 测试点、眼图、抖动、COM 和接收机干扰容限。
- 判据：Annex 120F 中的发射机、接收机及通道要求。

### 第 5 步：400GBASE-CR4 铜缆测试

- 测谁：铜缆两端的 PMD 收发器及线缆通道。
- 激励：规定的 PAM4 测试码型及参考铜缆通道。
- 观察点：TP2、TP3 等 PMD 测试点，以及发射波形、接收压力、线缆特性。
- 判据：Clause 162 和相关附录中的 TX/RX、线缆及接口要求。

### 第 6 步：400GBASE-KR4 背板测试

- 测谁：背板两端的 KR PMD 收发器及背板通道。
- 激励：规定的测试码型、参考背板通道和接收机压力条件。
- 观察点：TP0、TP5、发射机输出、接收机输入、通道损耗与均衡表现。
- 判据：Clause 163 和相关附录中的发射机、接收机及通道要求。

### 第 7 步：COM、参考通道与夹具方法学

- 测谁：C2C、KR、CR 等适用接口的通道与测试夹具。
- 激励：标准参考通道模型、S 参数和规定的测试条件。
- 观察点：插入损耗、回波损耗、串扰、COM、ERL 和去嵌入结果。
- 判据：适用条款规定的 COM、通道参数及夹具参考值；区分强制要求与推荐条件。

### 第 8 步：综合一致性测试与交互仿真

- 测谁：上述四类接口的典型 DUT 和完整测试链。
- 激励：组合 TX/RX 测试码型、压力条件和参考通道。
- 观察点：示波器、误码仪、VNA、仿真器及分析软件。
- 判据：标准参数逐项满足，并能用可追溯的测试记录说明结果；仿真与实测分开验收。

依赖顺序：1 标准基线与接口索引 → 2 C2M TX → 3 C2M RX → 4 C2C 收发 → 5 CR4 收发 → 6 KR4 收发 → 7 COM/通道/夹具 → 8 综合测试与交互仿真。C2M、C2C、CR、KR 分开推进，不混成一套教程：它们共享 PAM4 技术基础，但测试参考面、通道定义和判据并不完全相同。

## 第 1 步落点：版本基线与接口索引

收尾核对笔记：[docs/step-01-verification.md](docs/step-01-verification.md)（2026-12-09 第二轮，第 1 步已关闭）。

### 版本基线表

| 项目 | 内容 | 状态 |
| --- | --- | --- |
| 基础标准 | IEEE Std 802.3-2022 | 已确认 |
| 本修正案 | IEEE Std 802.3ck-2022，IEEE 802.3-2022 Amendment 4：100/200/400 Gb/s 电接口，基于 100 Gb/s 信令 | 已确认 |
| IEEE-SA 批准 | 2022-09-21 | 已确认 |
| 正式发布 | 2022-12-28 | 已确认（IEEE 802.3 工作组致 ITU-T 公函，2023 年 3 月） |
| 新增内容 | Clause 161–163，Annex 120F、120G，Annex 162A–162D，Annex 163A、163B | 已确认 |
| 后续修正 | IEEE 802.3-2022/Cor 1-2024、Cor 2-2026 均已发布 | 已核对：Cor 1 更正 Clause 149/165 汽车以太网 MDI 回波损耗，Cor 2 更正 Clause 166 汽车光 TDFOM，均未直接改写 ck 四类电接口判据 |

### 条款地图

| 接口 | 标准位置 | 细分 |
| --- | --- | --- |
| C2C | Annex 120F | 120F.1、120F.2、120F.3；120F.3.2.4 接收机干扰容限；120F.3.2.5 接收机抖动容限 |
| C2M | Annex 120G | 120G.1、120G.2、120G.3；120G.3.3 Host 侧输入；120G.3.4 Module 侧输入；120G.5 电气特性 |
| CR | Clause 162，Annex 162A–162D | 162A 测试点/通道预算/通道方法；162B 测试夹具；162C MDI；162D PMD 外形定义 |
| KR | Clause 163，Annex 163A、163B | — |

注意：120F 与 120G 不可互换；CR 与 KR 不能因为波形相似就共用判据。

### 接口索引卡 A：400GAUI-4 C2M

- 接口类型：AUI C2M；总标称速率 400 Gb/s；通道数 4；每通道信令 100 Gb/s；每通道符号率 53.125 GBd；调制 PAM4
- 介质：Host PCB 走线、连接器及模块电接口
- 标准位置：Annex 120G
- 测量对象：Host 发射机、Module 接收机、Module 发射机、Host 接收机
- 关键测项：TX 输出波形、眼图、眼闭合、抖动、ERL；RX Stressed Input、压力眼、输入容限；Channel ILdd、通道损耗和规定的测试条件；Fixture Host/Module 测试夹具、参考面及去嵌入
- 关键测试点：TP1a（Host TX）/ TP1（Module RX）；TP4（Module TX）/ TP4a（Host RX）——TP1/TP4 为模块侧参考面，TP1a/TP4a 为主机侧参考面，不可混用
- 判据意识：不能只看眼图是否张开。应分别按照 Host 输出、Module 输出、Host 输入和 Module 输入的对应要求，核对各自测试点、模式和表格限值。TP1a、TP4a 是主机侧的测试点，模块侧对应 TP1、TP4；不是简单地把两个点都当作 Host 输出测量位置。

### 接口索引卡 B：400GBASE-CR4

- 接口类型：CR 铜缆 PMD；总标称速率 400 Gb/s；通道数 4；每通道信令 100 Gb/s；每通道符号率 53.125 GBd；调制 PAM4
- 介质：双轴铜缆（Twinax）
- 标准位置：Clause 162
- 测量对象：铜缆两端 PMD 发射机、铜缆两端 PMD 接收机、铜缆组件及连接器、完整通道
- 关键测项：TX 输出波形、眼图、抖动、发射机相关指标；RX 接收机压力、输入容限及误码表现；Channel 插入损耗、回波损耗、串扰、ERL、COM；Fixture TP、测试夹具、MDI 及参考通道
- 关键附录：162A 测试点、通道预算和通道方法；162B 测试夹具；162C MDI；162D PMD 外形定义
- 判据意识：铜缆组件不能仅凭四条通道都能正常传输就认为合格。还必须区分 PMD 发射机、PMD 接收机、铜缆组件以及通道级要求。CR 的 COM 和 ERL 要求必须进一步区分规范性与推荐性：Annex 162A 中的通道要求，不能看到一个建议的 COM 数值就直接写成所有 DUT 的强制通过门槛，后续要回到正式发布标准核对原文中的 shall、should 和 may。400GBASE-CR4 属于 100GBASE-CR1、200GBASE-CR2、400GBASE-CR4 这一代际系列。

## 已确认的事实与待核查事项

### 已确认（已用公开二手资料交叉核对）

- 802.3ck 已正式发布；定位为 IEEE 802.3-2022 Amendment 4；新增 Clause 161–163、Annex 120F、120G、162A–162D、163A、163B（IEEE 官方标准页面、IETF BibXML 记录、GlobalSpec 三方一致）。
- 批准日 2022-09-21（IEEE 官方页面、IETF BibXML、GlobalSpec 一致）。
- 条款地图：162/163 为 CR/KR，120F/120G 为 C2C/C2M（CodingBox 条款地图、AMD DS956 合规表、Altera F-Tile 合规表一致）。
- 每通道信令 100 Gb/s，PAM4 符号率 53.125 GBd（公开解读与厂商合规表一致；厂商表中的 106.25 Gb/s 为含开销的线速率，即 53.125 GBd × 每符号 2 bit，不等于净数据速率）。
- C2M 代表接口 400GAUI-4；CR 代表接口 400GBASE-CR4。

### 存疑 / 待核查（第二轮之后仍余）

第二轮核对已逐项处理上一轮的存疑清单，结论与来源见 [docs/step-01-verification.md](docs/step-01-verification.md)。以下为本轮之后仍未达到双源核对条件的项：

- CR/KR 干扰容限表（表 162–16、表 163–9）出版版的严格比较符与完整数值行待核；草案交叉支持 10⁻³，正式表只确认了计数定义。
- KR/C2C 在具体架构下逐物理 lane 的计数归属有歧义，待核。
- 各码型下可执行的统计时长及置信判定未核；不能把“零个不可纠码字”或“仪器没有报警”用作统一通过判据。
- CR 线缆组件 ERL 豁免在 COM 恰为 4 dB 时的边界：公开表注写 COM > 4 dB 豁免，正文仅明确 COM < 4 dB 时必须满足，等于 4 dB 时最终正文与脚注如何界定仍存疑。
- “A 参考通道”作为四类接口统一名称无证据；只确认四套各自的参考通道与夹具方法，不宜默认存在一条跨接口通用的 A 参考通道。
- Cor 1/Cor 2 之外对 ck 条款的间接引用变化未做全文审计。
- COM、ERL 和 RX 压力眼不是同一类判据：分别涉及通道工作裕量、发射端反射相关性能和接收机压力条件，后续必须分别追溯标准定义、计算过程和适用接口，不能混为一个通用通过条件。
- IEEE 工作组草案、仪器厂商 MOI 和最终发布标准可能存在差异；后续所有数值判据以正式标准为准，厂商资料只用于补充实际操作方法。

## 资料与来源说明

本专题不绕过付费/会员规范原文；以下均为公开资料，用作二手总结交叉核对，关键数字与判据以正式标准为准：

- IEEE 官方标准目录 802.3ck-2022 条目：https://standards-qa21.ieee.org/ieee/8802-3_2017_Amd_9/10056/
- IETF BibXML：IEEE 802.3CK-2022 记录：https://bib.ietf.org/indexed-sources/relaton-data-ieee/IEEE_802.3CK-2022/
- GlobalSpec：IEEE 802.3CK 页面：https://standards.globalspec.com/std/14579597/802-3ck
- CodingBox 条款地图：https://codingbox.online/docs/optics/reference/standards-map
- AMD DS956 GTM 收发器电气合规表：https://docs.amd.com/r/en-US/ds956-versal-prime/GTM-Transceiver-Electrical-Compliance
- Altera F-Tile 电气合规表：https://docs.altera.com/r/docs/769310/current/agilex-7-fpgas-and-socs-device-data-sheet-m-series/f-tile-electrical-compliance?contentId=kG90Sf5cuT6xF3DaKGKGpw
- 802.3ck-2022 公开解读（kpt-bj.com，二手总结）：https://kpt-bj.com/ieee-std-802-3ck-2022-ieee-standard-for-ethernet-amendment-4-physical-layer-specifications-and-management-parameters-for-100-gb-s-200-gb-s-and-400-gb-s-electrical-interfaces-based-on-100-gb-s-1138193219.html

## 进度

- 2026-12-09 第一轮（例行 3/5）：与 ChatGPT 定目标与路线图，8 步路线图定稿；第 1 步落点（版本基线表、条款地图、400GAUI-4 C2M 与 400GBASE-CR4 两张索引卡）完成初版，关键事实已用 2 个以上公开来源交叉核对，存疑点已标注。
- 2026-12-09 第二轮（例行 4/5）：第 1 步收尾核对完成，核对笔记落仓 docs/step-01-verification.md；正式发布日确认为 2022-12-28（IEEE 802.3 工作组致 ITU-T 公函独立核实），Clause 161 主题、Cor 1/2 影响、COM 3 dB 归属、ERL 各接口参考值、参考通道与夹具、RX 误码/FEC 判据逐项核对并标注剩余存疑；第 1 步关闭。
- 2026-12-11 第三轮（例行）：第 2 步第一项 Host TX EH@TP1a 完成，落仓 docs/step-02-host-tx-eh.md；EH ≥ 10 mV、主路 PRBS13Q、参考接收机均衡后 PAM4 三眼取最小值、10⁻⁵ 眼缘概率与 ±0.05 UI / σr=0.02 UI 高斯加权窗经公开资料交叉确认，DFE 是否参与、条款/表号逐字对应等 9 项待核已列关闭条件。
- 2026-12-12 第四轮（例行）：第 2 步第二项 Host TX VEC@TP1a 完成，落仓 docs/step-02-host-tx-vec.md；VEC ≤ 12 dB 经 Keysight/Tektronix 双厂商公开资料交叉确认并有 IEEE 工作组公开表格佐证，单眼 VEC=20log10(AV/EH)、三眼分别计算取最大值（最差眼）、逐 lane 判定，参考接收机含 CTLE+四抽头 DFE（EH 笔记遗留的 DFE 是否参与就此关闭），联合 EQ 选择为 EH 达标约束下最小化 VEC；出版版公式编号、AV 精确窗口、EQ 参数边界等 10 项待核已列关闭条件。
- 2026-12-13 第五轮（例行）：第 2 步第三项 Host TX Transition Time@TP1a 完成，落仓 docs/step-02-host-tx-transition-time.md；Short mode 最小上升/下降时间均 ≥ 10 ps、Long mode 均 ≥ 15 ps，经 Keysight/Tektronix 双厂商公开资料交叉确认（IEEE 工作组公开表格支持 120G.3.1.4 与 10 ps 行，Long mode 15 ps 出版版逐字对应待核），主路 PRBS13Q、隔离外电平边沿 000333/333000（Gray-coded 符号标签对应 V−1↔V+1，20%–80% 以 full outer-to-outer swing 为基准；初稿误写相邻内眼跳变，验收发回后已修正），不使用 EH/VEC 的 CTLE+DFE 参考接收机统计眼；Bessel-Thomson 精确带宽、串扰 lane 强制配置等 9 项待核已列关闭条件。
- 2026-12-14 第六轮（例行）：第 2 步第四项 Host TX Signaling Rate@TP1a 完成，落仓 docs/step-02-host-tx-signaling-rate.md；判据为每 lane mean signaling rate = 53.125 GBd ± 50 ppm（单边 ±2.65625 MHz，标称 UI 18.823529 ps），经 Keysight/Tektronix 双厂商公开资料交叉确认并有 IEEE 工作组 Table 120G–1 公开记录佐证（早期 ±100 ppm 已改为 ±50 ppm），Keysight 比较 mean 并另报 min/max、主路 PRBS13Q，Module TP4 为 informative 不套用 Host 判据，SSC 适用性无证据不默认套用；正式脚注、统计窗口、测量不确定度等 11 项待核（SR-01–SR-11）已列关闭条件。
- 2026-12-15 第七轮（例行）：第 2 步第五项 Host TX Output Jitter@TP1a 完成，落仓 docs/step-02-host-tx-output-jitter.md（37,848 B，419 行）；结论为公开证据未确认 802.3ck C2M Host TP1a 存在规范性 output-jitter shall/限值，本项冻结为 N/A / scope closure，不虚构 J4u/JRMS/EOJ/TJ/RJ/DJ 判据——Keysight Host TP1a 测试树未列 jitter 子项，Tektronix J3/J4/JRMS 限值表仅列 TP0v/TP2/KR 等邻接口，两厂商方向一致，IEEE 工作组 ballot 响应支持 stressed-input 校准参数不能冒充 Host TX 输出验收；邻接口数值已隔离（C2C JRMS=0.023 UI 双源一致，J4u 0.118/0.128 UI 版本差异存疑，均不套用 Host，UI=18.823529 ps 换算已复核）；出版版 Table 120G–1 逐字核对等 11 项待核（OJ-01–OJ-11）已列关闭条件。附件下载失败后改走聊天分段贴回，字节/行数与 ChatGPT 报告一致。
- 2026-12-16 第八轮（例行）：第 2 步第六项定界完成，Host TX TP1a 剩余测项盘点落仓 docs/step-02-host-tx-remaining-items.md（32,510 B，307 行）；结论为第 2 步尚不能收尾，仍有 10 个规范性参数——差分峰峰值 enabled ≤ 750 mV / disabled ≤ 35 mV、DC 共模 −0.3–2.8 V、单端 −0.4–3.3 V、AC 共模 LF ≤ 32 mV / FB ≤ 80 mV、vf ≤ 375 mV、ERL ≥ 7.3 dB、RLdc 按 Equation (120G–1) 曲线、差分端接失配 ≤ 10%（Keysight/Tektronix/IEEE 公开表交叉，出版版逐字待核）；RLM/eye mask/ESMW/纯 RLdd/RLcc 等未发现独立 Host 判据，邻接口数值隔离；待核 RM-01–RM-12 已列关闭条件。
- 下一步：第 2 步第六项实做——Host TX TP1a enabled differential peak-to-peak ≤ 750 mV，数值与测量口径须双源核对。
