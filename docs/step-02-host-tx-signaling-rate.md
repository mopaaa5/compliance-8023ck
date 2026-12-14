# Step 02-04｜C2M Host TX Signaling Rate at TP1a

> 专题：IEEE 802.3ck 一致性测试  
> 阶段：Step 02 — 400GAUI-4 C2M 发射机  
> 本轮测项：Host TX Signaling Rate  
> 测量参考面：TP1a  
> 标准位置线索：IEEE Std 802.3ck-2022，Annex 120G，120G.3.1，Table 120G–1  
> 证据口径：IEEE 工作组公开材料 + Keysight / Tektronix 公开 MOI 或应用说明  
> 重要说明：未绕过付费/会员标准原文；厂商资料标为“二手总结、非原文”。

## 1. 范围与本轮结论

本笔记只核对 400GAUI-4 C2M Host TX 在 TP1a 的 Signaling Rate。EH、VEC、Transition Time 已在前三篇笔记处理，本轮不重做；也不展开 jitter、ERL、输出幅度等其他 TX 项目。

### 1.1 冻结结论

| 项目 | 本轮结论 | 证据状态 |
|---|---|---|
| 被测对象 | C2M Host TX | 已确认 |
| 测量点 | TP1a，经 HCB 引出 | 已确认 |
| 适用接口 | 400GAUI-4 C2M；Table 120G–1 的 rate 项按 lane 定义 | 已确认 |
| 标称符号率 | 53.125 GBd | 已确认 |
| 频率/符号率范围 | 53.125 GBd ± 50 ppm | Keysight、Tektronix 双厂商确认；IEEE 工作组公开表格佐证 |
| 绝对范围 | 53.12234375 至 53.12765625 GBd | 由 ±50 ppm 算术换算 |
| 测量比较量 | 每 lane 的 mean signaling rate | Keysight MOI 明确；Table 120G–1 标为 each lane (range) |
| min/max 统计 | Keysight 另外测量并报告 min、max；通过比较使用 mean | Keysight MOI 明确 |
| 主路码型 | PRBS13Q | Keysight MOI 明确；Tek 的 rate procedure 未在公开文字中同样明确强制码型 |
| 观察处理 | TP1a 差分波形；Tek 使用第四阶 Bessel-Thomson（BT）滤波后送 PAM4 utility | Tek 明确；Keysight 数据表支持 4BTR 响应 |
| EH/VEC 均衡 | 不使用 CTLE+DFE 眼图参考接收机统计结果作为 rate 判据 | 测量流程支持；rate 由 PAM4 utility 对波形估计 |
| 串扰 lane | 未找到本项要求必须启用特定串扰 lane 的明确证据 | 待核；不得自行规定所有 lane 必须活动 |
| SSC | 没有足够公开证据确认 SSC 在该 Host TX rate 测项中的允许/禁止和测量处理 | 待核 |

**本轮核心通过判据：**

\[
\boxed{53.125\ \mathrm{GBd}\times(1\pm50\times10^{-6})}
\]

Keysight D90103CKC MOI 明确写出：TP1a 的 signaling rate **mean** 应位于 53.125 ± 50 ppm GBd；先测 minimum、maximum、mean，报告 minimum/maximum，再将 mean 与该范围比较。Tektronix 的 TP1a 表格独立列出相同的 53.125 ± 50 ppm GBd。

因此，本轮将 **每条 lane 的 mean signaling rate 落在 ±50 ppm 范围内**作为工作判据。没有证据支持把 lane 间平均值当成通过判据。

### 1.2 证据等级

- **已确认**：两家独立仪器厂商资料一致，且 IEEE 工作组公开表格/评论支持。
- **高可信**：公开方法给出清楚流程，但正式出版文本或具体实现参数未逐字核对。
- **待核**：缺少最终出版文本、完整 MOI 测量细节或独立来源。
- **算术推导**：从已确认的标称值和 ppm 容差直接计算，不是额外标准限值。
- **工程建议**：用于测试计划或不确定度管理，不冒充 IEEE 强制要求。

## 2. 判据意识四问

### 2.1 测谁？

- DUT：提供 400GAUI-4 C2M 接口的 Host。
- 被测方向：Host transmitter output。
- 物理参考面：TP1a。
- 连接路径：Host TX → Host PCB/连接器 → Host Compliance Board（HCB）→ TP1a → 差分测量通道/示波器。
- 判定单位：每 lane 的 signaling rate。400GAUI-4 有四条 Host TX lane，报告应保留 lane 身份和各 lane 结果。

Table 120G–1 的参数名称为 “Signaling rate, each lane (range)”。这意味着 53.125 ± 50 ppm 是逐 lane 速率范围，不是四 lane 的总速率范围，也不是四 lane 平均值的范围。

Keysight MOI 在 TP1a Signaling Rate 算法中分别取得信号数据，测量 minimum、maximum、mean，并将 mean 与规定范围比较。对于多 lane DUT，应逐 lane 执行/报告，不能以 lane 0–3 的平均值掩盖单 lane 偏差。

### 2.2 给什么激励？

**Keysight 的 TP1a rate test 明确要求 PRBS13Q。**

D90103CKC MOI 第 58 页的测试算法写明：
- 检查信号连接；
- 检查数据 pattern 存在；
- PRBS13Q must be used for this test；
- 以 53.125 为配置参考值；
- 测量 minimum、maximum、mean data rate。

Tektronix 的 Signaling rate procedure 写明使用 PAM4 utility，但该小节公开文字没有同样逐字写出 PRBS13Q 是强制码型。因此，本笔记采用以下证据边界：

- 主路 PRBS13Q：Keysight 实现明确要求，适合作为本专题复现实验的工作配置。
- PRBS13Q 是否是正式标准对所有实现的唯一强制 pattern：本轮不凭厂商 MOI 单独升级为出版标准原文结论。
- 串扰 lane：未找到 TP1a Signaling Rate 测试必须启用特定反向/同向串扰 lane 的明确公开要求；不应把 EH/VEC 或其他测项的串扰配置自动移植到 rate test。

### 2.3 在哪观察？

**物理观察点：TP1a。**

- Host 端通过 HCB 将差分信号引出。
- 测量对象是 TP1a 的差分波形。
- Tektronix 的公开步骤明确使用第四阶 Bessel-Thomson（BT）滤波后的差分信号作为 PAM4 utility 输入：

  `Math1 = BT_filter(Data positive − Data negative)`

- Tektronix 随后配置 PAM4 utility，执行单次 sequence 并读取 signaling rate。
- Keysight 使用 Infiniium 示波器和 D90103CKC 应用采集/处理信号，执行 rate 算法。

本项不是 EH/VEC 的参考接收机统计眼图：
- 不用 CTLE + 四抽头 DFE 搜索结果计算 signaling rate；
- 不使用 EH 的 10⁻⁵ 眼缘概率；
- 不使用 VEC 的三眼最大闭合度；
- 不使用 Transition Time 的指定边沿 20%–80% 交越时间作为 rate 结果。

夹具/去嵌入：
- HCB 用于将 Host TX 接入 TP1a 测量参考面。
- 应记录 HCB、连接器、线缆、示波器输入和校准信息。
- 不应未经说明把参考面去嵌入到 Host 封装或芯片输出端。
- Tek 的公开 rate 测量步骤明确 BT-filtered differential signal；其公开文本未在该段详述是否对 HCB 做完整去嵌入，故不把某个特定去嵌入网络写成强制步骤。

### 2.4 哪条判据定通过？

**标称值：53.125 GBd。**

**允许范围：±50 ppm。**

**比较方式：每 lane mean signaling rate 与该范围比较。**

Keysight MOI 第 58 页明确说明：
1. 测量 minimum、maximum 和 mean data rate；
2. 报告 minimum 和 maximum；
3. 比较 mean data rate 与 53.125 ± 50 ppm GBd。

Tektronix 表格对 AUI-C2M Host、TP1a 列出 53.125 ± 50 ppm GBd。IEEE 工作组公开 Table 120G–1 记录也列出 “Signaling rate, each lane (range) = 53.125 ± 50 ppm”。

通过判断：

\[
53.125(1-50\times10^{-6})
\le \overline{R}_{lane}
\le
53.125(1+50\times10^{-6})
\]

其中 \(\overline{R}_{lane}\) 是该 lane 的测量平均 signaling rate。

**不要误读：**
- 不是 min 和 max 两个极值都必须分别落在 ±50 ppm 内；Keysight 算法明确报告 min/max，但比较 mean。
- 不是把四条 lane 的平均 rate 与 ±50 ppm 比较。
- 不是将 53.125 GBd 当作 53.125 Gb/s 的净数据吞吐率。
- 不是用 100 Gb/s 的名义 MAC/client 速率直接与示波器符号率读数比较。

## 3. 标称符号率、线速率与 UI 算术

### 3.1 53.125 GBd 的来源

400GAUI-4 C2M 每条电 lane 使用 PAM4。

PAM4 每个符号有四种可能电平，理论上承载：

\[
\log_2(4)=2\ \mathrm{bits/symbol}
\]

因此每 lane 的未计编码/协议开销的串行比特速率为：

\[
R_{bit}=R_s\times2
\]

代入：

\[
53.125\ \mathrm{GBd}\times2
=106.25\ \mathrm{Gb/s}
\]

所以应区分：

| 名称 | 数值 | 含义 |
|---|---:|---|
| 标称 signaling rate / symbol rate | 53.125 GBd | 每秒 53.125×10⁹ 个 PAM4 符号 |
| PAM4 每符号比特数 | 2 bit/symbol | 四电平映射的理论比特承载数 |
| 每 lane 串行比特率 | 106.25 Gb/s | 53.125 GBd × 2 |
| 以太网名义 lane/端口速率 | 100 Gb/s 级 | 业界接口/数据速率命名；不等于 PAM4 符号率 |
| 400GAUI-4 四 lane 聚合串行比特率 | 425 Gb/s | 4 × 106.25 Gb/s |

“100 Gb/s per lane”是接口/业务代际的命名和有效数据速率口径，不应拿来替代物理 PAM4 符号率。PCS/FEC 等编码和开销使物理串行比特率高于名义 100 Gb/s lane 数据速率。

公开交叉资料：
- HPE Juniper 的 400G transceiver 技术说明指出 400G 四 lane 场景每 lane 为 106.25 Gb/s，PAM4 每符号 2 bit，对应 53.125 Gbaud；并说明 400G 端口考虑 overhead 后约 425 Gb/s。
- AMD Versal GTM electrical compliance 表将 400GAUI-4、200GAUI-2、100GAUI-1 和 400GBASE-CR4/KR4 的 serial rate 列为 106.25 Gb/s。
- IEEE 工作组公开的 Table 120G–1 则直接给出 Host TP1a 的符号率 53.125 GBd ± 50 ppm。

这里的 106.25 Gb/s 是 PAM4 符号到二进制比特的物理串行映射速率，不代表每 lane 向 MAC 提供 106.25 Gb/s 的净吞吐量。

### 3.2 UI 时长

UI（Unit Interval）在本项按一个 PAM4 符号周期定义：

\[
UI=\frac{1}{R_s}
\]

标称符号率：

\[
R_s=53.125\times10^9\ \mathrm{symbols/s}
\]

因此：

\[
UI_{nom}=
\frac{1}{53.125\times10^9}
=18.8235294118\ \mathrm{ps}
\]

即：

**1 UI ≈ 18.82353 ps。**

注意 PAM4 一个 UI 是一个符号周期，不是一个 bit 时间。因为每个符号承载 2 bit，所以 bit interval 是 UI/2，约 9.41176 ps；本项 rate 判据以 GBd（symbols/s）为单位。

## 4. ±50 ppm 的绝对范围与 UI 范围

### 4.1 频率/符号率偏差换算

50 ppm 的相对比例：

\[
50\ \mathrm{ppm}=50\times10^{-6}=0.00005
\]

标称符号率：

\[
R_0=53.125\ \mathrm{GBd}
\]

绝对偏差：

\[
\Delta R=R_0\times50\times10^{-6}
\]

\[
\Delta R=0.00265625\ \mathrm{GBd}
\]

由于 1 GBd = 1000 MBd，等价于：

\[
\Delta R=2.65625\ \mathrm{MBd}
\]

也可写作每秒符号数的 ±2.65625 MHz。

### 4.2 允许范围

\[
R_{min}=53.125-0.00265625
=53.12234375\ \mathrm{GBd}
\]

\[
R_{max}=53.125+0.00265625
=53.12765625\ \mathrm{GBd}
\]

换成 MHz（符号频率等效表示）：

| 项目 | 符号率 |
|---|---:|
| 下限 | 53,122.34375 MHz |
| 标称 | 53,125.00000 MHz |
| 上限 | 53,127.65625 MHz |
| 单边偏差 | 2.65625 MHz |

注意这里的 MHz 是符号率（baud）的频率单位换算，不是把 PAM4 的符号率误称为模拟载波频率。

### 4.3 UI 范围

UI 与符号率成反比：

\[
UI=\frac{1}{R_s}
\]

因此：
- 符号率上限对应 UI 下限；
- 符号率下限对应 UI 上限。

\[
UI_{min}=
\frac{1}{53.12765625\times10^9}
\approx18.8225882824\ \mathrm{ps}
\]

\[
UI_{max}=
\frac{1}{53.12234375\times10^9}
\approx18.8244706353\ \mathrm{ps}
\]

| 项目 | UI |
|---|---:|
| 最小 UI | 18.82258828 ps |
| 标称 UI | 18.82352941 ps |
| 最大 UI | 18.82447064 ps |

相对标称 UI 的变化约为 ±0.000941 ps，即约 ±0.941 fs。由于取倒数，精确上下偏差并非完全对称。

以上绝对频率和 UI 范围均为对 ±50 ppm 的算术换算，不是标准另行规定的独立限值。

## 5. ±50 ppm 是什么性质的容差？

### 5.1 不是 lane 间容差

Table 120G–1 的名称是 “Signaling rate, each lane (range)”。因此 50 ppm 是每条 lane 自身的速率范围，而不是：
- 四条 lane 之间允许的最大差值；
- TX 与 RX 两个端点的相对差值；
- 四条 lane 速率的平均差值。

每条 lane 都应按其自己的测量 mean 与标称 53.125 GBd 比较。

### 5.2 标称值容差与封装/PCS 关系

IEEE 工作组公开材料对 Table 120G–1 的脚注给出以下关系：

- 对于与 PCS sublayer 位于同一封装内的 PMA，适用表中给出的 signaling-rate 范围；
- 在其他情况下，PMA signaling rate 由相邻 PMA 或 PMD/FEC sublayer 呈现到其输入 lanes 的 signaling rate 派生。

这一脚注很重要：它不是简单地要求所有架构中的每个本地时钟都独立自由运行在某个 ±50 ppm 窗口；其适用方式与 PMA/PCS 封装集成关系有关。

本轮可确认的公开资料支持将 ±50 ppm 理解为相对于标称 53.125 GBd 的速率范围，并且脚注规定某些 PMA 的速率从相邻子层输入速率派生。不能把它改写成“与对端的差值必须小于 50 ppm”。

### 5.3 SSC（Spread Spectrum Clocking）

本轮查到的 Table 120G–1 脚注和 Keysight/Tektronix TP1a rate procedure 没有给出 SSC 是否允许、是否禁止、是否应关闭、是否在 rate 统计中跟踪扩频调制的完整说明。

因此：
- 不宣称 SSC 一定允许；
- 不宣称 SSC 一定禁止；
- 不把 50 ppm 直接解释为 SSC 的峰值调制幅度限制；
- 若 DUT 使用 SSC，应在测试记录中明确其状态，并将 SSC 与本项 mean rate 测量的关系列为待核。

## 6. 测量方法与仪器处理

### 6.1 Keysight D90103CKC MOI

Keysight 第 58 页的 TP1a Signaling Rate procedure：

1. 获取 sample 或 acquire signal data。
2. 检查信号连接、bit-rate 配置和数据 pattern；明确要求 PRBS13Q。
3. Configure 中将 Signaling Rate 设为 53.125。
4. 测量 minimum、maximum 和 mean data rate。
5. 报告 minimum 和 maximum。
6. 将 mean data rate 与 53.125 ± 50 ppm GBd 比较。
7. 报告结果。

这说明仪器并非只读一个瞬时周期，也不是用 EH/VEC 的统计眼图输出作为速率。它从采集数据估计符号率，并输出 min/max/mean 统计量。

MOI 第 58 页在 Configure 设置中有 “53.125 Gb/s” 的界面单位写法，而判据文字和表格使用 GBd。此处应以 signaling rate 的物理定义及 GBd 判据为准；“Gb/s”属于软件配置界面显示/术语，不能因此把符号率和 PAM4 二进制比特率混为一谈。

### 6.2 Tektronix TekExpress 400G-TXE

Tektronix 的 TP1a Signaling Rate procedure：

1. 配置示波器。
2. 采集 BT-filtered differential signal：
   `Math1 = BT_filter(Data positive − Data negative)`。
3. 在 PAM4 utility 中配置信号源并执行 single sequence。
4. 读取 PAM4 utility 测得的 signaling rate。

Tektronix 的表格将 AUI-C2M Host、TP1a 的范围列为 53.125 ± 50 ppm GBd。

Tek 页面没有在该小节完整说明内部符号边界检测、估计窗口、采集时间和 mean 计算细节；不能据此虚构具体算法。

### 6.3 是否需要时钟恢复或 CTLE/DFE？

公开的 TP1a Signaling Rate procedure 没有要求使用 EH/VEC 的 CTLE+DFE 最优参考接收机设置。
Keysight 明确将 rate test 放在 “Signaling Rate and Eye Mask Measurements TP1a” 中独立算法说明；rate 先测 min/max/mean，再与 nominal range 比较。

Tek 的 rate 处理使用 BT-filtered differential waveform 和 PAM4 utility。它没有要求将信号经过 CTLE+DFE 后再估计 signaling rate。

因此本项不应照搬：
- EH 的 10⁻⁵ eye-edge probability；
- VEC 的三眼最大闭合度；
- EH/VEC 的 CTLE/DFE 搜索与联合优化；
- Transition Time 的 `000333` / `333000` 边沿时间测量。

### 6.4 测量时长、平均方式与码型边沿密度

Keysight MOI 明确输出 minimum、maximum、mean，但本轮公开文本没有明确给出：
- 每 lane 的采集总时长；
- 采集样本数或 PRBS13Q pattern 重复次数；
- mean 的精确估计窗口；
- min/max 是按每个 capture、多个 capture 还是整个 test run 聚合；
- PAM4 symbol transition density 的最低要求。

Tektronix 只描述 single sequence，未在公开 procedure 中给出采集时长、统计窗口或多次平均次数。

因此不能编造“必须采集 N 个 pattern”或“必须平均 M 秒”。实施时应保存软件版本、采集长度、sequence 次数、rate mean/min/max 原始输出，并把这些字段作为报告可复核性要求。

### 6.5 测量不确定度与时基精度

本项允许偏差为 ±50 ppm。若仪器时基误差与 50 ppm 同量级，就会显著影响边界判读；因此工程上应确认示波器时基/参考时钟校准状态和频率测量不确定度明显小于被测容差。

但本轮没有找到 Keysight 或 Tektronix 针对该项规定“仪器时基必须优于 X ppm”或“总测量不确定度不得超过 Y ppm”的明确公开条款。因此：
- 不把某个示波器时基精度数字写成 802.3ck 强制要求；
- 不用未经来源支持的仪器规格替代测量不确定度预算；
- 将仪器时基准确度、校准日期、参考时钟锁定状态和测量不确定度纳入报告记录；
- 对靠近 ±50 ppm 边界的结果，需依据仪器校准和不确定度说明是否能作确定性 pass/fail。

## 7. 条款与表格定位

| 位置 | 内容 | 本轮核对 |
|---|---|---|
| Annex 120G | AUI C2M | 已确认 |
| 120G.3.1 | Host output characteristics | Keysight / Tektronix 引用 |
| Table 120G–1 | Host output characteristics at TP1a | IEEE 工作组公开表格与两家厂商一致 |
| Signaling rate, each lane (range) | 53.125 ± 50 ppm GBd | 已确认 |
| 120G.3.1.1 | Host output signaling rate 子条款编号 | 公开草案早期曾出现此引用，后续公开表格将该引用留空；本轮不将 120G.3.1.1 写成已确认的最终条款号 |
| Footnote a | PMA 与 PCS 同封装时的适用条件；其他情形从相邻 PMA/PMD/FEC 输入派生 | IEEE 工作组公开材料有明确脚注文本；出版版逐字核对待办 |

特别说明：
- IEEE 2020 年公开的 “Signaling rate range” 文件明确提出将 120G–1 从 ±100 ppm 改为 ±50 ppm，并给出脚注 a。
- IEEE 2021 年 D1.4 工作组公开表格已列 53.125 ± 50 ppm。
- Keysight MOI 第 58 页明确以 53.125 ± 50 ppm GBd 作为 TP1a mean rate 判据。
- Tektronix 表格明确列出 120G.3.1、Table 120G–1、TP1a、53.125 ± 50 ppm GBd。

正式出版版 Table 120G–1 的具体版式、脚注标号及是否存在独立 120G.3.1.1 最终子条款引用，仍应在合法取得出版版后逐字关闭。

## 8. 与 Module TX、C2C、KR、CR 同名参数的关系

不能因为同属 100G/lane PAM4 就默认所有接口具有完全相同的测试性质。公开资料目前支持如下区分：

| 接口/测试点 | 公开资料中的 signaling rate | 性质/备注 |
|---|---|---|
| C2M Host TP1a | 53.125 ± 50 ppm GBd | Host output characteristics；本轮对象 |
| C2M Module TP4 | 53.125 GBd | Tektronix 标注为 Informative Test；不能直接把 Host TP1a 的 ±50 ppm 判据套过去 |
| C2C TP0v | 53.125 ± 50 ppm GBd | Tektronix、Keysight 公共 MOI 均列出 |
| CR TP2 | 53.125 ± 50 ppm GBd | Tektronix、Keysight 公共 MOI 均列出 |
| KR TP0v | 53.125 ± 50 ppm GBd | Keysight KR transmitter characteristics 表列出 |

C2M Module TP4 的 53.125 GBd 在 Tektronix 表中标为 “Informative Test”，不是与 Host TP1a 相同性质的正式强制范围判据。不得自行补成 ±50 ppm。

对 C2C、CR、KR，公开厂商资料显示同样的 ±50 ppm 数值，但其条款、测试点和表格分别不同：
- C2C：Annex 120F，Table 120F–1，TP0v。
- CR：Clause 162.9.2，Table 162–11，TP2。
- KR：Clause 163.9.2，Table 163–5，TP0v。

这些同值结论仅限公开资料列出的发射端 signaling rate 项；不代表接收端 rate tolerance、模块输入速率、SSC 处理或测量方法也完全相同。

## 9. 常见误读

1. **把 53.125 GBd 当作 53.125 Gb/s。**  
   错。GBd 是符号率；PAM4 每符号承载 2 bit，物理串行比特映射速率为 106.25 Gb/s。

2. **把 100 Gb/s 每 lane 的接口命名当作示波器应测得的 100 Gb/s 符号率。**  
   错。100G 是接口/数据速率命名；本项测的是 53.125 GBd PAM4 符号率。

3. **将 ±50 ppm 解释成四 lane 之间的最大偏差。**  
   错。Table 120G–1 写明 each lane (range)，逐 lane 判定。

4. **把 min/max 都必须满足 ±50 ppm 当作 Keysight MOI 的比较规则。**  
   不准确。Keysight 算法报告 min/max，但明确将 mean 与 ±50 ppm 比较。出版版逐字判定措辞仍待核。

5. **将 ±50 ppm 解释成 TX 与 RX 对端的相对频差。**  
   错。公开表格是相对于标称 53.125 GBd 的范围；脚注另规定 PMA/PCS 封装关系下的速率派生方式。

6. **将 C2M Host TP1a 的 ±50 ppm 自动套给 C2M Module TP4。**  
   错。Tektronix 将 TP4 标成 53.125 GBd Informative Test。

7. **将 EH/VEC 的 CTLE+DFE 参考接收机作为 signaling-rate 测量链。**  
   错。rate test 使用差分波形/PAM4 utility；EH/VEC 是统计眼图测项。

8. **声称 PRBS13Q 是所有厂商和正式标准唯一允许的码型。**  
   证据不足。Keysight MOI 明确要求 PRBS13Q；Tek 的 rate 小节没有同样明确写出该强制要求。

9. **认为 ±50 ppm 自动意味着 SSC 一定允许或禁止。**  
   错。当前公开资料不足以得出 SSC 结论。

10. **将 50 ppm 换算成固定 UI 偏差后作为独立标准限值。**  
    不准确。UI 范围是频率范围的倒数换算结果，不是标准另外规定的 UI 判据。

## 10. 测试报告判读清单

### 10.1 DUT 与测量边界

- [ ] DUT 明确为 400GAUI-4 C2M Host TX。
- [ ] 测量参考面为 TP1a。
- [ ] 记录 HCB 型号、连接器、线缆和校准参考面。
- [ ] 没有将 TP4、TP0v 或 TP2 的结果混入。
- [ ] 400GAUI-4 四条 lane 有独立标识和测量记录。

### 10.2 激励与配置

- [ ] 记录主路码型；Keysight 实现采用 PRBS13Q。
- [ ] 记录 PAM4 模式和标称 53.125 GBd。
- [ ] 记录是否启用 SSC；若启用，明确列为待核配置而非默认合规。
- [ ] 记录其他 lane 的活动状态和串扰设置；不得假定本项必须启用全部串扰源。
- [ ] 记录示波器、PAM4 utility、软件版本和配置单位。

### 10.3 波形处理与测量

- [ ] 保存 TP1a 差分原始波形。
- [ ] 若采用 Tek 方法，保存 BT-filtered differential signal 的设置。
- [ ] 记录 BT 滤波器阶数、带宽和响应设置。
- [ ] 不误用 EH/VEC 的 CTLE+DFE 眼图优化结果作为 rate。
- [ ] 记录采集长度、sequence 数、有效数据长度和软件测量窗口。
- [ ] 保存每 lane 的 rate min、max、mean。
- [ ] 记录时基校准状态、参考时钟来源和测量不确定度说明。

### 10.4 判定

- [ ] 每 lane 标称值为 53.125 GBd。
- [ ] 每 lane mean rate 在 53.12234375 至 53.12765625 GBd 之间。
- [ ] 没有用四 lane 平均值替代逐 lane 判定。
- [ ] min/max 与 mean 的报告字段没有混淆。
- [ ] 临界结果考虑测量不确定度，未仅凭显示舍入判 PASS。
- [ ] 报告明确区分符号率 GBd 和二进制串行比特率 Gb/s。

## 11. 待核清单与关闭条件

| 编号 | 待核问题 | 缺少的证据 | 关闭条件 |
|---|---|---|---|
| SR-01 | Table 120G–1 出版版最终脚注 a 的逐字文本及适用边界 | IEEE 工作组公开文件有脚注文本，未逐字核对出版版 | 合法取得 IEEE 802.3ck-2022，核对 Table 120G–1 脚注 a |
| SR-02 | 120G.3.1 是否存在最终独立子条款 120G.3.1.1 | 早期草案有该引用，后续公开表格将 reference 留空 | 核对出版版 Annex 120G 目录及 120G.3.1 正文 |
| SR-03 | 50 ppm 是对 PMA 时钟的精度要求还是特定层级派生范围的完整解释 | 工作组脚注说明同封装/相邻子层派生，但完整架构适用解释不足 | 取得正式版脚注和相关 PMA/PCS/FEC/PMD 速率关系图，按架构逐项确认 |
| SR-04 | SSC 是否允许、禁止或如何计入 signaling-rate mean | MOI 和工作组公开表格未给出该项完整处理 | 找到 Annex 120G 对 SSC 的明确条文，或 IEEE 公开解释/厂商合规测试说明 |
| SR-05 | PRBS13Q 是否为出版标准唯一强制码型 | Keysight MOI 明确要求；Tek rate procedure 未同样写明 | 核对正式版 rate 测量条款是否指定 pattern；并核对两家 MOI 对应版本 |
| SR-06 | 测量时长、样本数、mean/min/max 的聚合窗口 | Keysight 只说明统计字段，Tek 只说明 single sequence | 取得厂商完整算法说明或可审计测试记录，明确采集时长、序列数和统计聚合 |
| SR-07 | BT 滤波器在 TP1a rate 测量中的精确响应/带宽 | Tek 只说明 BT-filtered differential signal；Keysight datasheet 描述总体 4BTR 40 GHz/跟踪响应 | 核对适用于 signaling rate 的正式滤波响应和两家仪器的具体设置 |
| SR-08 | 仪器时基精度与测量不确定度要求 | 未找到本项的强制仪器 ppm 精度或不确定度限值 | 取得仪器 timebase 校准规格、校准证书和测量不确定度预算，证明足以判定 ±50 ppm |
| SR-09 | C2M Host rate 测量是否有强制串扰 lane 状态 | 没有明确逐项的公开配置要求 | 核对 120G.3.1 rate 测量条件/脚注及正式 MOI，确认活动 lane、串扰方向和码型 |
| SR-10 | C2M Module TP4 的 53.125 GBd informative test 的确切判定目的 | Tek 标为 Informative Test，缺少正式版对应解释 | 核对 Table 120G–3 脚注及 120G.3.2 的正式定义 |
| SR-11 | 其他接口同名 rate 项的正式适用范围 | 厂商表格支持 C2C/CR/KR 的 ±50 ppm，但尚未逐项核出版版 | 分别核对 Table 120F–1、162–11、163–5 和对应子条款，不由 C2M 结果推断 |

## 12. 来源清单

### 12.1 IEEE 工作组公开资料（一手工作组记录；非出版标准原文）

**[P1] IEEE P802.3ck Task Force，“Signaling rate range”，2020-10，第 6 页**  
链接：https://www.ieee802.org/3/ck/public/20_10/healey_3ck_03_1020.pdf#page=6  
支撑：
- Table 120G–1：Host output characteristics at TP1a；
- Signaling rate per lane (range)：53.125 ± 50 ppm GBd；
- 脚注 a：PMA 与 PCS 同封装时的适用条件；其他情况下由相邻 PMA/PMD sublayer 输入 lane signaling rate 派生；
- 说明从早期 ±100 ppm 修改为 ±50 ppm 的工作组变更依据。

**[P2] IEEE P802.3ck Task Force，“Values in Draft 1.4”，Matt Brown，2021-01-20，第 1–2 页**  
链接：https://www.ieee802.org/3/ck/public/adhoc/jan20_21/brown_3ck_adhoc_01_012021.pdf#page=6  
支撑：D1.4 对 Annex 120G EH/VEC 的公开讨论；其中第 2 页确认 TP1a 对应 120G.3.1、Table 120G–1。此资料用于定位，不单独作为最终 rate 限值证据。

**[P3] IEEE P802.3ck Task Force，D2.1 Final Closed Comments，Comment #28**  
链接：https://www.ieee802.org/3/ck/comments/draft2p1/8023ck_D2p1_final_closedcomments_sortedByNumber.pdf#page=7  
支撑：评论指出 signaling rate 应标为 range，解释 Table 120G–1、120F–1 等表格中 each lane (range) 的含义及表格标签一致性。用于支持逐 lane range 的理解，不替代出版标准逐字审计。

**[P4] IEEE P802.3ck Task Force，“Potential changes for D3.3”，2022-05，第 3 页**  
链接：https://www.ieee802.org/3/ck/public/adhoc/may04_22/ran_3ck_adhoc_01_050422.pdf#page=3  
支撑：D3.3 阶段公开 Table 120G–1 中 signaling rate 53.125 ± 50 ppm 的表格记录。

### 12.2 仪器厂商公开资料（二手总结、非原文）

**[S1] Keysight，D90103CKC IEEE 802.3ck Conformance Application MOI，Revision 1.21.3.0，2025-09，第 58 页**  
链接：https://www.keysight.com/us/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf#page=58  
支撑：
- TP1a Signaling Rate and Eye Mask Measurements，pattern PRBS13Q；
- signaling rate mean 应处于 53.125 ± 50 ppm GBd；
- 要求 PRBS13Q；
- 测量 minimum、maximum、mean；
- 报告 min/max；
- 将 mean 与 53.125 ± 50 ppm GBd 比较。
说明：MOI 的 Configure UI 写 “53.125 Gb/s”，而判据单位是 GBd；应以 signaling rate 的物理定义和 GBd 判据为准。

**[S2] Tektronix，TekExpress 400G-TXE Electrical Compliance Solution Application Help，Signaling rate 小节**  
链接：https://www.tek.com/en/sitewide-content/manuals/t/e/k/tekexpress-400g-txe-electrical-compliance-solution-for-real-time-oscilloscope-application-help  
支撑：
- AUI-C2M Host，120G.3.1、Table 120G–1、TP1a：53.125 ± 50 ppm GBd；
- AUI-C2C，120F.3.1、Table 120F–1、TP0v：53.125 ± 50 ppm GBd；
- AUI-C2M Module，120G.3.2、Table 120G–3、TP4：53.125 GBd，标注 Informative Test；
- CR，162.9.2、Table 162–11、TP2：53.125 ± 50 ppm GBd；
- 方法：采集 BT-filtered differential signal，使用 PAM4 utility 执行 single sequence 并读取 rate。

**[S3] Keysight，D90103CKC IEEE 802.3ck Measurement and Conformance Application Software Datasheet，第 6 页**  
链接：https://www.keysight.com/us/en/assets/3120-1539/data-sheets/D90103CKC-IEEE-802-3ck-Measurement-and-Conformance-Application-Software.pdf#page=6  
支撑：
- 802.3ck 100G/lane 电接口的 53.125 GBd PAM4；
- 推荐示波器采集响应；
- 第四阶 Bessel-Thomson channel response，40 GHz −3 dB，跟踪至 59 GHz −9 dB；
- 用于说明测量链带宽要求背景，不作为 120G.3.1 的 rate 限值来源。

**[S4] Keysight，D90103CKC MOI，KR transmitter characteristics，第 98–99 页**  
链接：https://www.keysight.com/pr/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf#page=98  
支撑：KR transmitter characteristics at TP0v 列出 53.125 ± 50 ppm GBd；用于比较 KR 同名 TX rate 参数，不能据此推导 C2M 的其他测项。

**[S5] Keysight，D90103CKC MOI，C2C transmitter characteristics，第 35–36 页**  
链接：https://www.keysight.com/pr/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf#page=35  
支撑：C2C TP0v signaling rate 表格列出 53.125 ± 50 ppm；用于 C2C 同名 TX rate 的交叉参考。

**[S6] Tektronix，TekExpress 400G-TXE Datasheet**  
链接：https://www.tek.com/tw/datasheet/tekexpress-400g-txe  
支撑：产品资料列出 C2C TP0v、C2M Host TP1a 的 53.125 ± 50 ppm，以及 C2M Module TP4 的 53.125 GBd；作为独立于在线帮助正文的厂商资料补充，但同属 Tektronix，不算独立厂商来源。

### 12.3 速率与编码背景（二手技术说明/厂商资料）

**[B1] HPE Juniper Networking，Know Your 400G Transceiver — Bit Rate and Symbol Rate**  
链接：https://networkingdocs.hpe.com/documentation/us/en/hardware/400g-optics-cables-guide/optics/topics/concept/400g-know-your-400gtransceiver.html  
支撑：PAM4 每符号 2 bit；400G 四 lane 每 lane 53.125 Gbaud 对应 106.25 Gb/s；400G 物理总线速率约 425 Gb/s，考虑标准开销。用于解释 GBd、Gb/s 与名义 400G 的区别。

**[B2] AMD，Versal HBM Series Data Sheet — GTM Transceiver Electrical Compliance**  
链接：https://docs.amd.com/r/en-US/ds960-versal-hbm/GTM-Transceiver-Electrical-Compliance  
支撑：400GAUI-4、200GAUI-2、100GAUI-1 和 400GBASE-CR4/KR4 均列 PAM4、106.25 Gb/s serial rate；独立厂商佐证每 lane 物理串行比特率与 53.125 GBd PAM4 的关系。

**[B3] IEEE P802.3ck Task Force，“Completing C2M Baseline Proposal TBDs”，2019-11，第 3、5 页**  
链接：https://grouper.ieee.org/groups/802/3/ck/public/19_11/ghiasi_3ck_01a_1119.pdf#page=3  
支撑：C2M Host output 的 TP1a 测量边界和 Host/Module 方向；用于理解 TP1a/HCB 的物理测试点背景，不作为本项 ±50 ppm 数值的独立依据。

## 13. 本轮冻结结论

1. 400GAUI-4 C2M Host TX 在 TP1a 的标称 signaling rate 为 **53.125 GBd**。
2. 允许范围为 **53.125 GBd ± 50 ppm**，即 **53.12234375–53.12765625 GBd**（单边 ±2.65625 MHz）。
3. 标称 UI 为 **18.82352941 ps**；按 ±50 ppm 换算的 UI 范围约 **18.82258828–18.82447064 ps**。
4. Table 120G–1 标为 each lane (range)；Keysight MOI 比较每 lane 的 mean rate，另报告 min/max。不得使用四 lane 平均值掩盖单 lane 偏差。
5. Keysight TP1a MOI 明确要求 PRBS13Q；Tektronix 的 rate procedure 使用 BT-filtered differential waveform 和 PAM4 utility，但其公开文字未同样明确强制码型。串扰 lane 的强制状态尚无充分证据。
6. 53.125 GBd × 2 bit/symbol = 106.25 Gb/s 每 lane 物理串行比特映射速率；它不是 100 Gb/s 名义接口数据率的同义词。
7. C2C、CR、KR 的公开 TX rate 表也列 ±50 ppm；C2M Module TP4 则被 Tektronix 标注为 53.125 GBd Informative Test，不能直接套用 Host 的正式范围判据。
8. 待核项共 **11 项**（SR-01 至 SR-11），重点是正式脚注、SSC、采集统计窗口、测量不确定度和串扰配置。
9. 本轮仅冻结 Host TX Signaling Rate，不涉及 jitter、ERL、输出幅度等其他 TX 测项。
