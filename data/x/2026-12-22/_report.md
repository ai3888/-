# X 上的 AI 前沿 · 2026-12-22

**一句话**：一天四个旗舰模型——Claude Opus/Sonnet 5.6、OpenAI 的 GPT-Ada（Voyager 计划）、GPT-6.2 Cyber、Kimi K3.2 Flash；同时 Anthropic 首次公开试行「AI 自我改进限速」。

## 值得看（14 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Claude Opus 5.6 / Sonnet 5.6：编码、分析、设计更强，可做 3D 产物 | [AnthropicAI](https://x.com/AnthropicAI/status/2135097431272693850) |
| 5 | OpenAI Voyager：GPT-Ada，Epoch 177 分，FrontierMath Erdős 新纪录 | [OpenAI](https://x.com/OpenAI/status/2135014448427565210) |
| 5 | GPT-6.2 Cyber：专做漏洞发现、补丁与红队 | [OpenAI](https://x.com/OpenAI/status/2135114759423078503) |
| 5 | Kimi K3.2 Flash：1M 上下文、原生图像视频，AA 43 分追平 K3.1 Pro | [Kimi_Moonshot](https://x.com/Kimi_Moonshot/status/2135195945151471724) |
| 4 | Anthropic 试行 14 天「AI 自我改进限速」：内部模型不得用来造更强的模型 | [AnthropicAI](https://x.com/AnthropicAI/status/2135163825662177436) |
| 4 | Mistral Voxtral 3.1：多语言转录与语音模型 | [MistralAI](https://x.com/MistralAI/status/2135110060615356871) |
| 4 | Mistral 5 跑分：帕累托前沿新点，银行基准 83 分 | [MistralAI](https://x.com/MistralAI/status/2135053639202844831) |
| 4 | Epoch 实测 GPT-Ada：ECI 177 高于 GPT-6.3 Astra 的 175 | [EpochAIResearch](https://x.com/EpochAIResearch/status/2135077317211042286) |
| 4 | CyberWarBench：AI 攻击者与防御者的对抗评测 | [omarsar0](https://x.com/omarsar0/status/2135146587110146133) |
| 4 | Salesforce：agent 集群里不到 9% 的任务会互相验证 | [omarsar0](https://x.com/omarsar0/status/2135028777868730520) |
| 4 | GPT-6.3 Astra 在 OWE-Bench 拿 85%，烧了约 7.96 亿 token | [_jasonwei](https://x.com/_jasonwei/status/2135097114980167951) |
| 4 | Kimi K3.2 Flash 智能指数 43，追平上一代旗舰 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135204301094150176) |
| 3 | Hugging Face 免费发布 smol training playbook | [lvwerra](https://x.com/lvwerra/status/2135020776625775007) |
| 3 | ReJEPA：JEPA 的 MSE 换成 log-cosh 一行改动 | [_vztu](https://x.com/_vztu/status/2135098972192768438) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 96 条，挑出 14 条（5 分 4、4 分 8、3 分 2）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **今天四个旗舰级发布挤在同一天**：Anthropic 的 Opus/Sonnet 5.6、OpenAI 的 GPT-Ada 和 GPT-6.2 Cyber、月之暗面的 Kimi K3.2 Flash。能力竞争同时发生在闭源和开源两侧。
- **最值得单独记的两个变化**：① OpenAI 把最强模型做成只给少数配额的「Voyager」——「最前沿」和「公开发布」开始分家；② Anthropic 公开试行 14 天自我改进限速——「给 AI 的自我改进踩刹车」第一次有了实验记录。
- 有一条值得警惕的数据：Salesforce 发现 agent 集群里**不到 9% 的任务会互相验证彼此工作**——这和前几天「天真的 agent 集群让强模型变差」是同一个病根。
- 4 分的 `_picks.json` 里有 4 条 5 分模型发布，我没有再往 5 分加别的项——评测和工程的内容再硬，也够不上「一手发布带具体数字」这一条。
