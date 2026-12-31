# jtbd-manual-skills

配合《JTBD 实战手册》做的一套 JTBD 实战 skill，共 20 件，覆盖公众号连载「心法记」第 01–21 篇，已全部放开。

01 是总入口，第 21 篇是总装篇（不新增关卡，配一件报告成稿 skill）；其余每件 skill 各对应手册里的一个关卡（关卡 6 拆成上下两件）。文章讲“为什么这么做、现场长什么样”，skill 装“每一步怎么做、做到什么算合格、怎么自检”。两者配套用，单用也可以——每个 skill 都写了触发条件和边界，不缺上下文，也不需要其他任何 skill 配合。

## 现在有哪些

已放开 20 件，覆盖连载第 01–21 篇（手册关卡 0–16，第 21 篇为总装）：

| 目录 | 对应篇目 | 关卡 | skill | 干什么用 |
|------|---------|------|-------|---------|
| `01-jtbd-manual` | 01 序言 | 总入口 | jtbd-manual | JTBD 全流程路由：判断任务该走哪一关 |
| `02-jtbd-boundary-check` | 02 | 关卡 0 | jtbd-boundary-check | 五问自检：这个问题该不该用 JTBD |
| `03-04-jtbd-hypothesis-decompose` | 03、04 | 关卡 1 | jtbd-hypothesis-decompose | 把业务方一句话拆成 6 个可证伪假设 |
| `05-jtbd-sampling-design` | 05 | 关卡 2 | jtbd-sampling-design | 访谁、访多少、怎么招、翻车了怎么补 |
| `06-jtbd-interview-guide` | 06 | 关卡 3 | jtbd-interview-guide | Switch/ODI/Churn 三型访谈提纲生成 |
| `07-jtbd-interview-execution` | 07 | 关卡 4 | jtbd-interview-execution | 六信号识别、四类跑偏补救、十分钟复盘 |
| `08-jtbd-transcript-refine` | 08 | 关卡 5 | jtbd-transcript-refine | 转写纠错、关键原话评分与筛选 |
| `09-jtbd-scene-extract` | 09 | 关卡 6 上 | jtbd-scene-extract | 访谈转成 27 列主表，再补 8 列富化为 35 列场景库，附格式校验器 |
| `10b-scenario-library` | 10 | 关卡 6 下 | scenario-library | 35 列场景库生成深度分析 HTML：分层、四力、田字格、创新信号 |
| `11-jtbd-hierarchy-cluster` | 11 | 关卡 7 | jtbd-hierarchy-cluster | L1/L2 分层、三健康度硬指标、命名两道闸 |
| `12-jtbd-forces-analysis` | 12 | 关卡 8 | jtbd-forces-analysis | 四力聚合与加权、田字格四象限、起步资源配比 |
| `13-jtbd-insight-quality` | 13 | 关卡 9 | jtbd-insight-quality | 四种废话识别、五层 So What、总-分-总结构与代价校验 |
| `14-jtbd-innovation-signal` | 14 | 关卡 10 | jtbd-innovation-signal | 五种创新信号聚合、S/A/B/C 分级、与优先级田字格交叉校验 |
| `15-jtbd-compensation-productize` | 15 | 关卡 11 | jtbd-compensation-productize | 补偿行为三条产品化路径、四种陷阱、从补偿到产品六步法 |
| `16-jtbd-ost-loop` | 16 | 关卡 12 | jtbd-ost-loop | 机会陈述四要素、方案分岔、四种验证形态与判断依据 |
| `17-jtbd-insight-adoption` | 17 | 关卡 13 | jtbd-insight-adoption | 三类隐形障碍、KPI 换账、沉没成本往上叠、面子换环境、三条落地路径与四行卡 |
| `18-jtbd-constraint-dialog` | 18 | 关卡 14 | jtbd-constraint-dialog | 战略/供给/人情三类约束、动作方归因、左墙右墙与三种报告写法 |
| `19-jtbd-ai-forge` | 19 | 关卡 15 | jtbd-ai-forge | 能否交给 AI 的三问、先试模型、四档分工、prompt 五段与幻觉复核 |
| `20-jtbd-pitfall-library` | 20 | 关卡 16 | jtbd-pitfall-library | 24 个坑按症状定位、五类检查工具、健康度扫描与 AI 扫描复核 |
| `21-jtbd-report-build` | 21 | 总装 | jtbd-report-build | 报告契约五问、零件与缺口清点、七部分装配、五项复核、节点确认与无人值守两种跑法 |

第 13–16 篇连起来，是“把结论变成机会、再把机会变成可验证实验”的一段：洞察先过质量关，再从场景里识别创新信号、判断补偿行为怎么产品化，最后落成有成功线和失败线的实验。

第 17–20 篇连起来，是把研究结论推到落地的一段：先穿过部门 KPI、沉没成本和人的面子，再分清战略、供给、人情三类约束，给 AI 分工，最后用 24 个坑做项目体检。

第 21 篇是把前面各步的产物装成一份报告：先定报告契约，清点零件与缺口，再按七部分装配，五项复核逐条过，最后准备交付与回看。报告成稿这套工序从总入口里拆出来，单独成件。

至此 20 件全部放开；篇目、关卡与 skill 的对应表见 [docs/skill-手册对应表.md](docs/skill-手册对应表.md)。

## 怎么用

每个 skill 是一个独立目录，核心是 `SKILL.md`（字段定义、评分标准、自检清单、prompt 骨架）。支持 skill 机制的 AI Agent 把整个目录放进它的 skills 目录即可被自动唤起；不支持的话，直接把 `SKILL.md` 粘进任何长上下文对话当工作手册用，效果一样。

**安装时去掉目录名的篇号前缀**（含 `03-04-`、`10b-` 这类写法），让目录名与 `SKILL.md` 里的 `name` 一致：

```bash
# 例：在仓库根目录安装 05 号 skill（目标路径换成你 Agent 的 skills 目录）
cp -R skills/05-jtbd-sampling-design /path/to/skills/jtbd-sampling-design
```

目录名带编号是为了跟连载篇目一一对应，方便查找；`name` 保持原名是因为 Agent 按它识别和调用。

部分 skill 随包附带 `references/`、校验脚本或理论字典（如 09 的 `validate.py` 与字段规范、10 的两份理论字典、21 的报告模板与图表版式），用法写在各自的 `SKILL.md` 或 `README.md` 里。

## 版本与打磨

每个 skill 头部有版本号，新增放开与修订记在 [CHANGELOG.md](CHANGELOG.md)。

这套 skill 来自真实项目的实战拆解，不是实验室产物。它会在连载反馈里持续打磨：某个评分标准在实践中被证伪、某条自检清单漏了场景，都会修订换版。如果你在使用过程中发现“按它做但结果不对”的地方，欢迎开 issue 说清当时的输入和预期——每一条具体反馈都是下一轮修订的弹药。

## 许可

MIT，见 [LICENSE](LICENSE)。
