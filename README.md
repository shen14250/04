# 参考文献与引用管理 Skill（ref-citation-manager）

对稿件与文献库完成引用插入、编号更新、去重、格式转换与来源核验。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 挂得对 | 引用插到需要支撑的论断句，一句多引/多句一引有明确规则 |
| 编得顺 | 插入删除调序后正文标记与文末列表双向同步、编号连续 |
| 收得净 | 同 DOI/同 arXiv/题名归一化一致才合并，写清依据，避免误合并 |
| 对得上 | 逐条核验条目真实性、元数据与论断匹配，编造/错配标 [[待核]] |

## 目录

```
SKILL.md                  Skill 本体（规则、工作流、异常处理）
templates/ref-schema.json 字段字典、引用制式词表、去重判据、示例
README.md                 本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md、稿件底稿与文献库（BibTeX/RIS/EndNote/CNKI）。
2. 引用定位（论断句级）。
3. 编号更新与交叉引用同步。
4. 文献去重归并（写 merge_reason）。
5. 格式转换与字段补齐（GB/T 7714 / APA）。
6. 来源核验（DOI/元数据/论断匹配）。
7. 写 /app/output/result.json（manuscript + references + merges + citation_map + issues）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind refs --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。修复全部 errors 后重跑；再检查正文标记、文末条目和交叉引用是否同步。

## 限制

- 字段缺失标 missing 不补造；无法核验标 [[待核]] 不当作已核实。
- 同名作者不同文献、不同版本有实质差异时不合并。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
