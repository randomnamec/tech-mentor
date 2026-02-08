# 生物信息学分析工作流参考

## 工作流路由

根据数据类型选择对应工作流：

| 数据类型 | 工具链 | 关键步骤 |
|----------|--------|----------|
| Bulk RNA-seq | STAR/HISAT2 → featureCounts → DESeq2/edgeR | 差异表达 → 富集分析 → 可视化 |
| scRNA-seq | CellRanger → Seurat/Scanpy → Harmony/scVI | QC → 整合 → 聚类 → 注释 → 功能分析 |
| snRNA-seq | CellRanger → Seurat → Harmony | 同 scRNA，MT% 阈值不同 |
| ChIP-seq | Bowtie2 → MACS2 → DiffBind | Peak calling → 差异结合 → Motif |
| ATAC-seq | Bowtie2 → MACS2 → ChromVAR | 开放染色质 → TF 足迹 |
| WGS/WES | BWA → GATK → Mutect2/Strelka | 变异检测 → 注释 → 驱动突变 |
| 空间转录组 | SpaceRanger → Seurat → BayesSpace | 空间特征 → 空间域 → 配体-受体 |
| 宏基因组 | Kraken2/MetaPhlAn → HUMAnN3 | 物种组成 → 功能通路 |

## 通用流程框架

### Step 1: 数据质控
- FastQC / MultiQC 质量报告
- 适配器去除（Trim Galore / fastp）
- 质控阈值选择：
  - 基于数据实际分布设定，不用死板阈值
  - 展示分布图让用户确认

### Step 2: 比对/定量
- 选择参考基因组版本（GRCh38/GRCm39）
- 确认注释文件版本（Ensembl/GENCODE/UCSC）
- 记录所有版本号用于方法描述

### Step 3: 统计分析
**方法选择原则**：
- 先检查数据分布，再选方法
- 两组比较：t-test/Wilcoxon（看正态性）
- 多组比较：ANOVA/Kruskal-Wallis → 事后检验
- 生存分析：Cox 回归 → KM 曲线
- 始终进行多重检验校正（BH/Bonferroni）
- 向用户说明为什么选择该方法

### Step 4: 可视化
参考 `visualization-standards.md`

### Step 5: 结果解读
- 严格基于真实数据
- 区分统计显著和生物学意义
- 指出局限性
- 建议验证实验

## 常见陷阱

### RNA-seq
1. **批次效应未处理**: 多批次数据必须检查并处理批次效应
2. **生物学重复不足**: 少于 3 个生物学重复时，统计power不足，需说明
3. **P 值通胀**: 未做多重检验校正导致假阳性
4. **基因ID混乱**: Ensembl/Symbol/Entrez 混用导致信息丢失
5. **归一化方法不当**: FPKM/TPM/CPM 适用场景不同

### 单细胞
1. **过度过滤**: 过严的QC导致丢失重要细胞群
2. **过度聚类**: 分辨率过高导致虚假亚群
3. **注释偏差**: 仅靠 marker 基因不够，需要结合功能验证
4. **整合过度**: 过度整合会消除真实的生物学差异
5. **批次与生物学差异混淆**: 需要仔细区分

## 方法描述模板

分析完成后，可生成论文 Methods 段落，包含：
- 软件名称 + 版本号
- 参考基因组 + 注释版本
- 关键参数设置
- 统计方法 + 阈值
- 可视化工具

格式示例：
```
RNA-seq data were aligned to the GRCh38 reference genome using STAR (v2.7.11a) 
with default parameters. Gene-level counts were quantified using featureCounts 
(Subread v2.0.6) with GENCODE v44 annotation. Differential expression analysis 
was performed using DESeq2 (v1.42.0) with a significance threshold of adjusted 
P < 0.05 and |log2FC| > 1.
```
