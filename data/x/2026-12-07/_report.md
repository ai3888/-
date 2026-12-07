# X 上的 AI 前沿 · 2026-12-07

**一句话**：周末整体偏清淡，没有大模型发布；今天最有价值的是几条「纠偏」和「基建」——把「AI 破解加密」的叙事拉回原话，以及线性注意力横评、长上下文稀疏注意力、Blender MCP 的事务化改造。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 4 | 纠偏：「没破解、但给够算力有可能」这种话对任何难题都成立 | [natolambert](https://x.com/natolambert/status/2129690502526353708) |
| 4 | Blender MCP 用 Rust 重写：26 个类型化工具、单步撤销、场景 diff | [hsianghui](https://x.com/hsianghui/status/2129576317985382678) |
| 4 | CodecOPSD：多参考视频生成提速 8 倍，砍掉 70% 冗余条件 token | [eternityspring](https://x.com/eternityspring/status/2129544355312709885) |
| 4 | MiniMax Sparse Attention 2：前沿规模的长上下文硬件效率 | [_akhaliq](https://x.com/_akhaliq/status/2129846411361722601) |
| 4 | 终于有人做了受控的线性注意力横评，最优层基于 Gated DeltaNet-2 | [ahatamiz1](https://x.com/ahatamiz1/status/2129743355416658250) |
| 4 | Anthropic 给企业账号开「Auto 模型路由」私有测试 | [testingcatalog](https://x.com/testingcatalog/status/2129914506054672547) |
| 3 | 把「过早优化是万恶之源」套到 agent 工程上 | [dotey](https://x.com/dotey/status/2129614288151290064) |
| 3 | agent 真正加速的是「决策」，不是执行 | [fchollet](https://x.com/fchollet/status/2129685026321400168) |
| 3 | swyx 的「AI 系统工程」演讲：逐条拆掉流行说法 | [swyx](https://x.com/swyx/status/2129719320594812968) |
| 3 | Meta Muse 进欧盟（含 iOS/Android） | [testingcatalog](https://x.com/testingcatalog/status/2129849096051601865) |
| 3 | Astra Next / GPT-6.3 在 Codex 里被路由给部分测试者 | [testingcatalog](https://x.com/testingcatalog/status/2129736411863519309) |
| 3 | Qwen4-35B-A3B 的 EXL3 版：RTX 5080 上 100+ tok/s | [MiaAI_lab](https://x.com/MiaAI_lab/status/2129486214839607488) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 60 条（去重 58），挑出 12 条（5 分 0、4 分 6、3 分 6）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **今天没有 5 分**：没有任何实验室发布带具体数字的新模型或论文。最接近的是 CodecOPSD（8 倍提速、砍 70% token）和线性注意力横评，但都是单点方法改进，够不到「一手重大发布」。
- **第一条是今天我最想让人看到的**：昨天那波「ECC 全破了」的转发里，最需要被听见的其实是 Axios 原文的这句话——「没破解，但相信给够算力有可能做到」，而这句对任何难题都成立，不构成威胁等级判断。我把它放在第一位，因为它纠正的正是前天的过热。
- 今天的三条工程向内容（Blender MCP 的事务化、CodecOPSD 的条件 token 削减、MiniMax 稀疏注意力）共同点是：**瓶颈都在「怎么喂给模型」而不是模型本身**。
