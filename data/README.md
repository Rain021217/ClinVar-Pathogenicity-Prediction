# Data Directory / 数据目录

[English](#english) | [中文](#中文)

---

<a name="english"></a>
## English Version

Due to large file sizes (>100MB), raw data files are not included in this repository.

### Data Acquisition

#### 1. ClinVar Variant Data

- **Source:** NCBI ClinVar FTP Server
- **URL:** https://ftp.ncbi.nlm.nih.gov/pub/clinvar/
- **File:** `variant_summary.txt.gz`
- **Version Used:** December 2025

**Download Command:**
```bash
wget https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
gunzip variant_summary.txt.gz
```

#### 2. UniProt Human Proteome

- **Source:** UniProt Downloads
- **URL:** https://www.uniprot.org/downloads
- **File:** `UP000005640_9606.fasta.gz` (Human reference proteome)

**Download Command:**
```bash
wget https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/reference_proteomes/Eukaryota/UP000005640/UP000005640_9606.fasta.gz
gunzip UP000005640_9606.fasta.gz
```

#### 3. Gene ID Mapping

- **Source:** NCBI Gene
- **URL:** https://ftp.ncbi.nlm.nih.gov/gene/DATA/
- **File:** `gene2accession.gz`

### Processed Data Files

After running `notebooks/clinvar_data_processing_v3.ipynb`, the following files will be generated:

| File | Description | Size (approx.) |
|------|-------------|----------------|
| `modeling_dataset_final.csv` | Final dataset with 20 features | ~1.5 GB |
| `X_train.npy` | Training feature matrix | ~800 MB |
| `X_test.npy` | Test feature matrix | ~200 MB |
| `y_train.npy` | Training labels | ~40 MB |
| `y_test.npy` | Test labels | ~10 MB |
| `feature_names.npy` | Feature name array | <1 KB |

### Data Statistics

| Category | Count | Percentage |
|----------|-------|------------|
| Pathogenic + Likely Pathogenic | 311,103 | 4.97% |
| Benign + Likely Benign | 5,950,874 | 95.03% |
| **Total** | **6,261,977** | **100%** |

**Train/Test Split:** 80%/20% with stratified sampling (random_state=42)

- Training set: 5,009,581 samples (248,882 pathogenic)
- Test set: 1,252,396 samples (62,221 pathogenic)

### Notes

1. All variant types are **Single Nucleotide Variants (SNVs)** only
2. Excluded: insertions, deletions, complex variants
3. Excluded: Variants of Uncertain Significance (VUS) and conflicting interpretations
4. Protein sequences mapped via GeneID → UniProt Accession ID

### Contact

If you need access to processed data files, please contact:
- **Email:** jinpengli@stu.pku.edu.cn

---

<a name="中文"></a>
## 中文版本

由于文件体积较大（>100MB），原始数据文件未包含在此仓库中。

### 数据获取

#### 1. ClinVar 变异数据

- **来源：** NCBI ClinVar FTP 服务器
- **URL：** https://ftp.ncbi.nlm.nih.gov/pub/clinvar/
- **文件：** `variant_summary.txt.gz`
- **使用版本：** 2025年12月

**下载命令：**
```bash
wget https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
gunzip variant_summary.txt.gz
```

#### 2. UniProt 人类蛋白质组

- **来源：** UniProt 下载
- **URL：** https://www.uniprot.org/downloads
- **文件：** `UP000005640_9606.fasta.gz`（人类参考蛋白质组）

**下载命令：**
```bash
wget https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/reference_proteomes/Eukaryota/UP000005640/UP000005640_9606.fasta.gz
gunzip UP000005640_9606.fasta.gz
```

#### 3. 基因 ID 映射

- **来源：** NCBI Gene
- **URL：** https://ftp.ncbi.nlm.nih.gov/gene/DATA/
- **文件：** `gene2accession.gz`

### 处理后的数据文件

运行 `notebooks/clinvar_data_processing_v3.ipynb` 后，将生成以下文件：

| 文件 | 描述 | 大小（约） |
|------|------|------------|
| `modeling_dataset_final.csv` | 包含20个特征的最终数据集 | ~1.5 GB |
| `X_train.npy` | 训练特征矩阵 | ~800 MB |
| `X_test.npy` | 测试特征矩阵 | ~200 MB |
| `y_train.npy` | 训练标签 | ~40 MB |
| `y_test.npy` | 测试标签 | ~10 MB |
| `feature_names.npy` | 特征名称数组 | <1 KB |

### 数据统计

| 类别 | 数量 | 占比 |
|------|------|------|
| 致病性 + 可能致病性 | 311,103 | 4.97% |
| 良性 + 可能良性 | 5,950,874 | 95.03% |
| **总计** | **6,261,977** | **100%** |

**训练/测试集划分：** 80%/20% 分层抽样（random_state=42）

- 训练集：5,009,581 个样本（致病性 248,882 个）
- 测试集：1,252,396 个样本（致病性 62,221 个）

### 注意事项

1. 所有变异类型仅为**单核苷酸变异（SNVs）**
2. 已排除：插入、缺失、复杂变异
3. 已排除：意义不明变异（VUS）和冲突解读
4. 蛋白质序列通过 GeneID → UniProt Accession ID 映射

### 联系方式

如需获取处理后的数据文件，请联系：
- **邮箱：** jinpengli@stu.pku.edu.cn
