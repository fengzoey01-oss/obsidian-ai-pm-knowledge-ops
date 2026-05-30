# obsidian-ai-pm-knowledge-ops

一个服务于 AI 产品经理知识工作流的 Obsidian skill。

它不是通用 PKM 模板，而是围绕这类真实场景设计的：

- AI 产品经理求职
- NotebookLM 内容沉淀
- 飞书访谈与资料总结
- Web Clipper 收件箱处理
- 从原始材料到原子笔记、再到输出文档

## 它解决什么问题

很多知识库不是没内容，而是流程断裂：

- 收藏很多，但没有沉淀
- 收件箱很多，但没有归位
- NotebookLM 有内容，但不知道哪些值得写进 Obsidian
- 飞书访谈做完了，但没有变成结构化结论

这个 skill 的作用，就是把这些动作接起来。

## 最短用法

```text
用 $obsidian-ai-pm-knowledge-ops 把这批材料沉淀进我的 Obsidian
```

也可以这样说：

```text
用 $obsidian-ai-pm-knowledge-ops 整理这次访谈总结
用 $obsidian-ai-pm-knowledge-ops 帮我筛一遍哪些内容值得写成原子笔记
```

## 设计特点

- 中文目录结构优先
- 收件箱优先，不跳过 intake 层
- 先筛选，再沉淀
- 先映射、后迁移，避免知识库大搬家

## 仓库结构

```text
.
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 安装方式

复制到你的 Codex skills 目录：

```text
~/.codex/skills/obsidian-ai-pm-knowledge-ops
```

然后重启 Codex。
