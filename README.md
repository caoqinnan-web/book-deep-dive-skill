# 书籍深度研读

把书名、目录或原文交给支持 Agent Skills 的 Agent（能自己动手执行任务的智能体），生成一份中文研读仪表盘。你可以先看全书在回答什么，再顺着章节和证据回到原书。

[安装与试用](#安装与试用) · [写入 Notion](#写入-notion)

## Skill 的由来和工作方式

这套 Skill 取材于莫提默·J. 艾德勒和查尔斯·范多伦的《如何阅读一本书》，把分析阅读的前八条规则变成可反复使用的研读流程。它先建立全书骨架，再追踪作者的术语、主张和推理，最后给出值得精读的章节和推荐顺序。[方法出处](https://andymatuschak.org/files/papers/Adler%2C%20van%20Doren%20-%201972%20-%20How%20to%20Read%20a%20Book.pdf#page=177)

```mermaid
flowchart LR
    A["书名、目录或原文"] --> B["核对版本与材料范围"]
    B --> C["规则 1–4<br/>分类、主旨、结构、问题"]
    C --> D["规则 5–8<br/>术语、命题、论证、解答"]
    D --> E["研读提纲与优先读序"]
```

有目录时，可以先定位章节与全书结构。有正文或节选时，Agent 会把关键判断尽量锚定到原书章节，按需画出结构图和论证图。材料有限时，研读提纲会标明已读范围和待核对条目。

## 安装与试用

在你平常用来读书的项目里，打开支持 Agent Skills 的 Agent，把下面这段连同链接粘贴到对话中。

```text
请从下面的公开 GitHub 链接安装「书籍深度研读」Skill。
把 book-deep-dive 完整文件夹放到当前项目的 Skill 目录，
保留 SKILL.md 和配套文件。装好后告诉我安装位置和调用方式。
https://github.com/caoqinnan-web/book-deep-dive-skill/tree/main/skills/book-deep-dive
```

如果 Agent 无法代为下载或写入项目，可以在仓库首页选择 **Code → Download ZIP**，解压后把 `skills/book-deep-dive` 整个文件夹复制到相应目录。安装后，在同一项目开启新会话。

| Agent | 项目内目录 | 本机个人目录 | 显式调用 |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$book-deep-dive` |
| [Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load) | `.claude/skills/` | `~/.claude/skills/` | `/book-deep-dive` |

其他支持 Agent Skills 的工具，可以按它的说明导入同一个目录。Codex 用户也可以用内置的 `$skill-installer` 处理上面的 GitHub 链接。

装好后，复制这条试用指令。也可以把书名换成你正在读的书，再附上目录或节选。

```text
请用「书籍深度研读」（book-deep-dive）研读艾德勒与范多伦的《如何阅读一本书》。
在当前对话给出一份简版提纲，保留分析阅读的 1–8 条，
注明实际读到的材料，并推荐先读哪些章节。
```

## 写入 Notion

你可以先在对话里试用。需要把结果存进自己的阅读库时，再让 Agent 写入 Notion。

1. 在 Agent 的连接器或插件中连接 Notion，并授权自己的工作区。若该工具支持自定义 MCP，也可按 Notion 官方指南接入。确认它对目标页面或数据库有相应的写入权限。[Notion 连接指南](https://developers.notion.com/guides/mcp/get-started-with-mcp)
2. 把目标页面或数据库的链接和书名一起交给 Agent。说明是新建研读页，还是更新已有研读页。
3. 打开 Agent 返回的 Notion 链接，检查标题、图表和来源。图表优先显示为 Mermaid 预览，预览不可用时可用可直接阅读的图或文字树。

```text
请用「书籍深度研读」（book-deep-dive）研读《书名》。
在我提供的 Notion 页面下新建一页，写入书目信息、分析阅读 1–8 条和推荐读序。
按材料选择结构图或论证图，标出实际读到的范围。完成后发我页面链接。
目标 Notion 页面：<粘贴你的页面链接>
```

下图是研读页的排版示意。规则 3 的全书结构图可用通栏展示，规则 7 有两条篇幅相近的论证链时可在桌面端并排展示。

```mermaid
flowchart TB
    H["书籍深度研读仪表盘｜书名"] --> M["版本、已读范围与先读建议"]
    M --> S["全书骨架｜规则 1–4<br/>通栏结构图 · 章节索引"]
    S --> I["内容诠释｜规则 5–8"]
    I --> L["论证链 A<br/>证据 → 推论 → 主张"]
    I --> R["论证链 B（按需）<br/>证据 → 推论 → 主张"]
    L --> T["问题与解答对照 · 推荐读序 · 来源"]
    R --> T
```

图标来自 Phosphor Icons，已重新配色。[图标来源](https://phosphoricons.com/) · [MIT 授权](skills/book-deep-dive/assets/PHOSPHOR-LICENSE.txt)
