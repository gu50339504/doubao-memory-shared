---
id: p1_AQKQW6DqB7w
type: technical_experience
topic: 微信本地数据结构与归位方法（脱敏）
synced: 2026-12-18
sanitized: 2026-12-18
---

# 微信数据本地结构与处理经验（脱敏）

## 数据位置

- 微信 4.x 数据位于 Windows 的 `F:\xwechat_files\<微信账号目录>`（旧版 `F:\WeChat Files` 不是当前账号）。
- 桌面真实路径可能被系统搬家工具移到 `E:\360MoveData\Users\<用户名>\Desktop`。
- 文档：`msg\file\<YYYY-MM>\`。
- 聊天图片：`msg\attach\<会话hash>\<YYYY-MM>\Img\*.dat`，规模约 **2.4 万个文件 / 1.2 GB**。

## 图片加密事实

- 聊天图片为 AES 加密（文件头 `07 08 56 32 08 07 00 04 00 00`，V2 格式），单字节 XOR 尝试 256 种均无法还原 JPEG 头。
- **离线无法解密**：需要在微信客户端逐会话另存，或指定具体客户名单独处理。不要重复尝试破解。

## 归位打法

1. 文件名匹配全称 → 唯一字体简称兜底（需防易混主体）。
2. 读正文：PDF 用 `pymupdf`、docx 用 `python-docx`、xlsx 用 `openpyxl`、xls 用 `xlrd`；缺库时表格正文匹配会静默失败，必须先确认依赖安装。
3. 数电发票：按税号上一行取名称（过滤 20 位发票号等伪锚点）。
4. 银行回单取「户名：」、完税证明取「纳税人名称：」、委托划转协议取甲方。

## 在线客户清单写入

- 表格 token、sheet_id、数据行位置等定位信息见私有库。
- 表头在第 3 行，数据行 = 序号 + 3。
- 写格用 `lark-cli +cells-set` 的 `--cells` 逐格 `[{cell,value}]` 形态；新行格式用 `+range-copy --paste-type formats` 从上一行刷。
