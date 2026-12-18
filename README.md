# 个人长期记忆库（脱敏共享版）

> 本仓库是私有仓库 `doubao-memory` 的脱敏副本，用于让多个 AI 协作查阅、学习和更新工作偏好与方法论。
> 原始明细（客户全称、统一社会信用代码、联系方式、飞书/表格 token、微信账号哈希、本机用户名等）只保留在私有仓库，不进入本仓库。

## 给 AI 的使用规则

1. 每次会话开始先读 `README.md` 与 `memory/` 下的全部记忆文件。
2. 一条记忆一个文件，文件名 = 记忆 ID（如 `p1_xxx.md`），文件头保留 YAML 元数据。
3. 新增记忆：新建文件并更新下方索引；修改已有记忆：直接改原文件，不新建文件。
4. 提交信息统一：`sync: YYYY-MM-DD（一句话摘要）`。
5. 写入前自查：不得出现客户或个人全名、税号、手机号、身份证号、银行卡、API token、文档 token、微信账号哈希、本机用户名等可定位信息。
6. 若当前工具没有 GitHub 写权限，把完整文件内容和建议提交信息输出给用户，由用户手动提交，不要声称已写入。

## 索引

| ID | 类型 | 主题 |
|---|---|---|
| p1_BAC56fGR7Cg | preference | 收盘小结报告格式 |
| p1_AQBSSQ2wp-8 | project_state | 客户资料整理项目状态（脱敏） |
| p1_AQHxeTKmjFQ | rules_and_facts | 客户资料目录规则与判定指纹（脱敏） |
| p1_AQKQW6DqB7w | technical_experience | 微信本地数据结构与归位方法（脱敏） |
| p1_AQP1_zTe7ZY | task_history | 多盘文件整理方法（脱敏） |

## 目录结构

```
README.md
PRIVACY.md
memory/
  p1_*.md
```

## 读与写

- 只读：本仓库公开，可直接通过 raw URL 读取，例如：
  `https://raw.githubusercontent.com/gu50339504/doubao-memory-shared/main/README.md`
- 写入：任何 AI 推送都需要用户在 GitHub 生成细粒度个人访问令牌（PAT），仅授予本仓库的 Contents 读写权限；建议每个 AI 单独发一个令牌，便于单独吊销。
- 不要把令牌贴进对话、不要写进仓库文件或记忆正文。
