# X 上的 AI 前沿 · 2026-12-30

**一句话**：阿里一天放出 Qwen-Image-3.5 与 Qwen-Audio-4-TTS（图像编辑榜第 5、英文语音双榜第 1）；MiniCPM-o 5.5 开源把「全双工对话」推进到「全双工行动」。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Qwen-Image-3.5：文生图/图生图/多轮编辑，100+ 轮稳定，10 张参考图 | [Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2138184689110405281) |
| 4 | AA 实测：图像编辑榜第 5，比上一代每千张便宜约 70% | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138200904146788804) |
| 4 | Qwen-Audio-4-TTS 英文语音双榜第 1（API 仅 Aliyun） | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138152552936124831) |
| 4 | MiniCPM-o 5.5 开源：35B-A3B，全双工对话→全双工行动 | [Gemalpha_88](https://x.com/Gemalpha_88/status/2137965150452011417) |
| 4 | Muse Glimmer 1.5 Thinkingless：权重空间编程，思考 token 少 35% | [Ash_Eriga](https://x.com/Ash_Eriga/status/2137977443826774209) |
| 4 | 论文：d≥7 时梯度下降寻找驻点极小极大最优 | [shukanken](https://x.com/shukanken/status/2137942972633329957) |
| 4 | simonw 用 Skydive 语音控制 Bambu Studio，一句话建模并打印 | [simonw](https://x.com/simonw/status/2138085313545457866) |
| 3 | Telegram TinyASR：离线 75 语种，每包 30–38MB，HF 趋势第一 | [testingcatalog](https://x.com/testingcatalog/status/2138000431728955424) |
| 3 | Grok 4.8 出现在 Grok Bot 代码里 | [testingcatalog](https://x.com/testingcatalog/status/2138221612109324676) |
| 3 | Antigravity：远程会话分叉、MCP Apps、插件同步、文件查看器 | [testingcatalog](https://x.com/testingcatalog/status/2138018170782781684) |
| 3 | 开源图书翻译 Skill：EPUB/MOBI/PDF/DOCX/MD，支持并行 | [dotey](https://x.com/dotey/status/2138193486511780192) |
| 3 | Google 披露：12 月 24–25 日有人用员工凭据进入云端测试环境 | [dotey](https://x.com/dotey/status/2137993430240219217) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 71 条（去重 69），挑出 12 条（5 分 1、4 分 6、3 分 5）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **今天是阿里主场**：Qwen-Image-3.5 在 AA 图像编辑榜拿第 5、只落后微软 AI 与 OpenAI，而且比上一代每千张输出图便宜约 70%；同一天 Qwen-Audio-4-TTS 拿下英文语音双榜第 1（API 目前只通过 Aliyun 提供）。图像与语音两条线同时压上来。
- **MiniCPM-o 5.5 的开源值得单独看**：35B-A3B 的 MoE 从「能边听边说」走到「边想边做时也能听、看、说」。
- **Thinkingless 那条把「省 token」做成了权重上的改动**：免训练、思考 token 少 35%、保留 100.30% 性能——和上个月「权重空间编程」的讨论是同一脉络。
- 理论侧有一条干净的结果：对每个 d≥7，梯度下降在寻驻点上都是极小极大最优的——「为什么换不掉梯度下降」有了更硬的答案。
