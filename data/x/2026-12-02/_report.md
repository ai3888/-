# X 上的 AI 前沿 · 2026-12-02

**一句话**：亚马逊甩出 1.1T 的开放权重旗舰 Ergo，Google 开源能预测细胞对药物反应的 CellGemma，OpenAI 发 GPT-6.2 Cyber——今天三个大厂同时出手，而且都带具体数字。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | CellGemma：开放模型预测细胞对药物反应，已在活体癌症样本验证 | [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2127810443485851867) |
| 5 | 亚马逊 Ergo：1.1T/55B 激活，美国最强开放权重，$1/$3 可商用 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127880592868229498) |
| 4 | GPT-6.2 Cyber：主打网络安全能力 + 配套资助安全团队 | [OpenAI](https://x.com/OpenAI/status/2127923202923860274) |
| 4 | AI2 开源 DR Tulu 2：4B 深度研究 agent，模拟搜索训练 | [allen_ai](https://x.com/allen_ai/status/2127798089943556132) |
| 4 | WEBench 给「权重空间编程」去魅：可解释、有边界 | [SharifiZarchi](https://x.com/SharifiZarchi/status/2127820310913163303) |
| 4 | 单张 5090 训 7B：8 小时、$4.71、显存降 84% | [singularityhack](https://x.com/singularityhack/status/2127851545601404993) |
| 3 | 字节 Seed TTS 3.0 拿下 Controlled Voice 第一 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127986314566115655) |
| 3 | 全双工语音怎么打分：LingX-Live-1 差 0.1 分排第二 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127949306137387072) |
| 3 | Claude Code 自动压缩阈值默认降到 400k | [dotey](https://x.com/dotey/status/2127946475652968733) |
| 3 | 39 步 SHA-256 攻击出了完整论文 | [FutureDies](https://x.com/FutureDies/status/2127813614740377991) |
| 3 | 实测：Gemini Neon 是最好的「性能工程师」 | [swyx](https://x.com/swyx/status/2127851987467444559) |
| 3 | 「LLM 只能模仿人类」这个前提是错的 | [polynoamial](https://x.com/polynoamial/status/2127818010006290451) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 107 条（去重 105），挑出 12 条（5 分 2、4 分 4、3 分 6）
- 失败 1 个页面：`lmarena_ai`（老问题，15 秒超时）
- 第五步（长帖串）继续跳过

## 判断

- **今天最重要的是亚马逊 Ergo**：1.1T 总参、55B 激活、权重可商用、Bedrock 上 $1/$3。这是超大厂第一次把「旗舰级开放权重」拿出来，之前这个位置主要是 Meta 和中国厂商。rasbt 那句话很到位——「周一发论文谈控速，周二就掉一个前沿开放权重模型」。
- **CellGemma 值得单独拎出来**：它不只是又一个生物模型，关键在于「虚拟筛选结果在活体癌症样本上得到验证」，是少数把 AI 预测和湿实验闭环起来的开源模型。
- **WEBench 那条是今天最该记住的「反 hype」**：前几周被反复引用的「权重空间编程」终于有了系统评测，结论是「不是魔法、有边界」——这正是 `x_task.md` 里「宁缺毋滥」该保护的东西。
- 三个 3 分里我唯一犹豫的是「Gemini Neon 是最好的性能工程师」：它是主观评价，但来自一线工程师的两个具体提示词案例，比排行榜更早反映真实工作流里的位置，所以留了。
