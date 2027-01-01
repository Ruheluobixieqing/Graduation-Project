# 准备工作

## 优化目标

### 核心优化目标

最小化系统总能耗，即：$$\min E_{\text{total}}$$

系统总能耗由以下几个部分组成：$$E_{\text{total}} = E_{\text{upload}} + E_{\text{ISL}} + E_{\text{compute}} + E_{\text{return}}$$

其中，$E_{\text{upload}}$ 表示地面用户向卫星上传任务所消耗的能量；$E_{\text{ISL}}$ 表示卫星之间转发任务所消耗的能量；$E_{\text{compute}}$ 表示卫星执行计算任务消耗的能量；$E_{\text{return}}$ 表示卫星将计算结果回传给地面用户所需要消耗的能量。

### 实验辅助评价指标

- 指标一：最大化单位能量完成的有效任务量，即：$$\max \eta = \frac{N_{\text{success}}}{E_{\text{total}}}$$
    其中，$N_{\text{success}}$ 表示单位时间内完成的任务总数;${E_{\text{total}}}$ 表示单位时间内完成任务的总能量消耗


- 指标二：同时优化能耗和时延，构造一个综合代价函数：$$\min C = \alpha \frac{E}{E_0} + (1-\alpha) \frac{T}{T_0}$$

    其中，$E$ 表示能耗，$T$ 表示时延；$E_0$、$T_0$ 用于归一化；$\alpha$ 为权重系数，用于调整能耗或时延在优化时的目标权重。