---
name: ref-citation-manager
description: "Manage references and citations in a manuscript: place citations at the claim that needs support, renumber the in-text markers and reference list in sync after insert delete or reorder, merge duplicate entries with explicit criteria, convert between BibTeX RIS and GB/T 7714, and verify each entry against real metadata."
---

# 参考文献与引用管理 Skill

对一份稿件与文献库完成引用插入、编号更新、文献去重、格式转换与来源核验，交付可继续编辑的稿件与同步的文献表。本 Skill 只规定规则与方法，内容判断由模型完成。

## 四个硬性目标

1. 挂得对：引用插到真正需要来源支撑的那句话、那个位置，不整段末尾或图表注附近一挂了事。
2. 编得顺：插入、删除、调序之后，正文编号与文末列表同步更新，编号连续、交叉引用与上标样式一致。
3. 收得净：同一文献以中英文题名、预印本与正式版、不同数据库导出等形式重复出现时，合并成一条并说明依据。
4. 对得上：每条引用真实存在、元数据准确，正文论断与所引文献的主题与结论真的匹配。

## 执行闭环（必须完成）

1. 先盘点 /input 下稿件、文献库与目标规范，逐字读取本案例 output_contract；引用制式、格式、是否允许联网核验及输出字段以案例为最高优先级。原稿和原始文献库先复制到 /app/work，保留不可变基线。
2. 先交付完整修订稿与完整文献表，再填写合并和审计字段；不能只给几条修正示例。执行顺序固定为：建立引用出现清单、确定保留条目与合并关系、生成旧编号到新编号映射、一次性更新全文、最后复核。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind refs --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。它检查文献表、引用映射与重复 DOI；errors 必须修复并重跑，格式与语义仍须按目标规范逐条检查。
4. 逐一确认正文每个引用标记都有文献条目、每条被引用文献都在正文出现（任务允许未引用条目时除外），编号连续且交叉引用已同步。citation_map 中 match 只能按证据标 direct、partial、mismatch 或 unverifiable，不把题名相似当作支持论断。
5. 模板占位符与示例不得进入正式结果。网络不可用或原文未提供时如实标 unverifiable；只能部分完成时 status=partial，并列出未核验条目和未处理位置。

## 执行步骤

### 第 1 步 读输入与约束

读 /input/case.json（取 case_id、任务要求、output_contract、材料路径）与 /input/task.md。确认：稿件（底稿）、文献库（BibTeX/RIS/EndNote/CNKI 导出等）、目标引用规范（顺序编码制、著者—出版年制、脚注，如 GB/T 7714—2015 或指定 APA 版本）。以实际文件内容为准，不凭标签猜测。

### 第 2 步 引用插入与定位（挂得对）

识别稿件中需要来源支撑的论断句（数据、结论、方法、他人工作转述），把引用插到该句/该位置。规则：一句多引用逗号或分号并列；多句共用一个来源时在首个论断处引用并在后续用「同上」或重复编号；图表注与正文引用分开但同步。不把引用堆到段末当装饰。

### 第 3 步 编号更新与交叉引用（编得顺）

插入、删除、调序、合并章节后重排编号。正文标记、文末列表序号、图表注与附录引用同步更新，保持编号连续、上标样式与格式统一。交叉引用（见第 N 条）指向更新后的序号。

### 第 4 步 文献去重与归并（收得净）

检测同一文献的重复形态：中英文题名、预印本与正式版、期刊与会议版本、不同数据库导出字段差异。合并判据：同 DOI、同作者年份标题归一化后一致、同预印本编号等强标识才合并；同名作者的不同文献、不同版本有实质差异时不合并。每条合并写 merge_reason 与证据。

### 第 5 步 格式转换与字段补齐（对得上）

在 BibTeX、RIS、EndNote、CNKI 导出与目标规范之间转换，保留 DOI、卷期页、文献类型标识、作者、标题、年份等关键字段，处理中英文混排与标点差异。字段缺失时如实标 missing，不补造。

### 第 6 步 来源核验与一致性检查（对得上）

通过 DOI、数据库检索或原文比对核验条目真实性，检出编造条目与元数据错配。逐句判定正文论断与所引文献是否对应（主题与结论匹配），证据不足或无法核验的句子标 [[待核]]，不把「可能相关」当「已证实支持」。

### 第 7 步 输出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success 或 partial 或 failed 及原因）。
- output_contract：把 /input/case.json 的 output_contract 中每个字段原样复制并填写。
- manuscript：整理后的稿件（可编辑，正文标记与文献表已同步）。
- references：文献表（编号连续、字段齐全）。
- merges：去重合并记录（含 merge_reason 与证据）。
- citation_map：每条引用与正文论断的对应关系（citation、claim、position、match）。
- issues：核验发现的问题（编造条目、元数据错配、论断不匹配、字段缺失）。
- sources、uncertainty、change_log。

## 自检清单

核对：每条引用是否插到真正需要支撑的论断句；插入删除调序后正文编号与文末列表是否同步连续；重复文献是否合并且写清依据、无误合并；每条引用是否真实存在且元数据准确；正文论断与所引文献是否匹配；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

文献库字段缺失：标 missing 不补造。DOI 解析失败：标 [[待核]] 并说明。条目歧义：保留候选并标 [[歧义]]，不擅自合并。编号冲突：按出现顺序重排并在 change_log 记录。稿件格式不支持：标 failed 或 partial 并说明。文件损坏：标 failed。同名作者不同文献：独立成条，不合并。无法核验的引用：如实标 [[待核]]，不当作已核实。

## 资源

templates/ref-schema.json（字段字典、格式映射、去重判据示例）、scripts/audit.py（文献表与引用映射审计）、README.md。核心整理按本文规则完成。
