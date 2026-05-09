# ChatCondenser — DeepSeek 对话 → Obsidian 知识网络

将 DeepSeek 多轮学习对话转化为 **Obsidian 知识网络**：生成 MOC 主笔记 + 概念子笔记，并通过 `[[双链]]` 实现双向导航。

## 安装

```bash
# 项目级（仅当前项目可用）
cp -r chatcondenser/ your-project/.opencode/skills/chatcondenser/

# 全局级（所有项目可用）
cp -r chatcondenser/ ~/.config/opencode/skills/chatcondenser/
```

## 依赖

| 依赖 | 说明 |
|------|------|
| `pdf` skill | 仅在输入为 PDF 格式时使用（截图/导出 PDF） |
| `xelatex` (TeX Live) | **可选** — 仅在用户明确要求 PDF 导出时需要 |

## 配置

安装后，编辑 `SKILL.md` 的 YAML frontmatter 中的 `metadata` 字段：

```yaml
metadata:
  vaultPath: /path/to/your/obsidian/vault   # ← 必改：你的 Obsidian vault 根目录
  targetFolder: Chat-Notes                   # 笔记存放子目录（可自定义）
  autoCreateStubs: true                      # 是否自动创建缺失的概念笔记
```

## 输入格式

- **首选**：DeepSeek 分享链接（`https://chat.deepseek.com/share/...`）
- **备选**：DeepSeek 导出的 `.md` 文件路径（如果链接无法访问）
- **兜底**：粘贴的对话文本

### 对话内容必须满足

- 有明确的学习主题（医学、生物、数学、编程等）
- 包含实质性问答（非纯寒暄）
- 最好有纠错/追问链条（教学价值更高）

## 输出

```
{vaultPath}/{targetFolder}/
├── Chat-<Topic>.md          # MOC 主笔记（目录 + 全文 + [[双链]]）
├── <概念A>.md                # 概念子笔记（含 frontmatter + 回链）
├── <概念B>.md                # 概念子笔记
└── ...
```

每份笔记均包含：
- YAML frontmatter（`tags`、`created`、`source`）
- Obsidian `[[wikilinks]]` 双向链接
- `> [!note]` / `> [!warning]` 等 callout 格式

## 触发方式

| 触发短语 | 场景 |
|---------|------|
| 把这个 DeepSeek 对话整理成复习提纲 | 分享链接 + 整理 |
| 用 chatcondenser 处理这个对话 | 明确指定 skill |
| 把和 DeepSeek 的对话变成 Obsidian 笔记 | 粘贴文本 + 目标格式 |
| Chat link + "提炼知识点" / "做成笔记" | 链接 + 自然语言 |

## 核心特性

### 1. 对话噪声清除
自动识别并丢弃寒暄、纯确认、AI 客套话（如"这是一个好问题"），只保留实质性知识。

### 2. 纠错链处理
当用户纠正 AI 的错误回答时，自动：
- 用最终修正版作为权威答案
- 将原始错误保留为 `> [!warning] 常见误区`

### 3. 主题聚类 + 大纲重组
打散 Q&A 格式，按知识逻辑重新编排章节（基础→进阶→交叉对比）。

### 4. Wikilink 生成
- 识别对话中的关键概念
- 若 vault 中已存在同名笔记 → 直接 `[[链接]]`
- 若不存在 → 自动创建带 frontmatter 的 stub 笔记
- 所有笔记双向链接

## 工作流程

```
获取对话 → 回合分类 → 噪声清除 → 主题聚类 → 纠错链处理 →
Wikilink 生成 → 大纲重组 → 验证 → 写入 Obsidian Vault
```

## 与 Obsidian 的最佳配合

- 笔记使用 `#` 层级标题（兼容 Obsidian 大纲面板）
- YAML frontmatter 的 `tags` 字段可用于 Graph View
- 所有链接为 `[[双括号]]` 格式（兼容 Obsidian 双向链接）
- Callout 使用 Obsidian 原生语法（`> [!note]`）
- 生成后直接在 Obsidian 中打开，Graph View 可见知识网络

## License

MIT
