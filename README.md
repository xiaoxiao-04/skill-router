# Skill Router · 中文技能选择助手

装了很多英文 Skill，却不知道该调用哪一个？用中文说清楚想完成的事，`$skill-router` 会从当前会话能看到的技能中挑出合适的候选，说明区别，并给出可复制的调用名。

这个仓库只提供选择助手。它不会下载别人的技能合集，也不需要先安装技能管理中心。

## 安装到 Codex

在 Codex 中发送下面这句话：

```text
请使用 skill-installer 从 GitHub 仓库 xiaoxiao-04/skill-router 安装 skills/skill-router 目录。已有同名技能时不要覆盖。
```

也可以直接[下载独立安装包](https://github.com/xiaoxiao-04/skill-router/releases/latest/download/skill-router.zip)，解压后把整个 `skill-router` 文件夹放进 `~/.codex/skills/`。如果配置过 `CODEX_HOME`，使用该目录下的 `skills/`。已有同名目录请先备份自己的修改。

安装后确认目录结构如下，重新打开 Codex 或新建会话，输入 `$skill-router` 检查是否可见。

```text
skills/
└── skill-router/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## 怎么使用

**只想知道选哪个**，可以这样问：

```text
$skill-router 我有一篇写完的毕业论文，想检查实验结果能不能支持结论。只推荐技能，不修改文件。
```

**希望选好之后直接做**，可以这样说：

```text
$skill-router 请从本次会话可用的技能中选一个，帮我润色下面的文字，保留原意和数字。
```

推荐结果取决于你自己的可用技能。没有匹配项时，助手会说明原因。中文名称用于表达需求，实际调用仍以客户端识别的英文标识为准。

## 和 Skill Shelf ZH 的区别

[Skill Shelf ZH](https://github.com/xiaoxiao-04/skill-shelf-zh) 负责扫描本地文件、翻译和展示技能。Skill Router 在对话中帮助选择技能，可以独立使用。如果已有管理中心的本地索引，助手可以用它辅助匹配中文名称。已安装管理中心附带的 `shelf-router` 时，直接点名 `$skill-router` 即可，无需同时调用两者。

这是供 AI 助手读取的指令，匹配由当前模型完成，没有常驻程序或独立 API。助手能见到的内容受客户端和模型的数据设置约束。反馈问题时请隐去真实文件路径、访问凭据和私人技能清单。

[查看技能指令](skills/skill-router/SKILL.md) · [提交反馈](https://github.com/xiaoxiao-04/skill-router/issues) · [MIT 许可](LICENSE)
