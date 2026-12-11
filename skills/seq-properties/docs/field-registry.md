# seq-properties 字段注册表

`seq_panorama.py` 输出的 `panorama` 字段(localCIDER `SequenceParameters`):

| 字段 | 类型 | 来源方法 | 说明 |
|---|---|---|---|
| length | int | `get_length()` | 序列长度 |
| molecular_weight | float | `get_molecular_weight()` | 分子量(Da) |
| isoelectric_point | float | `get_isoelectric_point()` | 等电点 |
| fcr | float | `get_FCR()` | 带电残基(D/E/K/R)占比,0-1 |
| ncpr | float | `get_NCPR()` | 净电荷/长度 |
| kappa | float 或 null | `get_kappa()` | 电荷混合模式,0=较均匀混合,1=更分块；不适用哨兵值转 null |
| kappa_note | str 或 null | 哨兵值检查 | 不适用原因 |
| scd | float | `get_SCD()` | 序列电荷装饰 |
| omega | float | `get_Omega()` | 序列构型模式 |
| mean_net_charge | float | `get_mean_net_charge()` | 平均净电荷 |
| uversky_hydropathy | float | `get_uversky_hydropathy()` | 归一化 KD 疏水性均值 |
| aromatic_fraction | float | F+W+Y 占比(`get_amino_acid_fractions`) | 芳香残基占比 |
| fraction_positive | float | `get_fraction_positive()` | 正电残基(K/R)占比 |
| fraction_negative | float | `get_fraction_negative()` | 负电残基(D/E)占比 |
| fraction_disorder_promoting | float | `get_fraction_disorder_promoting()` | 促无序残基占比 |
| fraction_expanding | float | `get_fraction_expanding()` | 促扩展残基占比 |
| das_pappu_region | int | `get_phasePlotRegion()` | Das-Pappu 密度图分区(1-5) |
| das_pappu_label | str | 内置映射 | 分区标签 |
| profiles.{hydropathy,ncpr,sigma} | list[float] | `get_linear_*`（仅 `--profiles`） | 完整窗口的实际数值，按 `profile_positions` 对齐 |
| profile_positions | list[int] | `get_linear_*` 的位置行 | 完整窗口的中心，输入序列 1-based 坐标 |
| profile_window_length | int | `get_linear_*` 的窗口参数 | 窗口长度 5 aa |
| profile_status | str | 窗口资格与执行状态 | `completed` 或 `sequence_shorter_than_window`，后者的 `profiles` 为空 |

Das-Pappu 分区:1 弱多两性/多电解质;2 中间(Janus);3 强多两性;4 强聚阴离子;5 强聚阳离子。

## 环境与执行

- 使用正常安装 localCIDER 的共享 Python env，不绑定 PhaSePred 或 pixi。
- 执行：`<env>/bin/python <skill-dir>/scripts/seq_panorama.py --input proteins.fasta --format json`。
- 离线,无网络请求。
