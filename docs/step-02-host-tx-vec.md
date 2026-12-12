# Step 02-02｜C2M Host TX Vertical Eye Closure（VEC）at TP1a

> 专题：IEEE 802.3ck 一致性测试  
> 阶段：Step 02 — C2M TX  
> 本轮测项：Host TX Vertical Eye Closure（VEC）  
> 代表接口：400GAUI-4 C2M（方法适用于 Annex 120G 所覆盖的 C2M lane-rate 接口，具体适用范围仍以正式标准为准）  
> 测量点：TP1a  
> 规范基线：IEEE Std 802.3ck-2022，Annex 120G  
> 文档性质：公开资料核对笔记；不替代标准原文或正式一致性测试程序

## 1. 范围、结论和证据规则

本笔记只讨论 Annex 120G C2M **Host TX 在 TP1a 的 VEC**。不重做 EH 教程，也不展开 TX jitter、ERL、输出电压等其他测项。

IEEE 802.3ck 正式标准全文属于付费/授权资料。本笔记不尝试绕过访问限制。标准要求的归纳依据 IEEE 工作组公开贡献、评论处理记录，以及仪器厂商公开的 MOI / 应用手册；厂商资料均标为“二手总结、非原文”。

### 1.1 本轮结论

| 问题 | 本轮结论 | 证据等级 |
|---|---|---|
| 被测对象和测量点 | C2M Host TX，TP1a | 已确认 |
| 主路码型 | PRBS13Q | 已确认；与上一项 EH 的主路码型一致 |
| 参考接收机 | 接收机噪声滤波器、CTLE、四抽头 DFE，并包含输入折算噪声 | 高可信；有厂商手册和公开工作组测量方法支持 |
| VEC 定义 | 以每只眼的理想眼开口与统计眼高之比计算 dB 闭合度 | 已确认其定义类别；C2M 公式的最终逐字版本待核 |
| PAM4 三眼 | 分别计算；取三眼最大 VEC，即最差眼 | 已确认 |
| Host TP1a 限值 | VEC ≤ 12 dB | 双厂商独立交叉确认，另有 IEEE 工作组公开表格佐证 |
| lane 判定 | 逐 lane 检查，不以 lane 间平均抵消失败 | 测试判读原则；最终条文逐字表述待核 |
| EQ 选择 | 在 EH 满足其规范下限的候选设置中，选择 VEC 最小的参考接收机设置 | IEEE 公开评论处理记录支持 |
| DFE 是否参与 | 参与；公开资料明确为四抽头 DFE | 高可信 |

**本轮不把早期草案、其他接口的参数或厂商的通用 VEC 定义直接冒充 802.3ck-2022 正式条文。** 对 C2M 的公式细节、表号及 EQ 参数边界，分别标注证据强弱和关闭条件。

## 2. 判据意识四问

### 2.1 测谁？

- DUT：提供 400GAUI-4 C2M 接口的 Host。
- 被测方向：Host transmitter output。
- 测量参考面：TP1a。
- 连接方式：Host 通过 Host Compliance Board（HCB）引出 TP1a；示波器在校准后的测量链路上采集差分信号。
- 评价对象：Host TX 输出信号经规定参考接收机处理后的三只 PAM4 眼。

不要把本项与 Module TX 的 TP4 混淆。TP4 是模块发射端的测试点，具有自己的近端/远端眼图定义和对应要求。

### 2.2 给什么激励？

主路采用 PAM4 PRBS13Q，标称符号率为 53.125 GBd（400GAUI-4 每 lane）。

公开资料支持：
- Keysight D90103CKC 将 TP1a 的 Host output 测试与 PRBS13Q 码型关联。
- Tektronix 802.3ck 眼图测量说明建议 PRBS13Q。
- IEEE 工作组公开的 Annex 120G 测量讨论也使用 PRBS13Q。

其他 lane 的同向串扰（co-propagating crosstalk）应按相应测试配置校准。若启用串扰源，报告应记录 lane 激活情况、串扰源码型、幅度和校准结果。不能把“仪器界面勾选了 crosstalk”当作串扰校准证据。

**与上一项 EH 的关系：** VEC 与 EH 使用同一类 TP1a 参考接收机眼图测量基础，主路码型均为 PRBS13Q；应沿用相同的 DUT、TP1a 参考面和适用串扰配置。若测试程序在 EH 与 VEC 两次采集中改变了其他 lane 的活动状态或串扰校准，应在报告中披露，不能默认两组数据可直接比较。

PRBS31Q 可在其他测试/串扰场景中出现，但本项主路不应未经依据将 PRBS13Q 替换为 PRBS31Q。

### 2.3 在哪观察？

- 物理采集点：TP1a。
- 计算对象：经参考接收机处理的差分 PAM4 信号。
- 参考接收机：接收机噪声滤波响应、CTLE、DFE，并计入规定的 receiver input-referred noise。
- PAM4 三只眼分别计算 VEC。
- 每个 VEC 使用相应眼的统计眼高；公开仪器实现的 IEEE 802.3ck 设置采用 10⁻⁵ probability。
- 眼图统计时间加权沿用上一项 EH 的 C2M 方法：±0.05 UI 窗口、σr = 0.02 UI 高斯加权。

这里的“参考接收机之后”是关键。直接对未均衡原始示波器眼图读一个垂直开口，不能直接当作规范 VEC。

### 2.4 哪条判据定通过？

Host TX TP1a 的公开判据线索为：

    VEC(max) ≤ 12 dB

即 PAM4 三只眼中最差眼的 VEC 不得超过 12 dB。越小越好；大于 12 dB 不通过。

交叉证据：
1. Keysight D90103CKC MOI 的 TP1a Host output characteristics 表，列出 VEC（max）= 12 dB，引用 120G.3.1.5。
2. Tektronix TekExpress 400G-TXE 手册将 802.3ck AUI-C2M Host TP1a 的 VEC 最大值列为 12 dB。
3. IEEE P802.3ck 工作组公开资料中的 Host output characteristics 表也列出 VEC（max）12 dB、参考 120G.3.1.5。

因此，**12 dB 与“≤”方向得到两个独立厂商来源及 IEEE 工作组公开表格支持**。由于没有逐字核对付费正式出版文本，本笔记仍不声称已经完成正式标准原文审计。

## 3. VEC 的数学定义

### 3.1 单眼的定义

对 PAM4 的每只眼，定义：
- \(AV_i\)：该眼的 ideal eye opening / eye amplitude，即包围该眼的两个相邻 PAM4 电平之间的平均电压间距。
- \(EH_i\)：该眼在规定统计概率和参考接收机处理条件下的眼高。
- \(i \in \{\mathrm{low},\mathrm{mid},\mathrm{upp}\}\)。

单眼 VEC 的常见定义为：

\[
VEC_i = 20\log_{10}\left(\frac{AV_i}{EH_i}\right)\ \mathrm{dB}
\]

这里使用电压比，因此采用 \(20\log_{10}\)，不是功率比的 \(10\log_{10}\)。

直观解释：
- 若统计眼高等于理想眼开口，VEC = 0 dB。
- 统计眼高越小，\(AV/EH\) 越大，VEC 越大。
- VEC 量化的是相对于该眼理想电平间距的垂直闭合程度，而不是以 mV 表示的绝对剩余开口。

### 3.2 PAM4 的三只眼

四个电平的平均值记为 \(\mu_0,\mu_1,\mu_2,\mu_3\)，按电压从低到高排列。

理想眼开口（眼幅）为：

\[
AV_{\mathrm{low}} = \mu_1-\mu_0
\]

\[
AV_{\mathrm{mid}} = \mu_2-\mu_1
\]

\[
AV_{\mathrm{upp}} = \mu_3-\mu_2
\]

三只眼的统计眼高分别为：

\[
EH_{\mathrm{low}},\quad EH_{\mathrm{mid}},\quad EH_{\mathrm{upp}}
\]

于是：

\[
VEC_{\mathrm{low}}
=20\log_{10}\left(\frac{\mu_1-\mu_0}{EH_{\mathrm{low}}}\right)
\]

\[
VEC_{\mathrm{mid}}
=20\log_{10}\left(\frac{\mu_2-\mu_1}{EH_{\mathrm{mid}}}\right)
\]

\[
VEC_{\mathrm{upp}}
=20\log_{10}\left(\frac{\mu_3-\mu_2}{EH_{\mathrm{upp}}}\right)
\]

PAM4 的整体 VEC 取三者最大值：

\[
\boxed{
VEC = \max
\left(
VEC_{\mathrm{low}},
VEC_{\mathrm{mid}},
VEC_{\mathrm{upp}}
\right)
}
\]

注意：公式中的 \(\mu_i\) 是经规定参考接收机处理后的信号电平统计量，不是任意从原始示波器波形上选取的四个峰值。

### 3.3 \(\mu_i\)、AV 与 EH 从哪里来？

**电平平均值 \(\mu_i\)**

由参考接收机输出的 PAM4 波形，在规定的眼中心时间区域内，对属于相应符号电平的样本统计得到。公开 Keysight 测量说明指出，其 VEC 的 ideal opening 是包围该眼的相邻平均电平间距。

**理想眼开口 AV**

由相邻两级平均电平相减得到。三只眼分别有自己的 AV，不能简单假设三者完全相等，也不能用全摆幅除以三代替全部实测值。

**统计眼高 EH**

由对应眼上下两侧的统计分布边缘确定。802.3ck 的 C2M 方法使用概率口径，公开仪器资料给出的 IEEE 802.3ck VEC 眼缘概率为 10⁻⁵。其时间样本统计沿用 Annex 120G 的高斯加权方法。

**噪声标准差 σ**

若用高斯噪声模型作简化解释，可以写成：

\[
EH_i \approx AV_i - k\sigma_{\mathrm{eff},i}
\]

其中 \(k\) 取决于概率定义及所采用的统计模型，\(\sigma_{\mathrm{eff},i}\) 表示参考接收机输出端的等效噪声尺度。

但这只是解释噪声如何压缩眼高的近似模型，**不是本笔记认定的 802.3ck VEC 规范计算公式**。真实统计还可能包含非高斯噪声、ISI、抖动到幅度的转换及符号条件相关性。不能仅凭示波器测出的 RMS 噪声代替规定的 CDF 眼高。

### 3.4 为什么用 dB？

VEC 是理想眼开口与实际统计眼高的电压比的对数表示。

- 便于表示不同幅度尺度下的相对闭合程度。
- 同样的绝对 EH，在不同 AV 下会得到不同 VEC。
- 能将眼幅和噪声/ISI 导致的眼高损失联系起来。

例如，假设某只眼的 AV = 100 mV、EH = 25 mV：

\[
VEC=20\log_{10}(100/25)
\approx12.04\ \mathrm{dB}
\]

这是说明公式的教学例子，不是标准限值示例。

## 4. VEC 与 EH：互补而非替代

| 项目 | EH | VEC |
|---|---|---|
| 量纲 | mV | dB |
| 评价 | 绝对剩余眼开口 | 相对理想眼开口的闭合程度 |
| 关键因素 | 噪声、ISI、采样统计等 | 同样受噪声、ISI 影响，并相对于 AV 归一化 |
| 通过方向 | 越大越好 | 越小越好 |
| 本项 Host TP1a 线索 | EH ≥ 10 mV | VEC ≤ 12 dB |

为什么两项都要过：

- EH 防止信号的绝对垂直开口过小，即使归一化比例看起来尚可，也可能没有足够的电压裕量。
- VEC 防止眼高相对于电平间距过度闭合；仅有一个绝对 EH 数值，无法说明它相对于信号摆幅是否足够。
- 不同 lane 或不同均衡设置可能具有不同的 AV，因此不能用 EH 代替 VEC。
- 反过来，VEC 合格也不保证 EH 达到 10 mV。

因此，EH 与 VEC 必须分别判定。EH 的结果不能替代 VEC，VEC 的结果也不能替代 EH。

## 5. 三眼取值、最差眼与 lane 判定

### 5.1 三只眼分别计算

PAM4 必须分别计算：
- Lower eye VEC
- Middle eye VEC
- Upper eye VEC

IEEE 802.3ck 公开测量实现说明明确指出，PAM4 VEC 对每只眼测量；IEEE 802.3ck 的 pass/fail 采用三只眼中最差的结果，即 dB 数值最高的一只眼。

因此：

\[
VEC_{\mathrm{lane}} =
\max(VEC_{\mathrm{low}},VEC_{\mathrm{mid}},VEC_{\mathrm{upp}})
\]

判定：

\[
VEC_{\mathrm{lane}}\le12\ \mathrm{dB}
\]

### 5.2 不做三眼平均

错误做法：

\[
(VEC_{\mathrm{low}}+VEC_{\mathrm{mid}}+VEC_{\mathrm{upp}})/3
\]

这会让一只明显较差的眼被另外两只较好的眼掩盖。

正确做法是取最大 VEC。

### 5.3 逐 lane 判定

400GAUI-4 有四条电 lane。报告应分别列出每条 lane 的三眼 VEC 和最差眼结果。

| Lane | Lower VEC | Middle VEC | Upper VEC | Lane VEC（最大值） | 结果 |
|---|---:|---:|---:|---:|---|
| 0 | 8.4 dB | 9.1 dB | 9.7 dB | 9.7 dB | PASS |
| 1 | 10.1 dB | 11.4 dB | 10.7 dB | 11.4 dB | PASS |
| 2 | 9.8 dB | 12.3 dB | 10.9 dB | 12.3 dB | FAIL |
| 3 | 10.0 dB | 10.5 dB | 10.8 dB | 10.8 dB | PASS |

以上为教学数据。Lane 2 的 Middle eye 超过 12 dB，因此该 lane 不通过。不能将四条 lane 平均后把它判成通过。

### 5.4 与 EH 三眼最小值对照

EH 的 lane 结果：

\[
EH_{\mathrm{lane}}=\min(EH_{\mathrm{low}},EH_{\mathrm{mid}},EH_{\mathrm{upp}})
\]

VEC 的 lane 结果：

\[
VEC_{\mathrm{lane}}=\max(VEC_{\mathrm{low}},VEC_{\mathrm{mid}},VEC_{\mathrm{upp}})
\]

二者都采用最差眼原则，但方向相反：
- EH 取最小值。
- VEC 取最大值。

不要把 EH 的 min 规则套到 VEC，也不要把 VEC 的 max 规则套到 EH。

## 6. 与 EH 的联合 EQ 选择

### 6.1 参考接收机的组成

对 C2M Host TP1a，公开资料支持参考接收机包含：

1. 接收机输入折算噪声（receiver input-referred noise）。
2. 接收机噪声滤波器（receiver noise filter）。
3. 连续时间线性均衡器（CTLE）。
4. 决策反馈均衡器（DFE）。

其中 DFE 是否参与，本轮可关闭上一份 EH 笔记的疑问：**参与，公开资料明确列出四抽头 DFE。**

本项没有证据支持在 C2M Host TP1a 参考接收机中额外加入 FFE。不要把 802.3dj 或其他接口的 FFE 配置套进来。

### 6.2 CTLE 参数

公开 Tektronix 802.3ck 测量手册列出 TP1a 的 CTLE 参数范围：

| gDC2 条件 | gDC 范围 | gDC 步进 |
|---|---:|---:|
| gDC2 = 0 dB | −9 至 −2 dB | 1 dB |
| −1 ≤ gDC2 < 0 dB | −11 至 −2 dB | 1 dB |
| −2 ≤ gDC2 < −1 dB | −10 至 −4 dB | 1 dB |
| −3 ≤ gDC2 < −2 dB | −9 至 −4 dB | 1 dB |
| gDC2 | −3 至 0 dB | 0.5 dB |

这些是公开仪器实现给出的 TP1a 搜索范围，不能不加核对就称为正式标准原文的逐字参数表。

### 6.3 DFE 参数

公开 Keysight MOI 的 TP1a Auto-tune 流程明确写出：
- DFE 设置为 pulse response method。
- 使用 4 taps。
- 自动寻找 DFE taps。
- 对不同 CTLE gDC/gDC2 组合重新求取 DFE。
- 每组候选设置测量 EH 和 VEC。

Tektronix 手册也描述 802.3ck 参考接收机包括 DFE（4th Order）。

因此 DFE 参与是高可信结论。具体四个 tap 的全部数值限制、符号约定、采样相位和反馈延迟，本轮不从厂商示例推断为标准限制。

### 6.4 选择目标：最小化 VEC，同时满足 EH

IEEE 工作组公开评论处理记录给出重要的选择原则：用于报告的 gDC/gDC2 组合，应产生最小 VEC，同时 EH 仍符合相应接口的 EH 最低要求。

可表达为：

\[
\text{选择 }(gDC,gDC2,\mathrm{DFE})
\]

使：

\[
\min VEC
\]

约束：

\[
EH_{\mathrm{lane}}\ge EH_{\min}
\]

其中 Host TP1a 的 EH 最低值由对应表格给出，公开二手资料列为 10 mV。

不能简单说“最大化 EH 就是最佳 VEC 设置”。也不能分别挑选一个最大 EH 设置和另一个最小 VEC 设置，把两个结果拼在一起。

### 6.5 Keysight MOI 与 IEEE 工作组评论的差异

Keysight N1091CKCA MOI 的自动调谐算法描述为：对 CTLE 组合重新求 DFE，测量 EH 和 VEC，再按其软件可配置的比较规则选择设置。MOI 中提到用户可以选择 min/max/average 的比较方式。

这属于仪器软件的实现选项，不代表标准允许将三眼或多 lane 的平均值作为一致性 pass/fail 指标。

IEEE 工作组公开评论处理记录对优化目标的描述是：在 EH 符合规范要求的组合中最小化 VEC。最终测试报告必须列出实际采用的比较规则和每只眼结果。

### 6.6 不同接口不能混用

本笔记只采用 C2M Host TP1a 设置。

- TP1a：Host TX，采用对应 Host CTLE 参数范围。
- TP4 Near-end：Module TX 近端，有独立 CTLE 参数范围。
- TP4 Far-end：Module TX 远端，有独立 CTLE 参数范围和参考通道处理。
- TP4a：Host RX 输入测试，不是本项 TX 测量。
- TP0v：C2C 测量点，参考接收机配置不可直接套用。

## 7. 条款、表号和限值对应

| 项目 | 公开资料指向 | 本轮处理 |
|---|---|---|
| Host TX 输出特性 | Annex 120G.3.1 | 已确认 |
| Host output characteristics | Table 120G–1 | 已确认 |
| VEC 计算方法 | 120G.3.1.5 / 120G.5.2 测量方法 | 二手资料支持 |
| VEC 上限 | 12 dB | 双厂商交叉确认 |
| VEC 比较符 | max，≤ 12 dB | 厂商表格以最大值列示；IEEE 工作组表格列为 VEC(max) 12 dB |
| 三眼最差值 | 取三只眼最高 VEC | Keysight 官方公开帮助明确说明 |
| 统计概率 | 10⁻⁵ | Keysight IEEE 802.3ck VEC 帮助明确说明 |

注意：Table 120G–1 和 120G.3.1.5 是 Host TX 规范参数定位；120G.5.2 是眼图测量方法。不要把 120G.5.2 误写成限值所在表格。

**逐字核对待办：** 正式出版文本中的 VEC 方程编号、AV 电平平均值的精确定义窗口、Table 120G–1 的脚注和比较符原句，仍需在合法取得正式标准后关闭。

## 8. 常见误读清单

1. **把 VEC 当成原始示波器眼图的直接闭合程度。**  
   错。802.3ck C2M VEC 是在规定参考接收机和统计眼高口径下计算的指标。

2. **把 VEC ≤ 12 dB 套到模块侧 TP4。**  
   错。TP4 是 Module TX，虽有公开资料列出相同的 12 dB 数值，但它属于不同测试对象、近端/远端测量条件和 CTLE 配置。本笔记的结论仅针对 Host TP1a。

3. **用三眼平均值代替最差眼。**  
   错。PAM4 VEC 应分别计算三眼，取最大 dB 值判定。

4. **把 EH 的三眼最小值误当成 VEC 的三眼取值规则。**  
   错。EH 取 min；VEC 取 max。

5. **只最大化 EH，不检查 VEC。**  
   错。EH 与 VEC 是互补判据，联合 EQ 选择需在 EH 达标约束下最小化 VEC。

6. **认为 DFE 不参与 C2M Host TX 参考接收机。**  
   错。公开厂商手册明确列出四抽头 DFE，且 TP1a 自动调谐会重新求 DFE taps。

7. **把 Keysight 软件的 min/max/average 用户选项当成标准可任选项。**  
   错。软件 UI 的统计比较选项不能覆盖标准规定的最差眼判定原则。

8. **把 C2C、KR、CR 或 Module TP4 的 CTLE 范围直接用于 TP1a。**  
   错。不同接口和测试点具有不同参考接收机设置及通道条件。

9. **把 VEC = 12 dB 理解为 EH = 某个固定 mV。**  
   错。VEC 还取决于每只眼的 AV，不能从一个 VEC 限值推导唯一 EH。

10. **把 VEC 里的 10⁻⁵ 解释成真实链路 BER = 10⁻⁵。**  
    错。这是统计眼缘概率口径，不是对真实接收机误码率的直接测量。

## 9. 判读一份 VEC 报告的清单

### 9.1 测量边界

- [ ] DUT 确认是 C2M Host TX。
- [ ] 观察点确认是 TP1a。
- [ ] 使用 HCB，记录夹具型号和校准参考面。
- [ ] 未将 TP4、TP4a 或 TP0v 的数据误标为 TP1a。
- [ ] 记录四条 lane 的映射与方向。

### 9.2 激励

- [ ] 主路码型 PRBS13Q。
- [ ] 每 lane 符号率符合接口要求。
- [ ] 其他 lane 的活动状态和串扰校准记录完整。
- [ ] EH 与 VEC 测量没有未经说明地改变主路或串扰条件。

### 9.3 参考接收机

- [ ] 噪声滤波器类型及带宽有记录。
- [ ] receiver input-referred noise 已按参考接收机要求处理。
- [ ] CTLE 的 gDC/gDC2 参数和搜索范围有记录。
- [ ] DFE 为四抽头，并记录实际 taps。
- [ ] 没有误加其他接口的 FFE 或 EQ 配置。
- [ ] 最终参考接收机设置同时用于报告 EH 与 VEC。

### 9.4 统计与计算

- [ ] 使用 10⁻⁵ eye-edge probability。
- [ ] 时间统计窗为 ±0.05 UI。
- [ ] 高斯权重 σr = 0.02 UI。
- [ ] 每只眼分别报告 AV、EH 和 VEC。
- [ ] VEC 公式为 20log10(AV/EH) 的相应单眼比值。
- [ ] lane VEC 取三眼最大值。
- [ ] 不使用三眼平均值或 lane 平均值替代最差眼。

### 9.5 判定

- [ ] 每条 lane 的最差眼 VEC ≤ 12 dB。
- [ ] EH 单项另行满足其下限。
- [ ] 报告未将 EH 通过写成 VEC 通过。
- [ ] 报告未将 VEC 通过写成完整 TX 一致性通过。
- [ ] 报告给出测量不确定度、重复性或边界值处理说明。

## 10. 待核清单与关闭条件

| 编号 | 待核问题 | 缺少的证据 | 关闭条件 |
|---|---|---|---|
| VEC-01 | 正式出版版 VEC 方程编号与逐字公式 | 目前用公开仪器定义及早期 IEEE 接口方法交叉确认公式类别，尚未逐字核对 802.3ck-2022 | 合法取得出版文本，核对 120G.3.1.5 与 120G.5.2 的公式及符号 |
| VEC-02 | AV 的精确统计窗口 | 公开资料支持相邻平均电平差；802.3cd 旧版资料有 central 5% 描述，但不能直接当作 ck 正式条文 | 核对 120G.5.2 对 AV、四个电平平均值和时间窗口的定义 |
| VEC-03 | 12 dB 正式比较符原句 | Keysight、Tektronix 和 IEEE 工作组表格均支持 max 12 dB，但没有本笔记所需的出版原文逐字截图 | 合法核对 Table 120G–1 的 VEC(max) 行及其脚注 |
| VEC-04 | 多 lane 的规范性 pass/fail 原句 | 工程判读应逐 lane 检查，但本轮未取得明确写出 all lanes 的出版条文 | 核对 Table 120G–1 适用范围、lane 要求及 PICS/测试程序 |
| VEC-05 | gDC/gDC2 正式范围与完整步进 | 厂商公开表格可交叉参考，但不能代替标准原表 | 核对 Table 120G–10 对 TP1a 的参数范围、步进和约束 |
| VEC-06 | DFE 四抽头全部系数约束 | 厂商资料确认四抽头方法，但完整系数范围、符号、时序约束仍不完整 | 核对 93A.1.6 及 120G.5.2 引用参数 |
| VEC-07 | CDF 中 AV 的精确定义 | 当前公式以相邻平均电平间距为基础；完整样本归类和窗口处理未完全重建 | 取得完整 120G.5.2 计算步骤并与仪器导出数据对拍 |
| VEC-08 | EH 与 VEC 是否严格使用同一 EQ 结果 | IEEE 评论处理支持最小 VEC 且 EH 达标；厂商自动调谐实现有可配置选项 | 核对出版版最终选择规则，并用同一波形和配置复现实验 |
| VEC-09 | C2M Host 与 Module VEC 的共用/差异项 | 虽然均有 12 dB 二手表格支持，但 TP4 近端/远端条件不同 | 分别核对 120G.3.2、120G.5.2 与 TP4 的参数表，不能由 Host 结果推断 |
| VEC-10 | 噪声滤波器和 CTLE 的组合响应 | 厂商实现描述存在不同的前端滤波写法 | 取得正式传递函数、仪器校准说明及可复现的端到端响应 |

## 11. 来源清单

### 11.1 IEEE 官方公开工作组资料（一手工作组记录，非出版标准原文）

**[P1] IEEE P802.3ck D1.2 Task Force Review Comments — Closed Comments**  
https://www.ieee802.org/3/ck/public/20_07/closedcomments_3ck_08_0720.pdf  
用途：Comment #123、#246 的处理，说明 EQ 选择为 EH 满足规范下限时最小化 VEC；也说明不把 ESMW 擅自加入选择约束。

**[P2] IEEE P802.3ck D1.2 Final Closed Comments — Comment #231**  
https://www.ieee802.org/3/ck/comments/draft1p2/8023ck_D1p2_final_closedcomments_sortedByNumber.pdf  
用途：DFE 对眼图形状、采样时序的影响；EH 与 EW/ESMW 的区别；评论 #231 被拒绝的背景。

**[P3] IEEE P802.3ck D1.2 3rd Task Force Review Comments**  
https://www.ieee802.org/3/ck/public/20_07/closedcomments_3ck_03_0720.pdf  
用途：Comment #231 关于 DFE 反馈时序的讨论，指出 DFE 反馈延迟会影响眼图形状、EW 和 ESMW，但不影响在采样时刻优化的 EH。

**[P4] IEEE P802.3ck D2.2 Comment Resolution — Annex 120G**  
https://www.ieee802.org/3/ck/public/21_09/brown_3ck_02a_0921.pdf  
用途：公开的 Annex 120G 测量方法讨论；参考接收机和 VEC/EH 方法线索。

**[P5] IEEE P802.3ck D2.2 Comment Resolution — Annex 120G（May 2021）**  
https://www.ieee802.org/3/ck/public/21_05/brown_3ck_02a_0521.pdf  
用途：公开表格中 Host TX 的 EH、VEC、ERL 参数行；VEC max = 12 dB 的工作组记录。注意：这是工作组资料，不是出版标准原文。

**[P6] IEEE P802.3ck D2.2 Comment Resolution — VEC / EH Discussion**  
https://www.ieee802.org/3/ck/public/21_07/brown_3ck_02b_0721.pdf  
用途：Module 侧表格及 VEC/EH 相关评论；用于提醒 TP4 与 TP1a 是不同测试对象，不能混用。

**[P7] IEEE P802.3cd VEC specification for 50GAUI-1 C2M and 100GAUI-2 C2M**  
https://www.ieee802.org/3/cd/public/Nov17/dawe_3cd_01_1117.pdf  
用途：公开的前代 C2M VEC 数学定义示例，公式为三眼中最大 \(AV_i/V_i\) 的 20log10。此资料是 802.3cd 工作组材料，只作为公式沿革/交叉解释，不冒充 802.3ck 正式条文。

### 11.2 仪器厂商公开资料（二手总结、非原文）

**[S1] Keysight — D90103CKC IEEE 802.3ck Test Software MOI**  
https://www.keysight.com/us/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf  
用途：第 53 页 Host output characteristics at TP1a，列出 VEC(max) 12 dB，并引用 120G.3.1.5；第 74 页 TP1a Auto-tune，说明 CTLE + 四抽头 DFE 搜索及 EH/VEC 联合选择。

**[S2] Tektronix — TekExpress 400G-TXE Electrical Compliance Solution Application Help**  
https://www.tek.com/en/sitewide-content/manuals/t/e/k/tekexpress-400g-txe-electrical-compliance-solution-for-real-time-oscilloscope-application-help  
用途：Host TP1a 的 VEC 上限 12 dB；说明 802.3ck 眼图参考接收机包括噪声、连续时间滤波和四阶 DFE；说明 PRBS13Q 和串扰校准。

**[S3] Tektronix — TekExpress 400G-TXE Datasheet**  
https://www.tek.com/en/datasheet/tekexpress-400g-txe  
用途：独立于 MOI 的产品资料，再次列出 IEEE 802.3ck C2M Host TP1a VEC 最大值 12 dB。与 S2 同一厂商，作为补充而非完全独立证据。

**[S4] Keysight — FlexDCA PAM VEC measurement help**  
https://helpfiles.keysight.com/scopes/FlexDCA-UG/Content/Topics/Jitter-Mode/Toolbar-Meas-Tables/vertical_eye_closure.htm  
用途：解释 VEC 是理想眼开口与测量眼高的比值；PAM4 分三眼测量，802.3ck pass/fail 采用三眼中最高 VEC；概率口径为 10⁻⁵，电平平均值使用 5% 窗口。

**[S5] Keysight — PAM VEC command reference**  
https://helpfiles.keysight.com/scopes/FlexDCA-PG/Content/Topics/Commands/MEASure/EYE_PAM_VECLosure.htm  
用途：交叉说明 VEC 定义、三眼测量、Eye Opening reference 和 10⁻⁵ probability 设置。

**[S6] Keysight — N1091CKCA IEEE 802.3ck Test Software MOI**  
https://www.keysight.com/by/en/assets/9922-02010/reference-guides/N1091CKCA-IEEE-ck-Test-Software-MOI-latest.pdf  
用途：第 72 页 Auto-tune CTLE/DFE，说明 TP1a 参考接收机的四抽头 DFE 求解流程及 EH/VEC 联合比较。

**[S7] Tektronix — TekExpress 400G-TXE Application Help PDF**  
https://download.tek.com/manual/TekExpress_400G-TXE_ApplicationHelp_EN-US_077-1366-04_077136604.pdf  
用途：CTLE TP1a 搜索范围、步进和参考接收机实现说明。属于厂商实现资料，不等同于正式标准参数表。

---

## 12. 本轮冻结结论

1. Host TX TP1a 的 VEC 上限为 **12 dB**，比较方向为 **≤**；Keysight 与 Tektronix 两个独立厂商资料交叉确认，并有 IEEE 工作组公开表格支持。
2. PAM4 三只眼分别计算 VEC，lane 结果取三眼最大值；不能平均。
3. 参考接收机包含 CTLE 和四抽头 DFE；联合选择是在 EH 达标约束下最小化 VEC。
4. VEC 数学定义的基本比值已确认；802.3ck 出版版的公式编号、AV 精确窗口和部分 EQ 参数仍列待核。
5. 本轮只冻结 VEC，不扩展到 jitter、ERL 或其他 TX 测项。
