# Skill Router ｜ 中文技能选择助手

**我想把一段营销文案改短一点。该选「文案校对」，还是「营销文案」？**

两个名字都看得懂，轮到自己用，还是会犹豫。装好 Skill Router 后，直接用中文告诉它你想做什么。它会从当前对话能用的技能里帮你挑，解释原因，并给出可以复制的调用命令。

[下载独立安装包](https://github.com/xiaoxiao-04/skill-router/releases/latest/download/skill-router.zip) · [安装到 Codex](#安装到-codex) · [查看技能指令](skills/skill-router/SKILL.md)

## 同一个需求，用之前和用之后

![选择技能前后对比。以前自己翻列表，现在说明已有初稿和改稿要求，助手推荐文案校对并说明理由。](docs/before-after.png)

关键在于**手里有没有初稿**。

- 已经写好一版，只想删掉重复的话，保留数字和原意，适合用「文案校对」`$copy-editing`。
- 只有一张功能表，需要从头写产品介绍，适合用「营销文案」`$copywriting`。

这是一个选择示例。你无需安装这两个写作技能才能用 Router。它只推荐当前对话里可用的技能，找不到合适的会直接告诉你。

## 安装到 Codex

最简单的办法是把下面这句话复制到 Codex 里发送。

```text
请使用 skill-installer 从 GitHub 仓库 xiaoxiao-04/skill-router 安装 skills/skill-router 目录。已有同名技能时不要覆盖。
```

安装完成后重新打开 Codex 或新建会话，输入 `$skill-router` 看看能否选到它。

<details>
<summary>想自己下载安装？展开查看文件放在哪里</summary>

也可以直接[下载独立安装包](https://github.com/xiaoxiao-04/skill-router/releases/latest/download/skill-router.zip)，解压后把整个 `skill-router` 文件夹放进 `~/.codex/skills/`。如果配置过 `CODEX_HOME`，使用该目录下的 `skills/`。已有同名目录请先备份自己的修改。

安装后确认目录结构如下，重新打开 Codex 或新建会话，输入 `$skill-router` 检查是否可见。

```text
skills/
└── skill-router/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

</details>

## 第一次用，直接复制这两种问法

**只想知道选哪个**，可以先让它推荐，不动原稿。

```text
$skill-router 我写了一段产品介绍，想改短一点，但价格和人数必须保留。
我现在能用的技能里，哪个最合适？请说明原因，给我调用命令，先别改稿。
```

**希望选完直接做**，就把材料和要求一起发过去。

```text
$skill-router 请选一个合适的技能，把下面这段话改短。保留三项功能、价格和人数上限。

这款库存软件是为小型工厂设计的，主要帮助小型工厂管理采购入库、销售出库和日常库存查询。基础版的价格为每月 99 元，最多可供 5 人使用。
```

改完可以是这样：

> 小型工厂用它管理采购入库、销售出库，随时查库存。基础版每月 99 元，最多 5 人使用。

Router 负责挑选技能。上面是改稿示例，具体措辞取决于你使用的模型和技能。

## 要一起装中文技能管理中心吗？

不用。只想问“我这件事用哪个技能”，装 Skill Router 就够了。

想看自己装过哪些技能、翻译英文介绍、搜索和收藏，再装 [Skill Shelf ZH 中文技能管理中心](https://github.com/xiaoxiao-04/skill-shelf-zh)。如果已有它生成的索引，Router 可以参考中文名称，最终仍以当前会话为准。管理中心自带的 `$shelf-router` 和这里的 `$skill-router` 选一个用即可。

<details>
<summary>它能看到哪些信息？</summary>

这是供 AI 助手读取的指令，匹配由当前模型完成，没有常驻程序或独立 API。助手能见到的内容受客户端和模型的数据设置约束。反馈问题时请隐去真实文件路径、访问凭据和私人技能清单。

</details>

[提交反馈](https://github.com/xiaoxiao-04/skill-router/issues) · [MIT 许可](LICENSE)
