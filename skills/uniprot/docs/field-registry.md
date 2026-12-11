# 字段查询模式 — extract 数据层 + JSON / Markdown 输出

`scripts/uniprot_parse.py` 除整文件 Markdown/FASTA 模式外,支持对同一份 UniProtKB 全量 JSON
按字段名查询信息,stdout 输出结构化 JSON 或 Markdown 片段,不落盘。

## 用法

```bash
# 列出全部可用字段
python3 uniprot_parse.py RAW.json --list-fields

# 按字段名取数据(可多字段,逗号分隔,保持给定顺序;默认 json 格式)
python3 uniprot_parse.py RAW.json --fields diseases,variants

# 显式指定输出格式
python3 uniprot_parse.py RAW.json --fields function --format json

# Markdown 片段输出:片段与整文件对应章节逐字一致,直接呈现给用户
python3 uniprot_parse.py RAW.json --fields disordered_regions --format md

# 多字段 md:按请求顺序拼接,片段间空一行
python3 uniprot_parse.py RAW.json --fields diseases,variants --format md
```

- `--list-fields`:输出 `{"ok": true, "fields": [{"name", "description"}, ...]}`,不读取输入文件(可搭配任意/缺失路径)。
- `--fields`:字段模式,永不写文件;`--out` 若出现被忽略。
- 无 `--fields` 且无 `--list-fields` 时为原整文件模式,`--format` 若出现直接忽略。
- 字段模式成功输出单行紧凑 JSON 或纯 Markdown 文本;md 格式下无数据字段输出空字符串(不报错)。
  JSON 输出形如:
  `{"ok": true, "accession": "P04637", "mode": "fields", "fields": {"<name>": <data>, ...}}`

## Markdown 片段(md)规格

- **整章节字段**(片段 = 整文件对应章节的完整渲染,含 `##` 标题):`overview`(等于标题块)、
  `names`、`function`、`subcellular_location`、`ptm`、`expression`、`interaction`、`structure`、
  `domains`、`keywords`、`publications`、`xrefs`、`entry_info`、`miscellaneous`。
- **部分字段**(片段 = 所属章节标题 + 该字段对应小节;整文件没有的小节标题在此补上):
  - `diseases` → `## Pathology` + 整文件 **Diseases** 小节(逐字一致)
  - `variants` → `## Pathology` + `**Variants**` + 病理特征表
  - `disruption_phenotype` → `## Pathology` + `**Disruption phenotype**` + 文本
  - `polymorphism` → `## Pathology` + `**Polymorphism**` + 文本
  - `disordered_regions` → `## Family & Domains` + `**Disordered regions**` + 过滤后特征表
  - `isoforms` → `## Sequence` + 整文件 Sequence 章节的 Isoforms 小节(Events 行 + 异构体表)
  - `sequence` → `## Sequence` + 长度/质量行 + 序列特征表 + RNA editing + Sequence caution + 序列代码块(不含 Isoforms 小节)
- 字段无数据时输出空字符串(不报错),退出码 0。

## 错误码

错误统一输出 `{"ok": false, "error": {"code", "message"}}`,退出码 2。

| 错误码 | 触发条件 |
| --- | --- |
| `file_not_found` | 输入文件不存在 / 未指定路径 |
| `invalid_json` | JSON 解析失败或读取异常 |
| `invalid_entry` | 条目缺少 primaryAccession |
| `unknown_field` | `--fields` 含未知字段(message 列出全部可用字段) |
| `unsupported_format` | `--fields` 时指定非 json/md 格式(如 `--format csv`) |
| `conflicting_args` | `--list-fields` 与 `--fields` 同时给出 |

## 字段注册表(26 个)

通用约定:

- **标准化特征对象**(含 `features` 的字段共用):
  `{"type", "start"|null, "end"|null, "position", "description", "feature_id"|null,
  "evidences": ["Source:id", ...], "original"|null, "alternatives"|[str]|null,
  "ligand": {"name","id"}|null}`。`position` 复用整文件 `_position` 格式化结果;
  `original`/`alternatives` 来自 `alternativeSequence`,`ligand` 来自特征 `ligand` 键。
- **文本项**:`{"value": str, "molecule": str|null}`(molecule 来自 comment 的 `molecule` 键)。
- 数据不存在时一律给空结构(空列表 / null),JSON 仍正常返回。

| 字段 | 内容 | JSON 关键字段 |
| --- | --- | --- |
| overview | 条目概览 | `accession`、`secondary_accessions`、`entry_name`、`status`(含 Inactive 原因)、`organism`、`common_name`、`taxon_id`、`genes[].name/synonyms`、`protein_existence`、`annotation_score` |
| names | 名称与分类 | `recommended_name`、`short_names`、`ec_numbers`、`alternative_names`、`orf_names`、`submitted_names`、`genes`、`organism`、`common_name`、`lineage`、`taxon_id` |
| function | 功能 | `texts`(FUNCTION)、`activity_regulation`、`pathway`、`catalytic_activity[].name/ec/rhea`、`cofactors[].name/database/id`、`cofactor_notes`、`biophysicochemical`(km/vmax/absorption/ph_dependence 等)、`sites`(Active/Binding/Site) |
| subcellular_location | 亚细胞定位 | `locations`(location;topology;orientation 拼接)、`notes` |
| ptm | 翻译后修饰 | `texts`(PTM)、`mass_spectrometry[].mol_weight/error/method/molecule/note`、`features`(PTM 特征) |
| expression | 表达 | `tissue_specificity`、`induction`、`developmental_stage` |
| interaction | 相互作用 | `subunit`、`interactions[].interactor/gene/intact_id/experiments/organism_differ` |
| structure | 结构 | `features`(Helix/Beta strand/Turn) |
| domains | 结构域与家族 | `texts[].section("Domain"/"Similarity")/value/molecule`、`features`(家族特征) |
| diseases | 疾病 | `diseases[].name/acronym/accession/description/mim/note`、`general_notes`(仅 note 的 DISEASE comment) |
| variants | 变异 | `features`(Natural variant/Mutagenesis 等病理特征) |
| disruption_phenotype | 破坏表型 | `texts` |
| polymorphism | 多态性 | `texts` |
| disordered_regions | 无序区域 | `features`(type=Region 且 description 含 "Disordered") |
| transmembrane | 跨膜区 | `features`(type=Transmembrane) |
| signal_peptide | 信号肽 | `features`(type=Signal) |
| topological_domains | 拓扑域 | `features`(type=Topological domain) |
| coiled_coil | 卷曲螺旋 | `features`(type=Coiled coil) |
| compositional_bias | 组成偏倚区 | `features`(type=Compositional bias) |
| isoforms | 异构体 | `events`、`isoforms[].name/synonyms/isoform_ids/sequence_ids/sequence_status`(ALTERNATIVE PRODUCTS) |
| sequence | 序列信息 | `length`、`mol_weight`、`crc64`、`sequence`、`features`(序列特征)、`rna_editing[]`、`sequence_cautions[]` |
| keywords | 关键词 | `groups[].category/names`(按出现顺序) |
| publications | 文献 | `references[].number/title/citation_type/authors/journal/volume/first_page/last_page/date/pubmed/doi/scope`(journal 缺失时回退 submissionDatabase) |
| xrefs | 交叉引用 | `databases[].database/entries[].id/properties/isoform_id`(properties 跳过 value=="-",按首次出现分组) |
| entry_info | 条目信息 | `entry_name`、`accession`、`secondary_accessions`、`status`、`first_public`、`last_annotation_update`、`last_sequence_update`、`entry_version`、`sequence_version`、`protein_existence`、`annotation_score` |
| miscellaneous | 杂项 | `texts[].section(Miscellaneous/Caution/Allergen/Biotechnology/Pharmaceutical/Toxic dose/未知 topic)`、`web_resources[].name/url` |