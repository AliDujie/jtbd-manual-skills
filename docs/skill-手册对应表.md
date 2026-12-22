# skill ↔ 手册关卡 ↔ 连载篇目 对应表

《JTBD 实战手册》共 17 个关卡（0–16），公众号连载按关卡拆篇，每篇配一件 skill（03、04 两篇共用；关卡 6 拆成上下两件）。第 21 篇是把各关产物装成报告的总装篇，不新增关卡，另配一件报告成稿 skill。全套 20 件。

## 总表

| 篇目 | 连载标题 | 手册关卡 | skill | 状态 |
|------|---------|---------|-------|------|
| 01 | 我为什么写这个 JTBD 连载（序言） | 总入口 | `jtbd-manual` | 已放开 |
| 02 | 什么样的问题 JTBD 答不了 | 关卡 0 | `jtbd-boundary-check` | 已放开 |
| 03 | 业务方一句话，怎么拆成能验证的假设 | 关卡 1 | `jtbd-hypothesis-decompose` | 已放开 |
| 04 | 拆完假设，怎么跟业务方对齐 | 关卡 1 | `jtbd-hypothesis-decompose`（与 03 共用） | 已放开 |
| 05 | 样本选不对，后面全白做 | 关卡 2 | `jtbd-sampling-design` | 已放开 |
| 06 | 提纲写不深，访谈就只剩闲聊 | 关卡 3 | `jtbd-interview-guide` | 已放开 |
| 07 | 同一句“还行吧”，是客套还是认同 | 关卡 4 | `jtbd-interview-execution` | 已放开 |
| 08 | 录音转文字，怎么用才不白录 | 关卡 5 | `jtbd-transcript-refine` | 已放开 |
| 09 | 访谈转写稿怎么变成 35 列场景库 | 关卡 6 上 | `jtbd-scene-extract` | 已放开 |
| 10 | 场景库怎么富化出可算的机会 | 关卡 6 下 | `scenario-library` | 已放开 |
| 11 | L1/L2 分层怎么落到 PM 能立项 | 关卡 7 | `jtbd-hierarchy-cluster` | 已放开 |
| 12 | 四力算完然后呢 | 关卡 8 | `jtbd-forces-analysis` | 已放开 |
| 13 | 这句话，是洞察还是废话 | 关卡 9 | `jtbd-insight-quality` | 已放开 |
| 14 | 创新信号，藏在用户的哪些做法里 | 关卡 10 | `jtbd-innovation-signal` | 已放开 |
| 15 | 用户自己凑合出来的办法，怎么变成产品 | 关卡 11 | `jtbd-compensation-productize` | 已放开 |
| 16 | 先别立项，先做个能验证的实验 | 关卡 12 | `jtbd-ost-loop` | 已放开 |
| 17 | 结论是对的，为什么推不动 | 关卡 13 | `jtbd-insight-adoption` | 已放开 |
| 18 | 业务说“做不了”，先分清是哪一种 | 关卡 14 | `jtbd-constraint-dialog` | 已放开 |
| 19 | 哪一步能交给 AI，先看错了能不能发现 | 关卡 15 | `jtbd-ai-forge` | 已放开 |
| 20 | 项目卡住了，先查是哪一类坑 | 关卡 16 | `jtbd-pitfall-library` | 已放开 |
| 21 | 二十篇零件，装成一份报告 | 总装（0–16 关的产物） | `jtbd-report-build` | 已放开 |

## 说明

- **编号即篇目**：仓里目录名带篇号前缀（如 `05-jtbd-sampling-design`、`10b-scenario-library`），方便按文章查找；安装时去前缀（含 `03-04-`、`10b-` 这类写法），使目录名与 frontmatter `name` 一致。
- **每件自足**：任何一件 skill 都不依赖其他 skill 目录，单独复制即可使用；随包可能附带校验脚本、字段规范、理论字典或报告模板，用法写在各自的 `SKILL.md` 或 `README.md` 里。
- **总装件不新增关卡**：21 装的是 0–16 关留下的零件，缺零件时按缺的那一格回到对应 skill 补，报告包不就地补研究。
- **放开节奏**：20 件已全部入库，覆盖连载第 01–21 篇；后续修订只更新版本与说明，不再区分待放出。
