# 每日调研 cron 定义模板（低成本默认）

> 先不要直接创建。确认时间/频率/预算后再建。建议低成本配置：每天 1 次（或隔日）、搜索 ≤8 组、打开原帖 ≤10、建卡 ≤5；周日 20:00 复盘 1 次。连续 3 天无 80+ 卡则复盘时建议降频。

- id: `muse-radar-daily`
- title: Muse Radar 每日调研
- schedule: daily 08:00（Asia/Tokyo，可改）
- 任务体：

```
按 Muse Radar 技能（~/workspace/custom-skills/muse_radar/SKILL.md）执行今日调研：
1. 读配置与增量游标，预算闸门生效（搜索≤8组、打开原帖≤10、建卡≤5）。
2. 多语言关键词包搜索，三层去重，打开原帖核实并标可信度 T1–T4。
3. 五维打分建卡（80+优先，每日≤5），卡片按 schema 输出。
4. 有新卡发简报；无新卡只记日志；故障/限流单独提醒。
5. 未经我采纳，不修改记忆/技能/cron/Space。触顶即停并报告已查/未查范围。
token纪律：不生成图片/视频；搜索只查配置关键词；一次跑完即停。
```

- 周复盘 cron：id `muse-radar-weekly-review`，weekly Sun 20:00，任务体用 `prompts/04-review.md`。
