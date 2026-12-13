# Step 02-03｜C2M Host TX Transition Time at TP1a

> 专题：IEEE 802.3ck 一致性测试  
> 阶段：Step 02 — 400GAUI-4 C2M 发射机  
> 本轮测项：Host TX Transition Time（上升/下降转换时间）  
> 测量参考面：TP1a  
> 标准位置：IEEE Std 802.3ck-2022，Annex 120G  
> 证据口径：IEEE 工作组公开资料 + Keysight / Tektronix 公开 MOI 或应用说明  
> 重要说明：未绕过或引用付费会员版 IEEE 标准原文；厂商说明均属于“二手总结、非原文”。

## 1. 范围与本轮结论

本笔记只核对 400GAUI-4 C2M 的 Host TX 在 TP1a 的 Transition Time，不展开 jitter、ERL、输出幅度、EH、VEC 等其他 TX 测项。

### 1.1 冻结结论

| 项目 | 本轮结论 | 证据状态 |
|---|---|---|
| 被测对象 | C2M Host TX | 已确认 |
| 测量点 | TP1a，经 HCB 引出 | 已确认 |
| 标准条款定位 | 120G.3.1.4；Table 120G–1 | IEEE 工作组公开表格与两家厂商 MOI 对得上 |
| 主路码型 | PRBS13Q | Keysight MOI 明确 |
| 测量边沿 | 隔离的外电平 PAM4 −1→+1 上升边、+1→−1 下降边；Keysight 的 `000333` / `333000` 是对应的 Gray-coded PAM4 符号标签序列 | Tek、Keysight MOI 与 OIF PAM4 符号/电平映射可相互解释 |
| 百分比基准 | 以该隔离边沿的外电平 −1 与 +1 为 0%/100%；即 PAM4 最低与最高电平之间的 full outer-to-outer swing，不是相邻内眼电平间距 | Tek 给出模拟电平与窗口；OIF Table 17-5 将 Gray-coded symbol 0→3 的阈值关联到 V−1 与 V+1 |
| Short mode 下限 | rise ≥ 10 ps；fall ≥ 10 ps | Keysight 与 Tektronix 交叉确认；IEEE 工作组公开表格支持 10 ps |
| Long mode 下限 | rise ≥ 15 ps；fall ≥ 15 ps | Keysight 与 Tektronix 交叉确认；IEEE 公开评论/表格记录对最终表述的逐字对应仍待核 |
| 统计量 | 最小 rise time、最小 fall time，分别与下限比较 | Keysight MOI 明确 |
| 参考接收机 EQ | 不使用 EH/VEC 的 CTLE+DFE 参考接收机；采用边沿测量链路 | 高可信；Tektronix 描述第四阶 Bessel-Thomson 测量滤波，Keysight 算法直接分析采集波形 |
| 串扰 | C2M Host 测试配置可能包含反向串扰；Keysight 要求 Host 测试的串扰源在 TP4 校准 | 校准点和目标有资料；该转换时间子测试是否每次均需启用所有串扰源，待核 |

**核心通过线：**
- Host 请求 Short mode：最小上升时间和最小下降时间均不得小于 10 ps。
- Host 请求 Long mode：最小上升时间和最小下降时间均不得小于 15 ps。

比较方向是**最小值下限**，不是最大值上限。数值越小表示边沿越快；过快也可能不符合该项要求。

### 1.2 证据等级

- **已确认**：至少两家独立仪器厂商公开资料相互支持，且有 IEEE 工作组公开资料佐证。
- **高可信**：公开资料给出明确测量方法，但正式出版文本或完整参数仍未逐字核对。
- **待核**：来源没有充分说明，或版本/术语不完全一致。
- **工程解释**：用于解释测试意义，不作为标准原文的规范性理由。

## 2. 判据意识四问

### 2.1 测谁？

- DUT：提供 400GAUI-4 C2M 接口的 Host。
- 被测方向：Host transmitter output。
- 物理测量点：TP1a。
- 连接路径：Host TX → Host PCB/连接器 → Host Compliance Board（HCB）→ TP1a → 校准后的示波器测量通道。
- 评价对象：TP1a 处的差分 PAM4 波形中规定的隔离上升/下降边沿。

TP1a 是 Host TX 的 compliance point。不要与以下点混淆：

| 测试点 | 对象/方向 | 本轮是否适用 |
|---|---|---|
| TP1a | Host TX 输出 | **适用** |
| TP4 | Module TX 输出 | 不适用 |
| TP4a | Host RX 输入 | 不适用 |
| TP1 | Module RX 输入 | 不适用 |

IEEE 工作组公开 Figure 120G–3 的说明将 TP1a 标在 Host 发射路径的 HCB 侧。Keysight MOI 的 Host output characteristics 也明确写明测量在 TP1a。

### 2.2 给什么激励？

Keysight D90103CKC MOI 对 TP1a Transition Time 明确使用 **PRBS13Q**，并分别搜索：
- 上升边符号标签序列：`000333`；
- 下降边符号标签序列：`333000`。

这里的 `0`、`3` 是 Gray-coded PAM4 的**符号标签**，不是把归一化电压电平写成 0 和 3，也不是四个电平按幅度从低到高编号后将 0、3 误读为 −3、+3。

OIF-CEI-05.3 的公开定义提供了关键映射交叉证据：其 Table 17-5 将 Gray-coded PAM4 symbol transition `0 to 3` 标为 R03，并将该边沿的阈值写为 `(V−1 + V+1)/2`；这表明符号标签 0 和 3 对应外侧 PAM4 电平 V−1 与 V+1。相反方向 `3 to 0` 对应 F30。因此，Keysight 的 `000333` / `333000` 与 Tektronix 描述的三次 −1 后三次 +1、以及三次 +1 后三次 −1，是同一类外电平隔离转换的两种记号表达，不是相邻内电平跳变。

Tektronix 将码型名称写为 `QPRBS13-CEI`，并给出模拟电平标签 −1、+1 和特定 symbol index。Keysight 写 PRBS13Q，并以 Gray-coded symbol 标签 `0`、`3` 搜索。二者属于相近的 PRBS13 PAM4 实现语境；本轮能确认两家在**被测边沿的电平跨度**上相符，但不据此宣称两种 pattern 生成器的完整比特序列在所有配置下逐位相同。

**与 EH/VEC 的关系：** 主路码型与前两项 Host TX EH/VEC 一样，Keysight MOI 明确为 PRBS13Q。但 Transition Time 不使用 EH/VEC 的眼图统计算法；它定位特定的外电平孤立边沿并直接测量其 20%–80% 时间。

#### 串扰 lane 条件

Keysight MOI 的 C2M Crosstalk Calibration 说明：
- Host 测试时，串扰源在 TP4 校准；
- 不使用参考接收机；
- 校准目标差分峰峰值为 845 mV；
- 校准目标 Transition Time 为 8.5 ps。

这说明 Host 测试系统中的反向串扰源有独立校准要求。但该段是 C2M Host/Module 测试的总体串扰校准说明，并未明确逐项规定 TP1a Transition Time 采集时必须启用哪些 lane、每条 lane 的串扰码型和相位关系。

因此本轮不把“所有 lane 必须同时激活”写成已确认的 Transition Time 条件。报告应记录串扰源是否启用、哪些 lane 活动、校准结果及其在本次采集中的状态。

### 2.3 在哪观察？

**物理观察点：TP1a。**

本项不是 EH/VEC 的参考接收机后眼图测量：
- 不以 CTLE+四抽头 DFE 后的统计眼图作为转换时间波形；
- 不在 BER/CDF 等高斯加权窗口内寻找边沿；
- 直接在 TP1a 采集的差分波形中识别规定的孤立 PAM4 边沿；
- Tektronix 说明其测量输入可使用第四阶 Bessel-Thomson 滤波后的信号。

因此应区分：
1. **TP1a**：DUT 的电气参考面。
2. **示波器/测量滤波链**：决定可观测边沿的带宽与响应。
3. **EH/VEC 参考接收机**：包含规定接收机噪声滤波、CTLE、DFE 的统计眼图处理；不应套用到本项 Transition Time。

Tektronix 对本项提到第四阶 Bessel-Thomson 滤波，但公开页面只写 appropriate bandwidth，本轮未确认 802.3ck Host TP1a Transition Time 的唯一规范截止频率。不可擅自把 EH/VEC 的 40 GHz Butterworth、CTLE 或 DFE 设置搬到这里。

夹具方面，使用 HCB 将 Host 端口引至 TP1a；示波器通道校准和夹具/连接线补偿应有记录。不要通过未经说明的去嵌入把观察参考面移到 Host 芯片引脚。

### 2.4 哪条判据定通过？

根据 Keysight D90103CKC MOI 的 Table 3 / Host output characteristics at TP1a，以及 Tektronix TekExpress 400G-TXE 的 IEEE 802.3ck Transition Time 表：

| Host 请求模式 | 最小上升时间 | 最小下降时间 | 比较方向 |
|---|---:|---:|---|
| Short mode | ≥ 10 ps | ≥ 10 ps | 最小值下限 |
| Long mode | ≥ 15 ps | ≥ 15 ps | 最小值下限 |

IEEE 工作组公开材料中的 Table 120G–1 记录支持 10 ps 的 Host 最小 Transition Time；公开评论讨论了 Short/Long mode 的区分。两家仪器厂商对 10 ps / 15 ps 两个模式的最终测试值一致。

**逐项判定：**
- Short mode：minimum rise time ≥ 10 ps，且 minimum fall time ≥ 10 ps。
- Long mode：minimum rise time ≥ 15 ps，且 minimum fall time ≥ 15 ps。

上升与下降不能互相抵消，也不能把两者平均后比较。
四条 lane 应分别得到 rise/fall 结果；不能以 lane 平均值掩盖某条 lane 的失败。

## 3. Transition Time 的定义与测量细节

### 3.1 测量的是哪一种 PAM4 跳变？

Tektronix 的公开方法将边沿描述为隔离的：
- `−1 → +1` PAM4 上升边；
- `+1 → −1` PAM4 下降边。

这里的 `−1` 与 `+1` 是 PAM4 的**两个外侧归一化电压电平**，不是相邻内侧电平。该转换是从最低外电平到最高外电平（或反向）的 full outer-to-outer transition。

Keysight MOI 用 PRBS13Q 的 Gray-coded PAM4 符号标签序列识别同类边沿：
- `000333`：三个 symbol 0 后接三个 symbol 3，形成外电平上升边；
- `333000`：三个 symbol 3 后接三个 symbol 0，形成外电平下降边。

符号标签与模拟电平的关系不能按“0、1、2、3 就是归一化电压 −3、−1、+1、+3”理解。OIF-CEI-05.3 的 Table 17-5 将 symbol transition `0 to 3` 对应的参考阈值列为 `(V−1 + V+1)/2`，直接支持 symbol 0 / 3 对应 V−1 / V+1 外电平。故 `000333` 与 Tek 的三次 −1 后三次 +1 描述的是同类外电平边沿。

本项不是任意相邻 PAM4 电平跳变的总体平均，也不是只测一个内眼的 `−1/3 → +1/3` 跳变。

### 3.2 20%–80% 的百分比基准

Tektronix 说明，边沿的 0% 和 100% 电平可分别用边沿前、后的稳定电平窗口估计：
- 0% level：相对边沿 −1.5 UI 至 −1 UI 窗口内的平均信号；
- 100% level：相对边沿 +1.5 UI 至 +2 UI 窗口内的平均信号。

令这两个估计电平为 \(V_0\)、\(V_{100}\)，则：

\[
V_{20}=V_0+0.2(V_{100}-V_0)
\]

\[
V_{80}=V_0+0.8(V_{100}-V_0)
\]

上升边：

\[
t_r=t(V_{80})-t(V_{20})
\]

下降边按时间先后经过 80% 和 20% 电平，测量区间长度为：

\[
t_f=t(V_{20})-t(V_{80})
\]

这里的 20%/80% 以**该孤立外电平边沿的 0% 到 100% 幅度**为基准。对本项 −1↔+1 边沿，这就是 PAM4 最低外电平 V−1 与最高外电平 V+1 之间的 full outer-to-outer differential swing；不是某一相邻电平间距（单只眼的电压间距）。

边沿两侧的平均电平窗口是公开 Tektronix 方法给出的估计办法；正式出版版是否逐字规定相同窗口，仍列入待核项。

### 3.2.1 消除 `000333` 与 `−1→+1` 的表面矛盾

两份厂商资料采用了不同层次的记号：

| 资料 | 记号层次 | 上升边写法 | 表示的物理电平 |
|---|---|---|---|
| Keysight D90103CKC MOI | Gray-coded PAM4 符号标签 | `000333` | symbol 0 → symbol 3，即 V−1 → V+1 |
| Tektronix TekExpress | 归一化模拟 PAM4 电平 | 三个 −1 后接三个 +1 | V−1 → V+1 |
| OIF-CEI-05.3 | 符号标签与电平阈值的交叉定义 | Table 17-5 的 R03：0→3 | 阈值 `(V−1 + V+1)/2` |

OIF-CEI-05.3 Clause 16.C.1.1/16.C.1.2 定义 Gray coding 与 PAM4 encoding；Clause 16.C.3.1 说明 QPRBS13-CEI 由 PRBS13 经 Gray coding 和 PAM4 encoding 生成。其 Table 17-5 将 `0 to 3` 标为 R03，并使用 `(V−1 + V+1)/2` 作为该转换阈值。这是符号 0/3 与模拟外电平 V−1/V+1 对应的关键证据。

因此：
- `000333` 不是“归一化幅度 0 到 3”，而是符号标签 0 连续三次、再到符号标签 3 连续三次。
- Tektronix 的 −1、+1 是对应的模拟 PAM4 外侧电平。
- 两种记号表示同一种外电平转换，百分比基准也一致：V−1 到 V+1 的 full outer-to-outer swing。

注意：OIF-CEI-05.3 是 OIF Implementation Agreement，用于解释码型编码和符号映射；它不是 IEEE 802.3ck 的出版标准。它不能替代对 Annex 120G.3.1.4 的正式版逐字核验。

### 3.3 上升沿和下降沿分别测量

Keysight MOI 把本测项分成两个独立子测试：
- Minimum Output Rise Time (20%–80%)
- Minimum Output Fall Time (20%–80%)

两者有不同的 pattern 搜索和测量结果：
- Rise：`000333`
- Fall：`333000`

两项均有各自的最小时间下限，必须分别通过。

### 3.4 参与统计的跳变与统计量

公开 Keysight MOI 的算法为：
1. 获取/采集波形。
2. 验证信号为 PRBS13Q。
3. 找到上升边 `000333` 或下降边 `333000`。
4. 测量 20%–80% 时间。
5. 将**最小**上升/下降时间与模式限值比较。

所以本项比较的不是所有 PAM4 跳变的平均值，而是指定孤立边沿测量集合中的最小 rise time 和最小 fall time。

公开资料没有完整说明：
- 每个 PRBS13Q 捕获记录中应识别多少个有效边沿；
- 是否对多个 acquisition/trial 再取全局最小；
- 不完整 pattern、边沿重叠或异常波形如何剔除；
- 软件如何处理多个阈值交叉（ringing / multiple crossings）。

这些属于测量算法的实现细节，不能自行补成标准要求。

### 3.5 Short mode / Long mode 的含义

Table 120G–1 的 Host TX Transition Time 与 Host 请求的模块工作模式相关：
- Host requests short mode：下限 10 ps。
- Host requests long mode：下限 15 ps。

这里不是在 TP1a 直接测量“短线/长线”的物理长度，也不是说 Host TX 自身有两种完全不同的电气接口。它是 C2M 应用配置/Host 请求的模块输出模式条件；该模式与相应通道插入损耗和系统工作条件相关。

不要将 TP4 Module TX 的 8.5 ps 下限误用于 TP1a Host TX。

## 4. 与 EH、VEC、Jitter 和 ESMW 的边界

本轮只定义边界，不展开其他测项。

| 指标 | 测量对象/方法 | 主要结果 |
|---|---|---|
| Transition Time | TP1a 原始/规定滤波波形中的指定孤立 PAM4 边沿 | ps；分别取最小 rise/fall |
| EH | 参考接收机处理后的统计眼图 | mV；三眼取最小 |
| VEC | 参考接收机处理后的统计眼图 | dB；三眼取最大 |
| Jitter | 边沿时间相对理想时钟的偏差统计 | UI/ps 等 |
| ESMW | 眼图对称性掩模宽度 | UI |

Transition Time 是边沿本身的转换速度；Jitter 是边沿到达时间的偏差，两者不是同一量。
EH/VEC 依赖参考接收机和统计眼图处理；Transition Time 使用指定孤立边沿及 20%–80% 交越时间。
ESMW 是眼图掩模相关指标，不是转换时间的另一种表达。

### 为什么设置最小转换时间？

最小 Transition Time 限制过快边沿，避免不必要的高频能量、串扰和对相邻通道/接收端的额外压力。这是工程层面的解释；本轮没有把它当作正式标准的逐字设计理由。

## 5. 条款与表格定位

| 标准位置 | 内容 | 本轮核对 |
|---|---|---|
| Annex 120G | C2M AUI | 已确认 |
| 120G.3.1 | Host output characteristics | Keysight/Tektronix 均引用 |
| Table 120G–1 | Host output characteristics at TP1a | 两家厂商表格均引用 |
| 120G.3.1.4 | Transition Time | Keysight 表格直接引用；IEEE 工作组公开表格亦列该引用 |
| 120G.3.2.1 | Short/Long module output mode 定义线索 | 正式版逐字内容待核 |
| 120G.5.1 | 测量/电气条件相关章节 | 本项不以其代替 120G.3.1.4 |

**规范性结论的证据说明：**
- Keysight MOI Table 3：Host TP1a Transition Time (min)，Short 10 ps、Long 15 ps，引用 120G.3.1.4。
- Tektronix TekExpress 400G-TXE：同一接口、同一 TP1a、同样给出 Short 10 ps、Long 15 ps。
- IEEE P802.3ck Task Force 公开材料：Table 120G–1 的 Host transition time 行明确引用 120G.3.1.4；公开评论记录显示 Short/Long mode 与插入损耗/模式选择有关。

由于没有逐字核对付费正式出版文本，本笔记不声称已完成正式标准原文审计。尤其是 Table 120G–1 是否以单行脚注或分项形式完整表达两个模式的限值，应在合法取得出版文本后关闭。

## 6. 常见误读

1. **把 10 ps / 15 ps 当成最大转换时间。**  
   错。它们是最小值下限，转换时间太短才失败。

2. **把 Short mode 的 10 ps 用于 Long mode。**  
   错。Long mode 下限为 15 ps。

3. **把 TP4 Module TX 的 8.5 ps 用于 TP1a Host TX。**  
   错。TP4 与 TP1a 是不同被测对象和不同表格。

4. **把 Keysight 的 `000333` 解释为“数字符号 0 到 3 就是幅度电平 0 到 3”，再认为它与 Tek 的 −1→+1 不同。**  
   错。`0`、`3` 是 Gray-coded PAM4 符号标签；OIF Table 17-5 将 `0 to 3` 的阈值关联到 `(V−1 + V+1)/2`，对应外侧电平 V−1→V+1。

5. **把 20%–80% 误当作相邻内眼的电压开口，或对所有 PAM4 转换类型求平均。**  
   错。本项针对外侧电平 −1↔+1 的隔离边沿；公开 MOI 指定 `000333` 和 `333000` 的符号标签序列，并比较最小 rise/fall。

6. **将 EH/VEC 的 CTLE+DFE 参考接收机套到 Transition Time。**  
   错。Transition Time 是 TP1a 指定边沿的时域测量；Tektronix 对其描述为第四阶 Bessel-Thomson 滤波输入，未采用 EH/VEC 的统计眼图参考接收机。

7. **只测上升沿，不测下降沿。**  
   错。Keysight MOI 将 minimum rise time 与 minimum fall time 分为独立测试。

8. **把 10 ps / 15 ps 当作四 lane 的平均限值。**  
   错。每条 lane 的 rise/fall 应分别满足；lane 间平均不能掩盖失败。

9. **认为启用串扰生成器就代表串扰校准完成。**  
   错。Keysight MOI 明确要求 C2M Host 测试的串扰源在 TP4 按规定目标校准；本次测试是否启用、校准状态都应有记录。

## 7. 测试报告判读清单

### 7.1 DUT 与参考面
- [ ] DUT 明确为 400GAUI-4 C2M Host TX。
- [ ] 测量点明确为 TP1a。
- [ ] 使用 HCB，记录夹具、连接器、线缆和校准参考面。
- [ ] 没有将 TP4、TP4a 或 TP1 数据混入。
- [ ] 没有未经说明地将参考面去嵌入到 Host 封装/芯片侧。

### 7.2 模式与激励
- [ ] 记录 Host 请求 Short mode 还是 Long mode。
- [ ] 记录主路码型；Keysight 实现为 PRBS13Q。
- [ ] 若仪器显示 QPRBS13-CEI，记录软件版本及码型定义。
- [ ] 记录 53.125 GBd 信令速率配置。
- [ ] 记录串扰源是否启用、哪些 lane 活动、码型及校准状态。
- [ ] 若使用 Keysight C2M Host 串扰校准，确认 TP4、无参考接收机、845 mV differential p-p、8.5 ps 目标的记录。

### 7.3 测量链与算法
- [ ] 记录示波器、软件版本、采样率、模拟带宽和探测连接。
- [ ] 记录是否应用第四阶 Bessel-Thomson 滤波及其带宽。
- [ ] 确认没有错误应用 EH/VEC 的 Butterworth+CTLE+DFE 参考接收机。
- [ ] Rise 使用 Keysight 表示的 `000333`（symbol 0→3 外电平上升）或经确认等价的 QPRBS13-CEI 序列。
- [ ] Fall 使用 `333000`（symbol 3→0 外电平下降）或经确认等价的 QPRBS13-CEI 序列。
- [ ] 不把符号标签 0/3 误当作幅度值；确认对应模拟外电平 V−1 / V+1。
- [ ] 记录 0%/100% 电平估计方式；如采用 Tek 方法，保存 −1.5 至 −1 UI、+1.5 至 +2 UI 窗口。
- [ ] 20%/80% 以 V−1 至 V+1 的 full outer-to-outer swing 为基准，不以相邻眼电平间距为基准。
- [ ] 记录有效边沿数量、被排除边沿及原因。
- [ ] 报告最小 rise time 与最小 fall time，不只报告平均值。

### 7.4 判定
- [ ] Short mode：每 lane minimum rise ≥ 10 ps。
- [ ] Short mode：每 lane minimum fall ≥ 10 ps。
- [ ] Long mode：每 lane minimum rise ≥ 15 ps。
- [ ] Long mode：每 lane minimum fall ≥ 15 ps。
- [ ] 上升与下降分别判定。
- [ ] 四 lane 不取平均替代逐 lane 通过。
- [ ] 报告中的比较方向为下限（greater than or equal to）。

## 8. 待核清单与关闭条件

| 编号 | 待核问题 | 缺少的证据 | 关闭条件 |
|---|---|---|---|
| TT-01 | Table 120G–1 中 10 ps / 15 ps 的正式出版版逐字排版、脚注 | 两家厂商 MOI 一致；IEEE 工作组表格对 10 ps 支持较直接，但未逐字核对出版文本的最终行/脚注 | 合法取得 802.3ck-2022，核对 Table 120G–1 与 120G.3.1.4 |
| TT-02 | Long mode 15 ps 的最终规范性原文 | Keysight、Tektronix 两家 MOI 一致；公开评论有模式讨论，但当前可见工作组表格摘录对 15 ps 的呈现不完整 | 取得正式版相应表格和 120G.3.1.4 原文，确认 shall 与比较符 |
| TT-03 | 0%/100% 电平窗口是否属于出版标准规定 | Tektronix 明确给出窗口；Keysight MOI 未同样展开 | 核对 120G.5.2 或 120G.3.1.4 的正式测量定义 |
| TT-04 | 第四阶 Bessel-Thomson 的精确带宽/截止频率 | Tektronix 只写 appropriate bandwidth；Keysight 公开步骤未列出完整数值 | 取得正式测量滤波器响应或仪器校准说明，明确阶数、截止频率和容差 |
| TT-05 | Keysight PRBS13Q 与 OIF QPRBS13-CEI 的完整序列是否逐位等价 | 本轮已用 OIF Table 17-5 关闭 0/3 符号标签到 V−1/V+1 外电平的映射疑问；但两种 pattern generator 的完整 PRBS 初态、Gray mapping、symbol order 是否逐位一致仍缺少直接对照 | 取得双方公开 pattern 定义/生成多项式、seed、Gray mapping 和一周期符号序列，逐符号比对；若序列不同，记录差异但不影响已确认的外电平边沿跨度 |
| TT-06 | 000333 / 333000 的有效边沿计数和最小值聚合层级 | MOI 说明最小 rise/fall，但没有完整给出记录内及多次 acquisition 的聚合算法 | 取得 MOI 完整算法说明或仪器原始报告字段，确定每个 lane、每个 trial 的最小值规则 |
| TT-07 | Host TX Transition Time 测量时串扰 lane 的强制状态 | Keysight 给出 C2M Host 串扰校准位置和目标，但没有明确逐项说明本测项每次必须启用哪些源 | 核对 120G.3.1.4 及相关测试配置/脚注，确认激活 lane、方向、码型、相位和校准要求 |
| TT-08 | Short/Long mode 与请求信号/通道条件的正式定义 | 厂商表格明确两个 mode；工作组评论解释与插入损耗有关 | 核对 120G.3.2.1 正式定义及 120G.3.1.4 对 Host 请求模式的引用 |
| TT-09 | 20%–80% 交越遇到 ringing / 多次 crossing 的选择规则 | 公开方法未完整说明多交越时取哪一次 | 取得标准算法或厂商可审计的边沿提取规则，并用边沿波形对拍 |

## 9. 来源清单

### 9.1 IEEE 工作组公开资料（一手工作组记录；不是出版标准原文）

**[P1] IEEE P802.3ck Task Force，Diminico，Rise time – 12G.3.1.4 supplemental，2021-01，第 13 页**  
链接：https://www.ieee802.org/3/ck/public/21_01/diminico_3ck_05_0121.pdf#page=13  
支撑：Table 120G–1 Host output characteristics at TP1a；Host transition time 行引用 120G.3.1.4；Figure 120G–3 显示 TP1a 位于 Host/HCB compliance point。该材料中的早期数值/草案状态必须与后续材料区分，不能单独用于冻结最终 10/15 ps。

**[P2] IEEE P802.3ck Task Force，Brown，MO test setup / Comment 188，2021-05，第 10 页**  
链接：https://www.ieee802.org/3/ck/public/21_05/brown_3ck_02a_0521.pdf#page=10  
支撑：公开评论对 Host 请求 Short/Long mode 的转换时间条件进行讨论；说明模式与插入损耗/均衡相关；列出 Host output characteristics 的 10 ps Transition Time 行及 120G.3.1.4 参考。该公开记录不能代替出版版对 Long mode 15 ps 的逐字核对。

**[P3] IEEE P802.3ck Task Force，Brown，MO test setup，2021-05，第 9 页**  
链接：https://www.ieee802.org/3/ck/public/21_05/brown_3ck_02a_0521.pdf#page=9  
支撑：C2M Module TX TP4 与 Host TP1a 是不同测试对象；说明 C2M 反向串扰配置及校准语境。不要将 TP4 8.5 ps 限值套到 Host TP1a。

### 9.2 仪器厂商公开资料（二手总结、非原文）

**[S1] Keysight，D90103CKC IEEE 802.3ck Conformance Application Methods of Implementation，Revision 1.21.3.0，2025-09，第 53、57 页**  
链接：https://www.keysight.com/us/en/assets/9923-01199/reference-guides/D90103CKC-IEEE-ck-Test-Software-MOI-latest.pdf#page=57  
支撑：
- 第 53 页 Table 3：TP1a Host Transition Time 最小值，Short 10 ps、Long 15 ps；引用 120G.3.1.4。
- 第 57 页：TP1a Transition Time 使用 PRBS13Q；上升 pattern `000333`，下降 pattern `333000`；分别测 minimum rise/fall；Short 下限 10 ps、Long 下限 15 ps。
- 该页只把 `000333` / `333000` 称为 pattern，并未在该算法段落定义数字标签到模拟电平的映射；映射需结合 OIF PAM4 symbol-level 定义解释。
- 第 32 页：C2M Host 串扰校准在 TP4、不使用参考接收机，目标 differential p-p 845 mV、transition time 8.5 ps。

**[S2] Tektronix，TekExpress 400G-TXE Electrical Compliance Solution Application Help，Transition time 小节**  
链接：https://www.tek.com/en/manual/oscilloscope/tekexpress-400gtxe-electrical-compliance-solution-for-real-time-oscilloscope-application-helpdpo7000  
支撑：
- Transition Time 表：Host TP1a Short 10 ps、Long 15 ps，均为 minimum；Module TP4 另为 8.5 ps。
- 输入：QPRBS13-CEI pattern 或经过第四阶 Bessel-Thomson 滤波的有效信号。
- 定义：rise/fall 为 20%–80% 或 80%–20%；隔离外电平 −1→+1 / +1→−1 PAM4 边沿。
- 指定序列：三次 −1 后三次 +1，以及反向序列；symbol index 1820–1825、2086–2091；symbols 1–7 为连续七个 +1。
- 0%/100% 电平估计窗口：边沿前 −1.5 UI 至 −1 UI、边沿后 +1.5 UI 至 +2 UI。

**[S3] Keysight，D90103CKC IEEE 802.3ck Conformance Application，Remote Programmer's Reference，第 32 页**  
链接：https://www.keysight.com/ge/en/assets/9923-02436/programming-guides/D90103CKC-IEEE-ck-Test-Software-Remote-Prog-Ref-latest.pdf#page=32  
支撑：软件测量项目列表中包含 Transition Time - Rise Time (20%-80%)，可用于确认软件将上升时间作为独立测量项；不单独作为限值证据。

**[S4] Tektronix，TekExpress 400G-TXE Printable Application Help PDF，第 48 页附近**  
链接：https://download.tek.com/manual/400G-TXE-Online-Help_2_Traditional_US_Letter_PDF_EN-US_077136602.pdf#page=58  
支撑：独立 PDF 版 TekExpress 帮助文档中的 20%–80% 边沿定义、模式限值和电平窗口，便于固定页码引用。它与 S2 属同一厂商，不算独立厂商来源。

**[S5] Keysight，D90103CKC IEEE 802.3ck Measurement and Conformance Application Software Datasheet，第 7 页**  
链接：https://www.keysight.com/us/en/assets/3120-1539/data-sheets/D90103CKC-IEEE-802-3ck-Measurement-and-Conformance-Application-Software.pdf#page=7  
支撑：说明 120G.3.1 对应 100GAUI-1、200GAUI-2、400GAUI-4 C2M Host output characteristics；用于核对接口与条款分组，不作为转换时间数值或符号映射的独立证据。

**[S6] OIF，Implementation Agreement OIF-CEI-05.3，2025-07-17，Clause 16.C.1.1–16.C.1.2、16.C.3.1 / 16.C.4.1，第 355–357 页；Table 17-5，第 376 页**  
链接：https://www.oiforum.com/wp-content/uploads/OIF-CEI-05.3.pdf  
定位：
- Clause 16.C.1.1–16.C.1.2：Gray coding 与 PAM4 encoding 的功能定义；Clause 16.C.3.1：QPRBS13-CEI 是将 PRBS13 按本 Annex 的 Gray coding 与 PAM4 encoding 形成的四电平 pattern。
- Clause 16.C.4.1：Transition Time 定义为隔离 −1→+1 或 +1→−1 PAM4 边沿的 20%–80% / 80%–20% 时间；指定三次 −1 后三次 +1，以及反向序列；列出 symbols 1820–1825、2086–2091；说明 0%/100% 估计窗口。
- Table 17-5：Gray-coded PAM4 symbol transition `0 to 3`（R03）的阈值为 `(V−1 + V+1)/2`，`3 to 0`（F30）相反。该表提供数字符号标签 0/3 对应外侧电平 V−1/V+1 的公开映射证据。
说明：OIF-CEI 是独立公开 Implementation Agreement，不是 IEEE 802.3ck 出版标准；用于解释符号编码与边沿映射，不替代 Annex 120G 的规范性条款。

## 10. 本轮冻结结论

1. 400GAUI-4 C2M Host TX Transition Time 在 TP1a 测量，条款定位为 120G.3.1.4，参数行位于 Table 120G–1。
2. Short mode 最小上升/下降时间均为 **10 ps**；Long mode 均为 **15 ps**。Keysight 与 Tektronix 两家独立厂商公开资料交叉确认；本次符号映射纠错不影响限值。
3. Keysight 的 `000333` / `333000` 是 Gray-coded PAM4 符号标签序列；结合 OIF Table 17-5 的 R03/F30 阈值映射，分别对应外电平 V−1→V+1 与 V+1→V−1。Tektronix 的 −1/+1 是模拟归一化电平标签。两者边沿跨度相同，不是内眼相邻电平跳变。
4. 20%–80% 以外电平 −1 与 +1 之间的 full outer-to-outer swing 为基准，不是相邻内眼电平间距。
5. 上升与下降分别测量；`000333` / `333000` 对应的最小 20%–80% 时间分别比较，不取平均。
6. 本项不是 EH/VEC 的 CTLE+DFE 参考接收机统计眼图测量；Tektronix 描述第四阶 Bessel-Thomson 测量滤波，但精确带宽待核。
7. 待核项仍为 **9 项**（TT-01 至 TT-09），本轮修正没有增加或删除待核编号。
8. 本轮不涉及 jitter、ERL、输出幅度或其他 TX 测项。
