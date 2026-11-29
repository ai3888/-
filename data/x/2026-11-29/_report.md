# X 上的 AI 前沿 · 2026-11-29（降级运行）

> ⚠️ **这次不是正常运行。** X 换了前端（页面里已经没有 `data-testid`、没有 `time[datetime]`），`x_extract.js` 完全失效。我按 `x_task.md` 第三步的兜底条款，改用「读页面快照 + 自己写 JSON」的方式采了 13 个账号，**互动数全部为 0、时间只能精确到天**。数据只够维持基本可用，不足以和之前的运行相比。

## 值得看（3 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 4 | Liquid d1.3-ultra 追平榜首，成本低 60% | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2126382006506332456) |
| 3 | Google 准备上线 Plugins「Bundles」整套打包 | [testingcatalog](https://x.com/testingcatalog/status/2126331794379215080) |
| 3 | Antigravity 可在界面里直接创建 agent | [testingcatalog](https://x.com/testingcatalog/status/2126306271892475950) |

（另有 1 条 3 分：Mistral Voxtral 五个模型进转写前 40。）

## 统计

- 打开页面约 14 个（试点 3 + DeepMind 1 + 批次 A 5 + 批次 B 4 + 1 个卡住的）
- 抓到原始行 72 条，去重与过滤掉旧帖/置顶帖后，**能确认落在窗口内的只有 4 条**
- 失败：主流程 40 个页面**全部失败**（`page.evaluate` 15 秒超时），根因是 X 新前端没有 `data-testid="tweet"` 与 `time[datetime]`
- 这批数据里 `likes/reposts/replies/views` 全为 0，`time` 按日期文本推为当天 12:00Z

## 判断

- **兜底方案不可持续**：一条帖子的可验证信息只剩「作者 + id + 正文」，时间和互动数都不可靠；而且**置顶帖和旧帖会混进来**（这次实际看到 7 月、10 月、11 月初的帖子被页面渲染出来）。这会让「今天最值得看」的排序失去意义。
- 因此我只挑了 4 条能人工确认的，`_picks.json` 里的分数普遍压到 3–4，没有给 5 分——不是内容不够好，而是**我无法核实它们的时间与热度**。
- **11-26、11-27、11-28 三天仍然没有数据**（脚本失效期间），这个缺口不会自动补上。
- 要继续稳定运行，还是得修 `x_extract.js`（改 DOM 解析，或改走内部接口取数）。这件事需要你授权，因为它在 `data/x/` 之外。
