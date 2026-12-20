# Muse Radar 📡

**让你的 Muse 每天自己上网学新招，核实打分，做成卡片等你拍板——你点头，它才落地。**
**Your Muse researches new tricks daily, verifies and scores them, and only applies what you approve.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1.0-blue)

> 灵感来自一条爆火的抖音视频（Ireland《muse自主学习？》，2026-12-19）与外网热帖。本项目在其四步闭环基础上大幅优化：加 token 预算闸门、来源可信度、打分校准、安全红线、回滚留痕与效果度量，让它从「一份提示词」变成「一套可长期运行的系统」。
>
> Inspired by a viral Douyin video and posts about Muse self-learning. This project upgrades the original 4-step loop into a runnable system: token budget gates, source trust tiers, score calibration, safety red lines, rollback, and impact measurement.

---

## 痛点 / The problem

Muse 的新玩法、技能、集成每天都在出。靠你自己刷社交媒体学，学不过来；让 AI 无约束地「自主学习」，又会烧 token、学错招、乱改你的记忆和定时任务。

Muse Radar 的答案：**调研可以自主，落地必须拍板。** 每天定时调研 → 打开原帖核实 → 可解释打分 → 卡片汇报 → 你采纳后才改记忆/技能/cron → 验证生效 → 7/14 天回访实效 → 反哺打分权重。

## 30 秒看懂 / 30-second tour

```mermaid
flowchart LR
    A[盘点与方针<br/>Inventory] --> B[每日调研<br/>Research]
    B --> C{预算闸门<br/>Budget gate}
    C -->|超支| X[停并报告<br/>Stop & report]
    C -->|通过| D[核实+去重<br/>Verify & dedupe]
    D --> E[打分建卡<br/>Score & card]
    E --> F{你拍板<br/>You decide}
    F -->|采纳 Adopt| G[落地+验证<br/>Apply & verify]
    F -->|讨论/保留/忽略| H[记录原因<br/>Log reason]
    G --> I[7/14天回访<br/>Follow-up]
    I -->|校准权重| E
```

## 快速开始 / Quick start

1. 把 [`SKILL.md`](SKILL.md) 装进你的 Muse 自定义技能（`~/workspace/custom-skills/muse_radar/SKILL.md`）。
2. 复制 [`config.example.yaml`](config.example.yaml) 为你的配置，改时区、关键词、每日 token 预算。
3. 对 Muse 说：「按 Muse Radar 做首轮盘点」。它会读已授权的记忆/技能/cron/目标，生成《使用方针》。
4. 确认每日调研时间后，按 [`cron/daily-radar.cron.md`](cron/daily-radar.cron.md) 建定时任务（默认低成本配置见下）。
5. 每天看卡片，点采纳/讨论/保留/忽略。完事。

**默认低成本配置**：每天 1 次调研、最多 5 张卡、单次搜索 ≤8 组关键词、只打开 80 分候选的原帖核实；周日复盘 1 次。预计每日消耗远低于一次视频生成。

## 与原版对比 / vs. the original

| 方面 | 原版（提示词） | Muse Radar |
|---|---|---|
| 预算 | 无 | **token 预算闸门**：日上限、单次搜索/打开原帖上限，超支自动停并报告 |
| 去重 | 按帖子 ID | ID + 标题指纹 + 语义近重复三层去重，增量游标可断点续跑 |
| 来源 | 打开原帖核实 | **可信度分级** T1 官方/T2 作者原帖/T3 转述/T4 截图传闻，分级影响打分上限 |
| 打分 | 100 分五维 | 五维 + 每维依据必填 + **历史校准**：采纳实效反哺权重，权重变更留痕 |
| 安全 | 提及费用/权限 | **红线清单**：付费、新权限、凭据、绕限流一律二次确认或拒绝 |
| 落地 | 采纳后修改 | **版本留痕+回滚**：改前快照、改后验证、失败一键恢复 |
| 效果 | 7/14 天回访 | 回访量化：省时分钟、质量变化、是否还在用，写入卡片 |
| 多语言 | 中英日搜索 | **关键词包**（中/英/日可扩展），按你的目标自动组词 |
| 状态 | 四种决策 | **卡片状态机**：new→discussing→adopted→applied→verified→followup→closed，非法跳转拒绝 |
| 复盘 | 周复盘 | 复盘自动产出调参建议（改权重/关键词/频率），你批准才生效 |
| 对接 | 提及记忆/技能/cron/Space | **对接规范**：每类资产的读写边界、命名、冲突处理（见 docs/integration.md） |

## 仓库结构 / Layout

```
muse-radar/
├── SKILL.md                  # 可直接安装的 Muse 技能
├── config.example.yaml       # 配置模板（预算/关键词/时间）
├── prompts/                  # 四份提示词模板
│   ├── 01-inventory.md       # 盘点与方针
│   ├── 02-research.md        # 每日调研与核实
│   ├── 03-scoring.md         # 打分与建卡
│   └── 04-review.md          # 周复盘与回访
├── schema/card.schema.json   # 卡片数据格式
├── examples/                 # 示例卡片
├── docs/integration.md       # 与记忆/技能/cron/Space 对接规范
├── cron/daily-radar.cron.md  # 每日定时任务定义模板
└── CHANGELOG.md
```

## 路线图 / Roadmap

- [x] v0.1.0 技能+提示词+卡片格式+预算闸门+安全红线
- [ ] v0.2.0 Muse Radar Space 页面（卡片墙、筛选、决策按钮）
- [ ] v0.3.0 打分校准自动调参、效果度量面板
- [ ] v0.4.0 多语言关键词包扩展（韩/西/德）、社区卡片共享
- [ ] v1.0.0 稳定版：完整闭环+回滚+复盘自动化

## 迭代 / Iteration

每周复盘产生调参建议，采纳后发新版本并写 [CHANGELOG](CHANGELOG.md)。欢迎 Issue/PR，模板在 `.github/` 下。分享你采纳过的卡片（脱敏后），让打分越来越准。

## License

MIT. 灵感来源致谢 Ireland 与外网原帖作者；本项目为独立优化实现。
