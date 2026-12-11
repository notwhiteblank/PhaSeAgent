# UniProt 解析完整性审计

产物:`scripts/uniprot_parse.py` — 解析 UniProtKB REST API 全量 JSON(large JSON 格式)为与
UniProt 网页章节一致、可由工具消费的 Markdown + FASTA。

## 审计来源

- UniProtKB 官方用户手册(注释类型与特征类型全集):
  https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/docs/userman.htm
- REST API 真实条目实证(本文件所列映射均用下列 accession 的
  `https://rest.uniprot.org/uniprotkb/<ACC>.json` 抽查验证):

| Accession | 验证内容 |
| --- | --- |
| P01308 | SEQUENCE CAUTION + PHARMACEUTICAL |
| P0DTC1 | POLYMORPHISM |
| Q9NII1 | RNA EDITING + DEVELOPMENTAL STAGE + DISRUPTION PHENOTYPE |
| P27815 | BIOPHYSICOCHEMICAL PROPERTIES(Km/Vmax/pH) |
| O75821 | MASS SPECTROMETRY |
| P02538 | ALLERGEN |
| P46013 | BIOTECHNOLOGY |
| A0A1L4BJ98 | TOXIC DOSE |
| P69905 | Initiator methionine 特征 |
| P80225 | Non-terminal residue + Non-adjacent residues 特征 |

## 29 个官方 comment topics 全集映射

结构形态:`文本` = `{"commentType": X, "texts": [{"value": ...}]}(可选 molecule 前缀);
`结构化` = 该 topic 专属字段(kineticParameters / molWeight / positions 等)。

| commentType | 结构形态 | 归属章节 / 小节 |
| --- | --- | --- |
| ALLERGEN | 文本 | Miscellaneous / Allergen |
| ALTERNATIVE PRODUCTS | 结构化 | Sequence / Isoforms |
| BIOPHYSICOCHEMICAL PROPERTIES | 结构化 | Function / Biophysicochemical properties |
| BIOTECHNOLOGY | 文本 | Miscellaneous / Biotechnology |
| CATALYTIC ACTIVITY | 结构化 | Function / Catalytic activity |
| CAUTION | 文本 | Miscellaneous / Caution |
| COFACTOR | 结构化 | Function / Cofactor |
| DEVELOPMENTAL STAGE | 文本 | Expression / Developmental stage |
| DISEASE | 结构化 | Pathology / Diseases |
| DISRUPTION PHENOTYPE | 文本 | Pathology / Disruption phenotype |
| DOMAIN | 文本 | Family & Domains / Domain |
| ACTIVITY REGULATION | 文本 | Function / Activity regulation |
| FUNCTION | 文本 | Function / Function |
| INDUCTION | 文本 | Expression / Induction |
| INTERACTION | 结构化 | Interaction / Binary interactions |
| MASS SPECTROMETRY | 结构化 | PTM/Processing / Mass spectrometry |
| MISCELLANEOUS | 文本 | Miscellaneous(无小节标题) |
| PATHWAY | 文本 | Function / Pathway |
| PHARMACEUTICAL | 文本 | Miscellaneous / Pharmaceutical |
| POLYMORPHISM | 文本 | Pathology / Polymorphism |
| PTM | 文本 | PTM/Processing / PTM |
| RNA EDITING | 结构化 | Sequence / RNA editing |
| SEQUENCE CAUTION | 结构化 | Sequence / Sequence caution |
| SIMILARITY | 文本 | Family & Domains / Similarity |
| SUBCELLULAR LOCATION | 结构化 | Subcellular location |
| SUBUNIT | 文本 | Interaction / Subunit |
| TISSUE SPECIFICITY | 文本 | Expression / Tissue specificity |
| TOXIC DOSE | 文本 | Miscellaneous / Toxic dose |
| WEB RESOURCE | 结构化 | Miscellaneous / Web resources |

上述 29 个全集固化在模块级集合 `_KNOWN_COMMENT_TOPICS`,作为兜底判断依据。

## 官方 feature keys 与解析器分组映射表

JSON 特征 `type` 字段对应的官方 feature key。星号 `*` 标注本次补全的三类。

| 官方 feature key(JSON `type`) | 解析器分组(章节) |
| --- | --- |
| Active site | Sites(Function) |
| Binding site | Sites(Function) |
| Site | Sites(Function) |
| Chain | PTM/Processing |
| Peptide | PTM/Processing |
| Propeptide | PTM/Processing |
| Signal | PTM/Processing |
| Transit peptide | PTM/Processing |
| Modified residue | PTM/Processing |
| Lipidation | PTM/Processing |
| Glycosylation | PTM/Processing |
| Disulfide bond | PTM/Processing |
| Cross-link | PTM/Processing |
| Non-standard residue | PTM/Processing |
| **Initiator methionine #** | PTM/Processing(新增) |
| Helix | Structure |
| Beta strand | Structure |
| Turn | Structure |
| Domain | Family & Domains |
| Region | Family & Domains |
| Motif | Family & Domains |
| Zinc finger | Family & Domains |
| Coiled coil | Family & Domains |
| Repeat | Family & Domains |
| Compositional bias | Family & Domains |
| DNA binding | Family & Domains |
| Calcium binding | Family & Domains |
| Transmembrane | Family & Domains |
| Topological domain | Family & Domains |
| Intramembrane | Family & Domains |
| Natural variant | Pathology |
| Mutagenesis | Pathology |
| Frameshift | Pathology |
| Non-consecutive residues | Pathology |
| Erroneous gene model prediction | Pathology |
| Erroneous initiation | Pathology |
| Erroneous termination | Pathology |
| Erroneous translation | Pathology |
| Alternative sequence | Sequence |
| Sequence conflict | Sequence |
| Sequence uncertainty | Sequence |
| **Non-terminal residue #** | Sequence(新增) |
| **Non-adjacent residues #** | Sequence(新增) |

分组集合由模块级集合定义:`_SITES`、`_PTM_FEATURES`、`_STRUCTURE_FEATURES`、
`_FAMILY_FEATURES`、`_PATHOLOGY_FEATURES`、`_SEQ_FEATURES`;其并集为 `_KNOWN_FEATURES`。

## 兜底策略

- **未知 commentType**:`_KNOWN_COMMENT_TOPICS` 之外的任何 commentType 一律渲染进
  Miscellaneous 章节(置于 Toxic dose 之后、Web resources 之前),不静默丢弃:
  - 含 `texts` 键 → 按文本型渲染,小节标题取该 topic 的 title case(如 `UNKNOWN TOPIC` →
    `Unknown Topic`);
  - 不含 `texts` 键 → 小节标题同上,内容为该 comment 除 `commentType` 外每个顶层键一行
    `- {key}: {json.dumps(value, ensure_ascii=False)}`。
- **未知 feature type**:不属于 `_KNOWN_FEATURES` 的 `type` 一律进 `## Other features`
  特征表。