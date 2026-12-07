# 「图案」概念在中国现代设计中的流变（1902—2025）专题知识库

本仓库为《设计史论知识库建设报告》的配套成果，包含可机读的知识库数据、可复现的构建脚本、知识图谱与统计图表，以及完整报告。

## 一键重建

```bash
pip install matplotlib networkx
python scripts/build_kb.py
```

脚本会重新生成 `data/` 下四张 CSV 与 `stats.json`，以及 `figures/` 下的 PNG/SVG 图表。

## 数据规模

- 文献来源 57 条（一手 20、二手 16、史料 8、图像著录 7、数据库 5、工具书 1）
- 实体 120 个（概念 30、人物 30、关键文献 32、机构制度 16、事件时期 12）
- 知识元 120 条（高置信 100、二次复核 17、待核 3）
- 关系 272 条（实体—实体 120、实体—来源 152）

## 文件说明

| 路径 | 内容 |
|---|---|
| `report/设计史论知识库建设报告.md` | 四模块建设报告 |
| `data/sources.csv` | 来源题录、类型、URL 与纳入说明 |
| `data/entities.csv` | 实体表，含别名、属性 JSON、来源 |
| `data/knowledge_elements.csv` | 原子命题表，含置信度与核验状态 |
| `data/relations.csv` | 实体—实体与实体—来源关系 |
| `data/stats.json` | 全部统计口径 |
| `figures/fig1_sources_by_type.*` | 图1 来源类型分布 |
| `figures/fig2_timeline.*` | 图2 知识元年代分布 |
| `figures/fig3_core_graph.*` | 图3 核心关联子图 |
| `scripts/build_kb.py` | 数据、统计与图表的唯一生成源 |

## 使用建议

纸面报告可插入图 3、图 1、图 2 中的 2—3 张高清截图；SVG 版本可无损放大。任何统计数字请以 `data/stats.json` 为准。

## 最终产物

- [设计史论知识库建设报告.md](设计史论知识库建设报告.md)（四模块报告，含 3 张图谱）
