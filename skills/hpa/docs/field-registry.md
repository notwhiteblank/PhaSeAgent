# 字段查询模式 — extract 数据层 + JSON / Markdown 输出

`scripts/hpa_parse.py` 对 HPA 单基因条目文件(条目 JSON 或全量 XML)按字段名查询,
stdout 输出结构化 JSON 或 Markdown 片段,不落盘。无 `--fields` 时为整文件模式,
产出 `<Gene>.md` 全量报告。

## 两种输入

| 输入 | 获取方式 | 内容 |
| --- | --- | --- |
| 条目 JSON(`.json`,约 10KB) | `GET https://www.proteinatlas.org/<ENSG>.json` | 分类性信息:亚细胞定位、表达特异性/分布、疾病、蛋白分类、预后 |
| 全量 XML(`.xml`,约 1-2MB) | `GET https://www.proteinatlas.org/<ENSG>.xml` | 明细:逐组织 IHC 蛋白水平、逐组织 RNA nTPM、预测定位、ICC 定位明细 |

脚本自动识别输入格式(首字符 `{` → JSON,`<` → XML)。

## 用法

```bash
# 列出全部可用字段(含各字段所需输入格式)
python3 hpa_parse.py --list-fields

# 按字段名取数据(可多字段,逗号分隔;默认 json 格式)
python3 hpa_parse.py ./hpa/<ENSG>.json --fields subcellular,disease

# Markdown 片段输出,直接呈现给用户
python3 hpa_parse.py ./hpa/<ENSG>.xml --fields subcellular_detail,tissue_protein --format md

# 整文件模式:产出 ./hpa/<Gene>.md + stdout summary
python3 hpa_parse.py ./hpa/<ENSG>.xml --out ./hpa
```

- `--list-fields`:输出 `{"ok": true, "fields": [{"name","description","source"}, ...]}`,source 标注字段所需输入格式(json/xml/both)。
- `--fields`:字段模式,永不写文件。
- 请求了与当前输入格式不匹配的字段时:JSON 输出中该字段被跳过并在 `warnings` 中说明(提示改取另一种格式的文件),不报错;md 输出直接跳过。

## 字段注册表(18 个)

### JSON 输入(条目摘要)

| 字段 | 内容 |
| --- | --- |
| gene_info | `gene`、`synonyms`、`ensembl`、`uniprot`、`description`、`chromosome`、`position` |
| protein_class | HPA 蛋白分类列表 |
| evidence | `summary` + `hpa`/`uniprot`/`nextprot` 分项 |
| function_keywords | `biological_process`、`molecular_function`(UniProt 关键词) |
| disease | 疾病关联列表 |
| subcellular | `main_location`、`additional_location`、`locations`、`reliability_if`、`secretome_location`、`secretome_function`、`ccd_protein`、`ccd_transcript` |
| rna_categories | 11 个数据集(组织/单细胞类型/脑/血液/细胞系/癌/鼠脑/猪脑等)各自的 `specificity`/`distribution`/`score`/`value`,另含 `tissue_cell_type_enrichment` |
| protein_categories | 组织与细胞类型的 `specificity`/`distribution` |
| cancer_prognostics | `cancer`、`prognostic_type`、`prognostic`、`is_prognostic`、`p_val`(仅有数据的癌种) |
| blood_concentration | `immunoassay_pg_per_l`、`mass_spec_pg_per_l` |
| expression_clusters | 组织/脑/血/细胞系/单细胞表达聚类 |
| interactions | `count`(互作蛋白数) |
| antibodies | `ids`、`rrid`、`reliability_ih`、`reliability_mouse_brain` |

### XML 输入(全量明细)

| 字段 | 内容 |
| --- | --- |
| gene_info | 同 JSON 版,另含 `ncbi_gene_id`;无染色体/位置 |
| protein_class | 蛋白分类列表(含各来源) |
| evidence | `summary` + 按来源分项 |
| predicted_location | 预测定位(基于信号肽/跨膜预测) |
| tissue_protein | `summary`、`verification`、`tissues[].tissue/level/cell_types[].cell_type/level`(逐组织 IHC) |
| tissue_rna | `specificity`、`distribution`、`cluster`、`tissues[].tissue/ntpm`(共识数据集) |
| subcellular_detail | `summary`、`verification`、`image_url`、`locations[].location/status`(main/additional) |
| cell_type_rna | `specificity`、`distribution`、`cluster`、`cell_types[]` |

## 错误码

错误统一输出 `{"ok": false, "error": {"code", "message"}}`,退出码 2。

| 错误码 | 触发条件 |
| --- | --- |
| `file_not_found` | 输入文件不存在 / 未指定路径 |
| `invalid_json` | JSON 解析失败或读取异常 |
| `invalid_xml` | XML 解析失败 |
| `invalid_entry` | JSON 缺少 `Ensembl` 键或 XML 根非 `proteinAtlas` |
| `invalid_format` | 文件既非 JSON 也非 XML |
| `unknown_field` | `--fields` 含未知字段(message 列出全部可用字段) |
| `unsupported_format` | `--fields` 时指定非 json/md 格式 |
| `conflicting_args` | `--list-fields` 与 `--fields` 同时给出 |
