# Your Desired Future · 全书 Skill

一个基于 Henry Cloud《Your Desired Future》的 Agent Skill。用 20 张能力卡处理个人目标和团队项目中的具体卡点。

| 你遇到的情况 | 从这里开始 |
| --- | --- |
| 已经做了很多，还是看不出卡在哪里 | [五要素诊断](references/capabilities/five-element-diagnostic.md) |
| 目标明确了，任务、责任或依赖还没排清 | [执行计划](references/capabilities/project-plan.md) |
| 活动已经做完，结果还是没有达到预期 | [执行与路径诊断](references/capabilities/implementation-diagnosis.md) |
| 想约好什么算完成、何时检查和怎样互相支持 | [六步问责约定](references/capabilities/accountability-agreement.md) |
| 同样的问题一直需要临时收拾 | [修复反复偏差](references/capabilities/recurrence-repair.md) |

## 安装与调用

在 Codex 的用户级技能目录中安装：

```sh
git clone https://github.com/helenchen0703-blip/your-desired-future.git ~/.codex/skills/your-desired-future
```

也可以将整个 `your-desired-future` 文件夹放进支持 Agent Skills 的宿主技能目录。入口和 `references/` 应保留原有目录结构。

在对话中试一条贴近你正在做的事：

```text
用 $your-desired-future 帮我诊断这个项目卡在哪一环。
已知情况是……，希望到……时实现……
请给我五栏现况、待查信息，以及本周最先做的一步。
```

```text
用 $your-desired-future 检查为什么活动量已达标，但结果没有达到预期。
我会提供原计划、实际完成量、观察时点和结果。
```

## 来源与索引

方法来自 Henry Cloud 的 *Your Desired Future: The 5 Essential Steps That Take You Where You Want to Go*（2026）。能力卡标注了所用电子版的 PDF 页序，并区分书中例子和合成演练。案例用于理解做法，实际判断要结合现场事实和复查结果。

[Skill 入口](SKILL.md) · [20 张能力卡索引](references/capability-index.md) · [全书概览](references/overview.md) · [术语表](references/glossary.md)

只学习或应用第 5 章时，可以使用[第 5 章战略 Skill](https://github.com/helenchen0703-blip/your-desired-future-strategy)。
