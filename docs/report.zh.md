# 选择哪 23 次观测有助于恢复文本嵌入？

Beyond Pairwise Overlap: Shared-Value Observations for Compositional Text Embeddings

Wenzhang Du · 开放研究报告 · v1.0.3 · 2026-12-01

六项二元编辑能产生 64 种目录版本。两种方案各编码 23 种，用同一规则估计其余版本。在 2,048 个以独立事实句书写的合成世界中，相比两两重叠成环，观测三项编辑共用同一城市的组合，使 BGE 和 E5 的归一化重建误差分别降低 53.4% 和 36.0%。单个事实的检索排序另有独立的评估指标。

## 三项交换共享一个城市，或形成三个不同的重叠

把居住地字段中的都柏林与阿克拉对换，工作地字段中的都柏林与首尔对换，学习地字段中的都柏林与雅典对换。三次交换都涉及都柏林。现在只改最后一次，换成阿克拉与首尔。三次交换仍然两两有交集，但每一对相交在不同的城市。若只给相交的交换连一条边，两种情形画出来都是三角形。

![三条边共享一座城市与每两条边共享不同城市的对照。](../figures/design.png)

图 1。星形方案里有一座城市贯穿三次交换。环形方案里，每一对交换共享的城市都不同。两图中相交的交换对数相同。

[原始资料](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/figures/design.pdf)

## 观测预算相同的两种设计

四人名录上的六个二元编辑产生 64 个状态。Star23 和 Cycle23 各编码 23 个状态，均用同一二次重建规则推算其他状态。实验改变联合观测的选择，同时固定观测数、目标状态和解码器。两种文本形式分别以原子句和压缩语句表述同一组事实。

BGE-small 和 E5-small 各编码 2,048 个合成测试世界。三种指标分别回答三个问题。归一化均方误差衡量重建向量与真实向量的距离。R22 检查能否从 22 个候选中认出正确的名录版本。均衡查询排序则检查，按一项事实搜索时，相关记录排在什么位置。

## 未见状态的重建与辨认

比较时固定编码器、文本格式、23 次观测的预算和目标状态。在 2,048 个世界内逐一配对，共享城市方案在两种编码器与两种文本格式上都降低了重建误差。对压缩格式，在 22 个候选中准确辨认目标状态的概率分别提高 15.45 个百分点（BGE）与 15.80 个百分点（E5）。Qwen 核查使用同一批世界中预先选定的 512 个。

![四项配对比较中，共享城市方案的归一化嵌入重建误差均较低。](../figures/paired-comparison.png)

点为 2,048 个配对世界上环形方案减共享城市方案的误差，正值表示共享城市方案误差较低。线段是预设八项比较族的同时 95% 区间，右侧数值为 NMSE 绝对差。

[原始资料](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

每个单元格依次列出 Star23 与 Cycle23。归一化均方误差（NMSE）越低，重建越接近真实嵌入。R22 越高，从 22 个候选中认出正确版本的比例越大。见原稿表 1。

| 编码器与文本 | 归一化误差 | 状态检索率 (%) |
| --- | --- | --- |
| BGE · Atomic | 0.01238 / 0.02657 | 99.02 / 96.00 |
| BGE · Compressed | 0.31746 / 0.72291 | 93.55 / 78.10 |
| E5 · Atomic | 0.01514 / 0.02367 | 98.15 / 96.80 |
| E5 · Compressed | 0.29736 / 0.69517 | 93.63 / 77.83 |

[原始资料](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

## 检索一个指定事实

对于 BGE 的单句文本嵌入，同实体查询的 nDCG@5 提高 0.12424 个百分点，跨实体查询下降 0.03569 个百分点。对 E5 的压缩文本，共同城市方案辨认正确名录的成功率提高了 15.80 个百分点，均衡查询的 nDCG@5 却下降了 0.03542 个百分点。即使按版本识别效果选好了索引，也还需要用实际要处理的查询检验它。

证据来自固定检查点、四人名录和特定的 23 状态方案。Qwen 比较沿用了原测试池的子集。自然文档、更大的编辑空间及独立世界池将检验这一规律的外推范围。

## 按世界复算配对差值

CPU 回放读取公开的标量测量，在每个世界内先平均六个条件，再比较两种方案。它核对八项主要对照，并用原来的 10,000 次自助抽样重建 512 个 Qwen 世界的配对区间。归档提供合成输入、观测方案、校准选择和排序记录。为新文本计算嵌入时需要相应的编码器。

用原统计实现对 2,048 个配对世界做同一组自助抽样，可以恢复全部八项同时 95% 区间；整组的临界值为 2.70526。

```sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
```

## 引用与材料

[原版论文 · PDF](https://dqswordman.github.io/assets/reports/shared-value-embeddings/manuscript.pdf) · [固定版本与校验值](https://github.com/dqswordman/shared-value-embeddings/releases/tag/v1.0.1) · [结果映射与复现范围](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/reproduction.md) · [交互式证据浏览](https://huggingface.co/spaces/DQSWORDMAN/shared-value-embeddings) · [方法源码与核验说明](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/methods.md)
