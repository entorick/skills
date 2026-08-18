---
name: obsidian-local
description: 把知识、笔记、凭证保存/归档到本地 Obsidian Vault，遵循 vault 根目录 CLAUDE.md 的归属判定与笔记规范。当用户要求"保存到 Obsidian/知识库/笔记/vault"、"记录/归档知识"或整理笔记时使用。
agent_created: true
---

# obsidian-local — 保存知识到本地 Obsidian Vault

把用户提供的知识/内容写入本地 Obsidian Vault，并遵循该 vault 的规范。本 skill 不写死 vault 路径与目录结构——二者分别在配置文件和 vault 的约定文件中维护。

## 使用时机

- 用户说「保存到 Obsidian / 知识库 / 笔记 / vault」「记录下来」「归档这条知识」
- 用户给出一段知识、链接、凭证，要求落到 vault
- 需要新建或整理笔记时

## 执行流程

### 1. 定位 vault

读取配置文件 `~/.config/obsidian-local/config.json`（`~` 为用户主目录）：

- macOS / Linux：`~/.config/obsidian-local/config.json`
- Windows：`C:\Users\<用户名>\.config\obsidian-local\config.json`

格式：

```json
{ "vault_path": "<vault 的绝对路径>" }
```

- 文件存在且 `vault_path` 指向有效目录 → 直接使用。
- 文件不存在或路径无效 → 询问用户 vault 的绝对路径，创建目录、写入配置文件，再继续。

### 2. 读取 vault 的约定文件

读 `<vault_path>/CLAUDE.md`，从中获取：

- 新内容的归属判定规则（什么内容放哪个目录）
- 笔记规范（命名、格式、内部链接、标签、附件位置等）
- 索引维护机制（若 vault 定义了 `-索引.md` / `_index.md`）

归属与规范一律以该文件为准，不要照搬本 skill 中的旧示例。

### 3. 判定归属并写笔记

- 按 CLAUDE.md 的归属规则，把内容归到正确目录。
- 写 Markdown 笔记，遵循 CLAUDE.md 的笔记规范（中文文件名、`[[双链]]`、`#标签`、附件放同级 assets 等）。

### 4. 更新索引

若 vault 约定文件定义了索引机制，新建笔记后同步更新对应索引条目。

## 边界

- 账号/凭证等敏感内容写入时标注「敏感信息」，注意保密。
- 不修改 vault 的 `.obsidian/` 配置目录。
- 不执行任何 git 命令。
- 落地前先讲清「保存位置 + 文件名」，一次性写入，不要反复询问。
