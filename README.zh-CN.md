# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

**编码智能体接到大任务时，总是冲向眼前的第一件事。** 让它“把应用上线”或“把 wiki 从 Notion 迁走”，它会在还没人说清什么算完成、哪些部分真正必要、先做什么之前就开始写代码。这个技能让它停下来，*和你一起*制定计划：一个顶层目标、它下面的各级目标，以及一串按顺序排列、可以核对的里程碑。

---

## 实际效果

你说：*“我想做一个习惯打卡应用，并上架 Play 商店。”*

智能体不会开始写代码。它先读仓库，判断目标很清楚，然后给出一份草稿：

```
顶层目标：习惯应用在 Play 商店上线 — 完成信号：任何人都能通过商店链接获取

- 为此需要：1. 用户能完整记录一个习惯
    - 为此需要：1.1 创建习惯并打卡      （推测：只存本地）
    - 为此需要：1.2 查看最近 7 天的连续记录
- 为此需要：2. 构建通过 Play 商店审核
    - 为此需要：2.1 公开 URL 上有隐私政策页面
    - 为此需要：2.2 已签名的发布版构建上传到内部测试

里程碑（按顺序）：
- [ ] M1. 创建并打卡一个习惯 — 完成条件：流程在模拟器上跑通
- [ ] M2. ...
```

然后它只问自己推测的部分：*“首个版本只存本地可以吗，还是需要同步？”* 你回答后树会随之调整，在你说开始之前什么都不会做。

目标模糊时（*“我们得在新手引导上做点什么”*），它会先提问而不是先出草稿。有两三个合理方向时，它会把它们作为选项列出，并附上推荐。

## 如何决定哪些内容进入树

智能体从两个方向检查每个目标，并告诉你当前用的是哪种检查：

1. **自上而下，“为此需要”：** 要达到父目标，*必须*有这一项吗？如果不是，就移到“以后”。这个检查来自 Goldratt 约束理论（Theory of Constraints）中的中间目标图（Intermediate Objectives map），由 H. William Dettmer 整理。
2. **自下而上，“所以”：** 如果所有子目标都完成了，父目标真的完成了吗？有缺口就说明少了一个目标。
3. **谁：** 当目标依赖于人（用户、团队、审批人）改变做法时，它会先问这些人，再谈功能。这来自 Gojko Adzic 的影响地图（Impact Mapping）。

每个目标保持 3–5 个子目标，最多三层。最底层的每个目标都会变成一个里程碑，并附上一个可以实际运行的检查（命令、测试、截图、线上 URL），而不只是“已实现”。里程碑一开始都是未勾选状态，只有拿到证据才会勾上。Anthropic 关于长时间运行智能体的文章也发现，这种做法能防止智能体过早宣布完成。

结果会以 `goal-tree.md` 保存在你的其他规划文档旁边，下一次会话会从第一个未完成的里程碑接着做。

## 什么时候触发

当请求指向一个需要多次会话、或三个以上有先后顺序的交付物的**结果**时，智能体会主动使用它，例如上线、迁移、替换系统或做一个新产品。你询问目标、里程碑、路线图或“从哪里开始”时也会触发。韩语表达（목표、마일스톤、로드맵、어디서부터）同样会触发。

对于一行改动、修 bug，或规格已经定好的工作，它不会插手。

## 参考资料

- H. William Dettmer，*The Logical Thinking Process*：中间目标（IO）图，一种基于“要有 A，就必须有 B”搭建的目标树。另见 [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints))。
- Gojko Adzic，[*Impact Mapping*](https://www.impactmapping.org/)：把目标和需要改变行为的人联系起来。
- Anthropic，[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)：一份所有条目都从“未通过”开始的完整任务清单，一次处理一项，只有真正验证后才勾选。
- Matt Pocock 的 [`grilling`](https://github.com/mattpocock/skills) 技能：给每个问题编号，并在下面附上推荐答案的提问轮次。

## 参与贡献

欢迎提交 issue 和 PR，尤其欢迎这样的请求示例：智能体本该使用这个技能却没用（或者不该用却用了）。

## 支持

如果这个技能帮你节省了时间，可以[请我喝杯咖啡](https://ko-fi.com/riversound)。谢谢！

## 许可证

MIT，见 [`LICENSE`](./LICENSE)。
