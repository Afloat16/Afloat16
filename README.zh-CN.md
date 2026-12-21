<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/latent-dark.svg?v=57">
  <img src="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/latent-light.svg?v=57" alt="Afloat16 · 大语言模型 · 智能体记忆 / 推理 / 评测" width="100%">
</picture>

<div align="center">

研究工具与上游工程 · 机器人 · 三维重建<br>
Python · TypeScript · C/C++

**[我的项目 ↓](#我的项目)** · [开源贡献](#开源贡献) · [English](README.md)

</div>

## 开源贡献

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/counts-dark.svg?v=64">
  <img src="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/counts-light.svg?v=64" alt="2,571 个已核验的作者合并 PR，覆盖 71 个上游仓库；在超过 1,000 星且有直接合并 PR 的上游中，41 项最新核验排名位于前 30。更新于 2026-12-21。星数核验于 2026-12-21；62 个符合条件的项目中，12 月 21 日已核验 6 份官方贡献榜，其余 56 份保留原核验日期。" width="100%">
</picture>

更新于 **2026-12-21** · 星数核验于 **2026-12-21** · 排名核验于 **2026-12-09–2026-12-21** · 上游列表仅展示 **超过 1,000 星**的项目 · 合并总数包含全部已核验的作者合并 PR。[核验记录](docs/CONTRIBUTIONS.md)。

### 精选已合并贡献

代表工作按各仓库完整已合并历史中的技术含量与实际作用选择。

| 合并日期¹ | 上游项目 · ★ | 代表性工程改进 | PR |
|---|---|---|---|
| 2026-11-20 | **[ECC](https://github.com/affaan-m/ECC)**<br>325,797 ★ | 实现支持安全取消的跨事件循环提供方队列，并按最近轮次限制摘要解析：在 1 万条记录的基准用例中，JSON 解析从 10,000 次降至 25 次，输出不变。 | [#3911](https://github.com/affaan-m/ECC/pull/3911) · [#3963](https://github.com/affaan-m/ECC/pull/3963) |
| 2026-11-16 | **[Claude-Mem](https://github.com/thedotmack/claude-mem)**<br>123,619 ★ | 为词法归属和记忆记录回放建立索引：5,000 类原生解析基准用例从 829.2 降至 402.2 ms；10 万行 SQLite 中 50 次旧记录回放从 1,136.405 降至 0.461 ms，输出一致。 | [#6122](https://github.com/thedotmack/claude-mem/pull/6122) · [#6016](https://github.com/thedotmack/claude-mem/pull/6016) |
| 2026-11-30 | **[REA](https://github.com/morluto/rea)**<br>505,697 ★ | 将 PNG 滤波分派移出逐字节循环，6 个已报告基准中的热态比较耗时下降 29–52%；按需分配文本行，同时保留完整行数。 | [#11818](https://github.com/morluto/rea/pull/11818) · [#10207](https://github.com/morluto/rea/pull/10207) |
| 2026-12-09 | **[Orca](https://github.com/stablyai/orca)**<br>199,054 ★ | 为 Codex 跨轮询日志尾文本设置 256 KiB 上限（PR 报告的压力用例：5 MiB→≤256 KiB；40 次轮询耗时 24.0→0.85 ms），并用有界字节捕获保留 SSH 跨包 UTF-8 字符（PR 报告的 1 MB 输出用例：3.24→0.055 ms）。 | [#50315](https://github.com/stablyai/orca/pull/50315) · [#60857](https://github.com/stablyai/orca/pull/60857) |
| 2026-11-25 | **[Craft Anything](https://github.com/storytold/craft-anything)**<br>54,435 ★ | 在解码前按节点预算约束原生数据流构图（合成用例 105.389→0.173 ms）；用完整字节摘要复用证据，开发测试中 5 次未变刷新从 256.61 ms 降至 28.55 ms。 | [#1598](https://github.com/storytold/craft-anything/pull/1598) · [#2211](https://github.com/storytold/craft-anything/pull/2211) |
| 2026-12-09 | **[Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**<br>148,700 ★ | 向量化多模态 RAG 投影，并将嵌入等待移出索引锁（已报告的 500 源×768 维本地快照：3,427.70→473.48 ms）；视频帧按 6 帧分批读取，60 帧用例的 Python 峰值分配约降低 90%。 | [#1460](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1460) · [#1452](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1452) |
| 2026-11-28 | **[COLMAP](https://github.com/colmap/colmap)**<br>13,494 ★ | 在去畸变与导出中保留请求的图像裁剪范围，并让词典构建和搜索遵守 FAISS 线程上限，恢复 OpenMP 设置后再传播异常。 | [#5121](https://github.com/colmap/colmap/pull/5121) · [#5132](https://github.com/colmap/colmap/pull/5132) |

¹ 每行日期为该项目所选 PR 中的最近合并日。耗时与内存数值来自对应 PR 的历史测试场景；ECC 解析结果是 2026-12-02 复现的操作次数。具体负载和验证范围见证据。[实现范围与合并提交](docs/CONTRIBUTIONS.md#selected-merges-by-project)。

### 最新核实的贡献榜前 30

**41 个最新核验 Top-30 项目。** ² GitHub Contributors：**All / Commits / 默认分支**，记录核验日期 **2026-12-14–2026-12-21**。按星数排序。[排名证据](docs/CONTRIBUTIONS.md#verification-method)。

| 项目 | 上游 ★ | 排名² | 已合并 PR | 代表性工程改进 |
|---|---:|---:|---:|---|
| **[REA](https://github.com/morluto/rea)** | 505,697 | [#27](https://github.com/morluto/rea/graphs/contributors?all=1) | **[27](https://github.com/morluto/rea/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 将 PNG 滤波分派移出逐字节循环，6 个已报告基准中的热态比较耗时下降 29–52%；按需分配文本行，同时保留完整行数。 [#11818](https://github.com/morluto/rea/pull/11818) · [#10207](https://github.com/morluto/rea/pull/10207) |
| **[ECC](https://github.com/affaan-m/ECC)** | 325,797 | [#5](https://github.com/affaan-m/ECC/graphs/contributors?all=1) | **[31](https://github.com/affaan-m/ECC/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 实现支持安全取消的跨事件循环提供方队列，并按最近轮次限制摘要解析：在 1 万条记录的基准用例中，JSON 解析从 10,000 次降至 25 次，输出不变。 [#3911](https://github.com/affaan-m/ECC/pull/3911) · [#3963](https://github.com/affaan-m/ECC/pull/3963) |
| **[Ponytail](https://github.com/DietrichGebert/ponytail)** | 217,213 | [#6](https://github.com/DietrichGebert/ponytail/graphs/contributors?all=1) | **[2](https://github.com/DietrichGebert/ponytail/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 跨 stdin 分块保留完整 UTF-8 字符，并隔离不可读的子智能体记录，避免丢失其余记录的用量与费用统计。 [#1461](https://github.com/DietrichGebert/ponytail/pull/1461) · [#1495](https://github.com/DietrichGebert/ponytail/pull/1495) |
| **[Orca](https://github.com/stablyai/orca)** | 199,054 | [#20](https://github.com/stablyai/orca/graphs/contributors?all=1) | **[56](https://github.com/stablyai/orca/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 为 Codex 跨轮询日志尾文本设置 256 KiB 上限（PR 报告的压力用例：5 MiB→≤256 KiB；40 次轮询耗时 24.0→0.85 ms），并用有界字节捕获保留 SSH 跨包 UTF-8 字符（PR 报告的 1 MB 输出用例：3.24→0.055 ms）。 [#50315](https://github.com/stablyai/orca/pull/50315) · [#60857](https://github.com/stablyai/orca/pull/60857) |
| **[Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** | 148,700 | [#3](https://github.com/Shubhamsaboo/awesome-llm-apps/graphs/contributors?all=1) | **[115](https://github.com/Shubhamsaboo/awesome-llm-apps/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 向量化多模态 RAG 投影，并将嵌入等待移出索引锁（已报告的 500 源×768 维本地快照：3,427.70→473.48 ms）；视频帧按 6 帧分批读取，60 帧用例的 Python 峰值分配约降低 90%。 [#1460](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1460) · [#1452](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1452) |
| **[Claude-Mem](https://github.com/thedotmack/claude-mem)** | 123,619 | [#3](https://github.com/thedotmack/claude-mem/graphs/contributors?all=1) | **[451](https://github.com/thedotmack/claude-mem/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 为词法归属和记忆记录回放建立索引：5,000 类原生解析基准用例从 829.2 降至 402.2 ms；10 万行 SQLite 中 50 次旧记录回放从 1,136.405 降至 0.461 ms，输出一致。 [#6122](https://github.com/thedotmack/claude-mem/pull/6122) · [#6016](https://github.com/thedotmack/claude-mem/pull/6016) |
| **[Open Code Review](https://github.com/alibaba/open-code-review)** | 59,704 | [#20](https://github.com/alibaba/open-code-review/graphs/contributors?all=1) | **[7](https://github.com/alibaba/open-code-review/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 分离发现的身份字段，避免分隔符碰撞把新增或已解决的问题误判为持续问题。 [#1955](https://github.com/alibaba/open-code-review/pull/1955) |
| **[Craft Anything](https://github.com/storytold/craft-anything)** | 54,435 | [#1](https://github.com/storytold/craft-anything/graphs/contributors?all=1) | **[272](https://github.com/storytold/craft-anything/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在解码前按节点预算约束原生数据流构图（合成用例 105.389→0.173 ms）；用完整字节摘要复用证据，开发测试中 5 次未变刷新从 256.61 ms 降至 28.55 ms。 [#1598](https://github.com/storytold/craft-anything/pull/1598) · [#2211](https://github.com/storytold/craft-anything/pull/2211) |
| **[reverse-skill](https://github.com/zhaoxuya520/reverse-skill)** | 46,628 | [#8](https://github.com/zhaoxuya520/reverse-skill/graphs/contributors?all=1) | **[1](https://github.com/zhaoxuya520/reverse-skill/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在整合写入前验证案例图身份、引用和本地证据，阻止歧义或无效知识图。 [#181](https://github.com/zhaoxuya520/reverse-skill/pull/181) |
| **[Claude SEO](https://github.com/AgriciDaniel/claude-seo)** | 36,411 | [#3](https://github.com/AgriciDaniel/claude-seo/graphs/contributors?all=1) | **[67](https://github.com/AgriciDaniel/claude-seo/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 仅比较同一实测数据范围的 Core Web Vitals，并避免抓取失败被误报为低风险。 [#427](https://github.com/AgriciDaniel/claude-seo/pull/427) · [#431](https://github.com/AgriciDaniel/claude-seo/pull/431) |
| **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | 32,969 | [#6](https://github.com/milind-soni/OpenMausBot/graphs/contributors?all=1) | **[263](https://github.com/milind-soni/OpenMausBot/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 分离 MCP 事件流与单次请求的取消生命周期，并区分反向请求和响应，保持共享传输正确性。 [#5392](https://github.com/milind-soni/OpenMausBot/pull/5392) · [#5393](https://github.com/milind-soni/OpenMausBot/pull/5393) |
| **[DeepFace](https://github.com/serengil/deepface)** | 23,819 | [#2](https://github.com/serengil/deepface/graphs/contributors?all=1) | **[70](https://github.com/serengil/deepface/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 统一 Milvus 与 DeepFace 距离语义，并串行化共享原生检测器调用，避免并发请求混淆推理结果。 [#1634](https://github.com/serengil/deepface/pull/1634) · [#1756](https://github.com/serengil/deepface/pull/1756) |
| **[MuJoCo](https://github.com/google-deepmind/mujoco)** | 19,119 | [#21](https://github.com/google-deepmind/mujoco/graphs/contributors?all=1) | **[22](https://github.com/google-deepmind/mujoco/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修复系统辨识时间序列的五次样条插值，补充多项式精度与端点钳制回归。 [#3765](https://github.com/google-deepmind/mujoco/pull/3765) |
| **[Unstructured](https://github.com/Unstructured-IO/unstructured)** | 16,003 | [#19](https://github.com/Unstructured-IO/unstructured/graphs/contributors?all=1) | **[29](https://github.com/Unstructured-IO/unstructured/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 使密集 XY-cut 投影计算随框数与轴长线性增长，并消除分块接纳过程中的重复表格扫描。 [#4748](https://github.com/Unstructured-IO/unstructured/pull/4748) · [#4744](https://github.com/Unstructured-IO/unstructured/pull/4744) |
| **[FreeHand](https://github.com/microsoft/FreeHand)** | 13,867 | [#3](https://github.com/microsoft/FreeHand/graphs/contributors?all=1) | **[12](https://github.com/microsoft/FreeHand/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在匹配结果到达时完成 MCP HTTP 调用，并拒绝循环或未完成的工具分页，避免静默截断工具列表。 [#122](https://github.com/microsoft/FreeHand/pull/122) · [#136](https://github.com/microsoft/FreeHand/pull/136) |
| **[COLMAP](https://github.com/colmap/colmap)** | 13,494 | [#5](https://github.com/colmap/colmap/graphs/contributors?all=1) | **[54](https://github.com/colmap/colmap/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在去畸变与导出中保留请求的图像裁剪范围，并让词典构建和搜索遵守 FAISS 线程上限，恢复 OpenMP 设置后再传播异常。 [#5121](https://github.com/colmap/colmap/pull/5121) · [#5132](https://github.com/colmap/colmap/pull/5132) |
| **[Kornia](https://github.com/kornia/kornia)** | 12,572 | [#15](https://github.com/kornia/kornia/graphs/contributors?all=1) | **[49](https://github.com/kornia/kornia/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 稳定小根四次方程求解与平行线面求交导数，保留有效根和有限几何梯度。 [#5474](https://github.com/kornia/kornia/pull/5474) · [#5517](https://github.com/kornia/kornia/pull/5517) |
| **[Edge0](https://github.com/Edge0-AI/Edge0)** | 11,242 | [#6](https://github.com/Edge0-AI/Edge0/graphs/contributors?all=1) | **[13](https://github.com/Edge0-AI/Edge0/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 将 safetensors 直接读入最终缓冲区，并按请求数量限制 top-logprob 候选存储，减少多余分配。 [#171](https://github.com/Edge0-AI/Edge0/pull/171) · [#183](https://github.com/Edge0-AI/Edge0/pull/183) |
| **[Denoising Diffusion](https://github.com/lucidrains/denoising-diffusion-pytorch)** | 10,730 | [#9](https://github.com/lucidrains/denoising-diffusion-pytorch/graphs/contributors?all=1) | **[1](https://github.com/lucidrains/denoising-diffusion-pytorch/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在一维扩散训练、DDPM 与 DDIM 采样中一致传递外部条件和自条件。 [#373](https://github.com/lucidrains/denoising-diffusion-pytorch/pull/373) |
| **[SoduWork](https://github.com/mdiri-ai/SoduWork)** | 10,436 | [#8](https://github.com/mdiri-ai/SoduWork/graphs/contributors?all=1) | **[73](https://github.com/mdiri-ai/SoduWork/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 识别被注释分隔的 CSS 导入，让网站交付保留后续样式表与图片依赖。 [#457](https://github.com/mdiri-ai/SoduWork/pull/457) |
| **[GestaltX](https://github.com/huami1314/GestaltX)** | 10,043 | [#1](https://github.com/huami1314/GestaltX/graphs/contributors?all=1) | **[44](https://github.com/huami1314/GestaltX/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 从匹配的系统缓存代际恢复设备原值，并在备份或写入前拒绝改变设备身份的修改。 [#65](https://github.com/huami1314/GestaltX/pull/65) · [#67](https://github.com/huami1314/GestaltX/pull/67) |
| **[billion-context](https://github.com/ranxianglei/billion-context)** | 9,584 | [#2](https://github.com/ranxianglei/billion-context/graphs/contributors?all=1) | **[105](https://github.com/ranxianglei/billion-context/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 线性扫描压缩 SSE 帧，并批量读取消息正文，消除重复流扫描和逐消息数据库查询。 [#6579](https://github.com/ranxianglei/billion-context/pull/6579) · [#6733](https://github.com/ranxianglei/billion-context/pull/6733) |
| **[llm.asm](https://github.com/alesha-pro/llm.asm)** | 9,224 | [#3](https://github.com/alesha-pro/llm.asm/graphs/contributors?all=1) | **[50](https://github.com/alesha-pro/llm.asm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 恢复量化评估的检查点加载，支持分片权重，并按需读取输入嵌入行。 [#335](https://github.com/alesha-pro/llm.asm/pull/335) |
| **[ThinkRail](https://github.com/JetBrains/thinkrail)** | 8,632 | [#6](https://github.com/JetBrains/thinkrail/graphs/contributors?all=1) | **[24](https://github.com/JetBrains/thinkrail/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 按结构解析 XML 根节点与终端控制序列，避免 SVG 误分类，并保留控制序列取消或替换后的 notebook 正文。 [#1184](https://github.com/JetBrains/thinkrail/pull/1184) · [#1258](https://github.com/JetBrains/thinkrail/pull/1258) |
| **[Linger](https://github.com/simplexai-labs/linger)** | 7,047 | [#10](https://github.com/simplexai-labs/linger/graphs/contributors?all=1) | **[55](https://github.com/simplexai-labs/linger/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修复安装任务持久化与取消、退出间的竞态，并隔离共享区域探测中各调用者的取消。 [#291](https://github.com/simplexai-labs/linger/pull/291) · [#282](https://github.com/simplexai-labs/linger/pull/282) |
| **[Argos Translate](https://github.com/argosopentech/argos-translate)** | 6,748 | [#12](https://github.com/argosopentech/argos-translate/graphs/contributors?all=1) | **[3](https://github.com/argosopentech/argos-translate/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 逐句移除精确匹配的起始目标语言标记，并按模型包元数据区分下载缓存，防止语言标记混入译文及升级时重用旧模型归档。 [#555](https://github.com/argosopentech/argos-translate/pull/555) · [#556](https://github.com/argosopentech/argos-translate/pull/556) |
| **[Atomic Agents](https://github.com/Eigenwise/atomic-agents)** | 6,372 | [#3](https://github.com/Eigenwise/atomic-agents/graphs/contributors?all=1) | **[70](https://github.com/Eigenwise/atomic-agents/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在验证与工具传输中保留递归 MCP schema、保留字段名和显式允许的对象扩展。 [#389](https://github.com/Eigenwise/atomic-agents/pull/389) |
| **[PyTorch Metric Learning](https://github.com/KevinMusgrave/pytorch-metric-learning)** | 6,342 | [#2](https://github.com/KevinMusgrave/pytorch-metric-learning/graphs/contributors?all=1) | **[59](https://github.com/KevinMusgrave/pytorch-metric-learning/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 稳定 NT-Xent 的分数平移数值行为，并安全计算混合精度 VICReg 统计量，保留训练梯度。 [#758](https://github.com/KevinMusgrave/pytorch-metric-learning/pull/758) · [#785](https://github.com/KevinMusgrave/pytorch-metric-learning/pull/785) |
| **[Sandstorm](https://github.com/deeplethe/sandstorm)** | 6,092 | [#4](https://github.com/deeplethe/sandstorm/graphs/contributors?all=1) | **[58](https://github.com/deeplethe/sandstorm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 先回收已退出的进程组主进程，避免无效的终止等待；为预热握手设置期限，并清理失败的辅助进程组。 [#478](https://github.com/deeplethe/sandstorm/pull/478) · [#490](https://github.com/deeplethe/sandstorm/pull/490) |
| **[NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** | 5,068 | [#4](https://github.com/NVIDIA/SkillEvaluator/graphs/contributors?all=1) | **[58](https://github.com/NVIDIA/SkillEvaluator/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 以迭代遍历处理深层合法表达式，并在评测预算计算前拒绝歧义费率输入。 [#760](https://github.com/NVIDIA/SkillEvaluator/pull/760) · [#749](https://github.com/NVIDIA/SkillEvaluator/pull/749) |
| **[Flow Matching](https://github.com/facebookresearch/flow_matching)** | 4,888 | [#3](https://github.com/facebookresearch/flow_matching/graphs/contributors?all=1) | **[4](https://github.com/facebookresearch/flow_matching/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修复调度系数按样本广播的问题，并确保球面指数映射在零切向量处的梯度保持有限。 [#93](https://github.com/facebookresearch/flow_matching/pull/93) · [#97](https://github.com/facebookresearch/flow_matching/pull/97) |
| **[Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python)** | 3,643 | [#6](https://github.com/petercorke/robotics-toolbox-python/graphs/contributors?all=1) | **[26](https://github.com/petercorke/robotics-toolbox-python/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修正操作空间科氏动力学，以及 Python/原生逆运动学使用的任意轴半转姿态残差。 [#793](https://github.com/petercorke/robotics-toolbox-python/pull/793) · [#796](https://github.com/petercorke/robotics-toolbox-python/pull/796) |
| **[RSL-RL](https://github.com/leggedrobotics/rsl_rl)** | 3,209 | [#5](https://github.com/leggedrobotics/rsl_rl/graphs/contributors?all=1) | **[3](https://github.com/leggedrobotics/rsl_rl/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 保留循环与前馈 minibatch 的全部 rollout 样本，并从 PPO 检查点一致恢复 RND 探索调度。 [#240](https://github.com/leggedrobotics/rsl_rl/pull/240) · [#244](https://github.com/leggedrobotics/rsl_rl/pull/244) |
| **[Manifold](https://github.com/elalish/manifold)** | 2,519 | [#4](https://github.com/elalish/manifold/graphs/contributors?all=1) | **[96](https://github.com/elalish/manifold/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修正旋转角度约简，并跳过未请求的曲率通道，在保留几何结果的同时减少多余计算。 [#1948](https://github.com/elalish/manifold/pull/1948) · [#1981](https://github.com/elalish/manifold/pull/1981) |
| **[Agentes Chat](https://github.com/agentes-chat/agentes-chat)** | 2,422 | [#15](https://github.com/agentes-chat/agentes-chat/graphs/contributors?all=1) | **[5](https://github.com/agentes-chat/agentes-chat/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在向量映射到文本前验证 embedding 结果身份，并在归档导入前拒绝不一致 ZIP 元数据。 [#336](https://github.com/agentes-chat/agentes-chat/pull/336) · [#354](https://github.com/agentes-chat/agentes-chat/pull/354) |
| **[OpenSet LLM](https://github.com/opensetlabs/openset-llm)** | 1,944 | [#1](https://github.com/opensetlabs/openset-llm/graphs/contributors?all=1) | **[50](https://github.com/opensetlabs/openset-llm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 嫁接 MTP 头时保留 GGUF 张量对齐，并先验证暂存的预编译引擎再替换现有二进制。 [#70](https://github.com/opensetlabs/openset-llm/pull/70) · [#72](https://github.com/opensetlabs/openset-llm/pull/72) |
| **[PyPose](https://github.com/pypose/pypose)** | 1,629 | [#16](https://github.com/pypose/pypose/graphs/contributors?all=1) | **[4](https://github.com/pypose/pypose/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 通过仅修正最弱奇异方向去除反射，恢复 SVD 刚体配准的最小二乘最优解。 [#437](https://github.com/pypose/pypose/pull/437) |
| **[Awesome MCP Servers](https://github.com/TensorBlock/awesome-mcp-servers)** | 1,492 | [#9](https://github.com/TensorBlock/awesome-mcp-servers/graphs/contributors?all=1) | **[51](https://github.com/TensorBlock/awesome-mcp-servers/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在记忆服务器目录登记 AI-Memory-Book，补齐安装命令、stdio 传输与客户端元数据。 [#6055](https://github.com/TensorBlock/awesome-mcp-servers/pull/6055) |
| **[RL Games](https://github.com/Denys88/rl_games)** | 1,416 | [#5](https://github.com/Denys88/rl_games/graphs/contributors?all=1) | **[30](https://github.com/Denys88/rl_games/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在超容量批次中保留最新 replay 数据，并让优先采样覆盖全部有效槽位。 [#384](https://github.com/Denys88/rl_games/pull/384) · [#393](https://github.com/Denys88/rl_games/pull/393) |
| **[Geoopt](https://github.com/geoopt/geoopt)** | 1,112 | [#2](https://github.com/geoopt/geoopt/graphs/contributors?all=1) | **[22](https://github.com/geoopt/geoopt/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修正 canonical Stiefel 投影及 Cayley 曲线导数，使流形优化保持切向动量与一致的线搜索斜率。 [#280](https://github.com/geoopt/geoopt/pull/280) |
| **[skrl](https://github.com/Toni-SM/skrl)** | 1,107 | [#3](https://github.com/Toni-SM/skrl/graphs/contributors?all=1) | **[5](https://github.com/Toni-SM/skrl/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修正高斯策略方差和 TRPO KL 散度，恢复预期采样尺度、似然和信赖域判断。 [#467](https://github.com/Toni-SM/skrl/pull/467) · [#469](https://github.com/Toni-SM/skrl/pull/469) |

### 更多已合并的上游贡献

| 项目 | 上游 ★ | 排名² | 已合并 PR | 代表性工程改进 |
|---|---:|---:|---:|---|
| **[t3code](https://github.com/pingdotgg/t3code)** | 106,691 | [—](https://github.com/pingdotgg/t3code/graphs/contributors?all=1) | **[1](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 扩展 Linear 问题详情的标签查询，修复编辑时丢失默认首屏之外标签的问题。 [#51269](https://github.com/pingdotgg/t3code/pull/51269) |
| **[vLLM](https://github.com/vllm-project/vllm)** | 99,213 | [—](https://github.com/vllm-project/vllm/graphs/contributors?all=1) | **[1](https://github.com/vllm-project/vllm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在张量转换前规范 NumPy embedding 字节序，保留图像与视频输入的数值和精度。 [#67479](https://github.com/vllm-project/vllm/pull/67479) |
| **[MiniMind](https://github.com/jingyaogong/minimind)** | 77,607 | [—](https://github.com/jingyaogong/minimind/graphs/contributors?all=1) | **[5](https://github.com/jingyaogong/minimind/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 以 FP32 累加 LoRA 权重更新后再舍入为 FP16，并让贪心解码不受采样温度和过滤器影响。 [#919](https://github.com/jingyaogong/minimind/pull/919) · [#912](https://github.com/jingyaogong/minimind/pull/912) |
| **[PyTorch Lightning](https://github.com/Lightning-AI/pytorch-lightning)** | 31,535 | [—](https://github.com/Lightning-AI/pytorch-lightning/graphs/contributors?all=1) | **[3](https://github.com/Lightning-AI/pytorch-lightning/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在检查点中分别保留训练权重与最终平均权重，并在组合迭代中执行各加载器的批次上限，让恢复训练使用匹配的权重、循环采样只覆盖允许的批次。 [#22156](https://github.com/Lightning-AI/pytorch-lightning/pull/22156) · [#22161](https://github.com/Lightning-AI/pytorch-lightning/pull/22161) |
| **[Qwen Code](https://github.com/QwenLM/qwen-code)** | 31,502 | [#47](https://github.com/QwenLM/qwen-code/graphs/contributors?all=1) | **[31](https://github.com/QwenLM/qwen-code/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 共享不可变 transcript 页面并返回关联原请求的回调错误，改善 Java 会话重放效率与控制协议可靠性。 [#17113](https://github.com/QwenLM/qwen-code/pull/17113) · [#17115](https://github.com/QwenLM/qwen-code/pull/17115) |
| **[LeRobot](https://github.com/huggingface/lerobot)** | 29,599 | [—](https://github.com/huggingface/lerobot/graphs/contributors?all=1) | **[2](https://github.com/huggingface/lerobot/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 将 V-JEPA 2 的逐坐标对 RoPE 修正用于训练预测器，保持范数和相对位置内积，并在转换与复合中保留微小非零旋转。 [#4835](https://github.com/huggingface/lerobot/pull/4835) · [#5159](https://github.com/huggingface/lerobot/pull/5159) |
| **[Promptfoo](https://github.com/promptfoo/promptfoo)** | 28,670 | [#42](https://github.com/promptfoo/promptfoo/graphs/contributors?all=1) | **[11](https://github.com/promptfoo/promptfoo/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 关闭提前结束的 A2A 响应流及日志器克隆流，不等待清理完成，也不覆盖原始任务结果或错误。 [#12998](https://github.com/promptfoo/promptfoo/pull/12998) |
| **[Haystack](https://github.com/deepset-ai/haystack)** | 27,290 | [—](https://github.com/deepset-ai/haystack/graphs/contributors?all=1) | **[2](https://github.com/deepset-ai/haystack/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 隔离运行中的可变访问计数与已保存状态，使 pipeline 检查点可重复用于恢复执行。 [#13076](https://github.com/deepset-ai/haystack/pull/13076) |
| **[Recommenders](https://github.com/recommenders-team/recommenders)** | 22,041 | [#47](https://github.com/recommenders-team/recommenders/graphs/contributors?all=1) | **[20](https://github.com/recommenders-team/recommenders/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 分层切分时完整保留用户数据列，并在迭代 k-core 过滤中始终遵循自定义用户和物品标识列。 [#2419](https://github.com/recommenders-team/recommenders/pull/2419) · [#2389](https://github.com/recommenders-team/recommenders/pull/2389) |
| **[Sentence Transformers](https://github.com/huggingface/sentence-transformers)** | 19,413 | [#35](https://github.com/huggingface/sentence-transformers/graphs/contributors?all=1) | **[6](https://github.com/huggingface/sentence-transformers/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在对数空间计算 LambdaLoss/RankNet，保留严重误排序样本对的训练梯度，并消除批次填充对 CNN 句向量的干扰。 [#4116](https://github.com/huggingface/sentence-transformers/pull/4116) · [#4323](https://github.com/huggingface/sentence-transformers/pull/4323) |
| **[CVAT](https://github.com/cvat-ai/cvat)** | 17,326 | [#89](https://github.com/cvat-ai/cvat/graphs/contributors?all=1) | **[2](https://github.com/cvat-ai/cvat/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 修复 SDK 在标注 ID 列表为空时误删全部标注的问题。 [#11488](https://github.com/cvat-ai/cvat/pull/11488) |
| **[CARLA](https://github.com/carla-simulator/carla)** | 14,870 | [#53](https://github.com/carla-simulator/carla/graphs/contributors?all=1) | **[7](https://github.com/carla-simulator/carla/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 让 CARLA 纹理工具支持 RGB/RGBA 输入与部分材质更新。 [#10194](https://github.com/carla-simulator/carla/pull/10194) |
| **[LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)** | 14,713 | [—](https://github.com/EleutherAI/lm-evaluation-harness/graphs/contributors?all=1) | **[1](https://github.com/EleutherAI/lm-evaluation-harness/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 按答案出现次数统计 SCORE 一致性，避免逐对比较。 [#4597](https://github.com/EleutherAI/lm-evaluation-harness/pull/4597) |
| **[Betaflight](https://github.com/betaflight/betaflight)** | 11,927 | [—](https://github.com/betaflight/betaflight/graphs/contributors?all=1) | **[1](https://github.com/betaflight/betaflight/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 正确保留 S-record 载荷，并在生成可刷写 DfuSe 镜像前验证长度、校验和和地址范围。 [#15983](https://github.com/betaflight/betaflight/pull/15983) |
| **[OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)** | 10,232 | [#40](https://github.com/OpenRLHF/OpenRLHF/graphs/contributors?all=1) | **[1](https://github.com/OpenRLHF/OpenRLHF/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 规范数学奖励答案中连续的千位分组。 [#1409](https://github.com/OpenRLHF/OpenRLHF/pull/1409) |
| **[TileLang](https://github.com/tile-ai/tilelang)** | 9,152 | [—](https://github.com/tile-ai/tilelang/graphs/contributors?all=1) | **[1](https://github.com/tile-ai/tilelang/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 未显式指定设备时，让基准测试的缓存清理缓冲区分配在当前 CUDA 设备上。 [#3357](https://github.com/tile-ai/tilelang/pull/3357) |
| **[openMVG](https://github.com/openMVG/openMVG)** | 6,630 | [#94](https://github.com/openMVG/openMVG/graphs/contributors?all=1) | **[1](https://github.com/openMVG/openMVG/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 恢复依观测视线判断的三角化正深度约束，使球面相机保留前后半球的有效观测。 [#2445](https://github.com/openMVG/openMVG/pull/2445) |
| **[MLxtend](https://github.com/rasbt/mlxtend)** | 5,203 | [#54](https://github.com/rasbt/mlxtend/graphs/contributors?all=1) | **[1](https://github.com/rasbt/mlxtend/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 在文本分词器中保留单词与表情的独立 token，避免首个提取表情粘连到最后一个单词。 [#1207](https://github.com/rasbt/mlxtend/pull/1207) |
| **[Trimesh](https://github.com/mikedh/trimesh)** | 3,779 | [—](https://github.com/mikedh/trimesh/graphs/contributors?all=1) | **[1](https://github.com/mikedh/trimesh/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 将对应点权重应用于 Procrustes 协方差，修正非均匀权重下的旋转并保留等权拟合。 [#2618](https://github.com/mikedh/trimesh/pull/2618) |
| **[Geomstats](https://github.com/geomstats/geomstats)** | 1,541 | [#47](https://github.com/geomstats/geomstats/graphs/contributors?all=1) | **[3](https://github.com/geomstats/geomstats/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | 保持对称矩阵重建的自动微分能力，并正确保留逐点 Jacobian/Hessian 的批次维度。 [#2235](https://github.com/geomstats/geomstats/pull/2235) · [#2238](https://github.com/geomstats/geomstats/pull/2238) |

² 排名采用相同图表设置，各仓库核验日期见证据。`—` 表示在记录核验日未在所展示的贡献者列表中看到该账号（最多 100 名）。图表排名与合并 PR 数分别统计。62 个符合条件的项目中，12 月 21 日已核验 6 份官方贡献榜，其余 56 份保留原核验日期。

### 由维护者整合进入默认分支的代码

<details>
<summary><b>维护者整合与 cherry-pick · 已核验作者归属</b></summary>

采纳的源提交与作者直接合并 PR 分开记录。[完整采纳记录与范围](docs/CONTRIBUTIONS.md#other-accepted-work)。

| 项目 · ★ | 采纳范围 / 来源 |
|---|---|
| **[Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python)** · 3,627 ★ | 粒子航向的圆周估计与轨迹实现。 [#883](https://github.com/petercorke/robotics-toolbox-python/pull/883) · [#805](https://github.com/petercorke/robotics-toolbox-python/pull/805) |
| **[Craft Anything](https://github.com/storytold/craft-anything)** · 52,566 ★ | 101 个源 PR 通过 11 次维护者整合被采纳。 [#1217](https://github.com/storytold/craft-anything/pull/1217) |
| **[Claude-Mem](https://github.com/thedotmack/claude-mem)** · 122,870 ★ | 17 次维护者重新托管保留 62 个作者提交。 [#6017](https://github.com/thedotmack/claude-mem/pull/6017) · [#6296](https://github.com/thedotmack/claude-mem/pull/6296) |
| **[billion-context](https://github.com/ranxianglei/billion-context)** · 9,373 ★ | 通过源提交逐项核验归属的批量整合。 [#6439](https://github.com/ranxianglei/billion-context/pull/6439) · [#7101](https://github.com/ranxianglei/billion-context/pull/7101) |
| **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** · 32,288 ★ | 维护者整合中另行记录的 1 个作者源提交。 [#6021](https://github.com/milind-soni/OpenMausBot/pull/6021) |
| **[TD-MPC2](https://github.com/nicklashansen/tdmpc2)** · 1,022 ★ | 在转换时保留目标 Q 历史与评估模式。 [`332f19e`](https://github.com/nicklashansen/tdmpc2/commit/332f19e4aba4bffe2dc736f45ea7f7bdc585903a) |

</details>

## 我的项目

为具体工程问题做的小工具。每个项目都附有使用说明，欢迎打开看看、试用，并为对你有用的项目点亮 Star。

<table>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/anti-rea-forge">Anti-REA Forge</a></strong><br><sub>原生软件保护 · v1.4.0</sub></p>
<p>以独立提供的密钥保护原生数据，生成 C++17/OpenSSL 读取代码。另含实验性的 LLVM 18 函数虚拟化与分析器验证记录。</p>
<ul>
<li>外部密钥原生数据</li>
<li>实验性 LLVM 18 方案</li>
</ul>
<p><a href="https://github.com/Afloat16/anti-rea-forge">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/AI-Memory-Book">AI-Memory-Book</a></strong><br><sub>智能体记忆 · v0.13.0</sub></p>
<p>为智能体提供共享的本地记忆，按项目成书、任务成章。主动开启受支持会话的后台采集，通过 MCP 按需召回带出处、长度受限的原文证据，延续先前工作。</p>
<ul>
<li>主动开启后台采集</li>
<li>带出处的 MCP 召回</li>
</ul>
<p><a href="https://github.com/Afloat16/AI-Memory-Book">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/research-to-fix">Research to Fix</a></strong><br><sub>研究工作流</sub></p>
<p>研究相似故障，将适用方案映射到本地代码并验证修复。连同来源和前后对照证据保存案例。</p>
<ul>
<li>来源可追溯诊断</li>
<li>本地适用性核对</li>
</ul>
<p><a href="https://github.com/Afloat16/research-to-fix">查看项目 · Star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/modeldock">ModelDock</a></strong><br><sub>三维与 CAD · v0.2.0</sub></p>
<p>本地预览、对齐和比较网格与点云。支持超过 5 GiB 的二进制 PLY/STL 采样预览，并导出比较报告。</p>
<ul>
<li>多模型比较</li>
<li>5+ GiB 采样预览</li>
</ul>
<p><a href="https://github.com/Afloat16/modeldock">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/jev-mcp">Jev MCP</a></strong><br><sub>MCP 工具 · v0.5.0</sub></p>
<p>通过四个 MCP 工具，将 TypeSafe Jev 建议接入有限选项、路由和风险判断，并提供多款编码客户端安装器。</p>
<ul>
<li>四个 stdio 工具</li>
<li>显式有限选项</li>
</ul>
<p><a href="https://github.com/Afloat16/jev-mcp">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/bag-timeline-audit">Bag Timeline Audit</a></strong><br><sub>机器人</sub></p>
<p>检查 ROS 2 SQLite 或 MCAP 记录中的时间间隔、倒退和重复，并在确认共同时钟后比较不同话题。</p>
<ul>
<li>SQLite 与 MCAP</li>
<li>整数纳秒时间戳</li>
</ul>
<p><a href="https://github.com/Afloat16/bag-timeline-audit">查看项目 · Star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/llm-handshake">LLM Handshake</a></strong><br><sub>大模型接口 · 0.1.0</sub></p>
<p>逐项检查 OpenAI 兼容接口的流式输出、工具调用和结构化输出。先预览请求，再比较网关或模型升级前后的报告。</p>
<ul>
<li>七项专项检查</li>
<li>请求预览</li>
</ul>
<p><a href="https://github.com/Afloat16/llm-handshake">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/recontrail">ReconTrail</a></strong><br><sub>摄影测量</sub></p>
<p>检查照片质量，在 CPU 上重建稀疏三维几何，并分享可离线打开的交互报告。</p>
<ul>
<li>采集质量诊断</li>
<li>CPU 稀疏重建</li>
</ul>
<p><a href="https://github.com/Afloat16/recontrail">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/tf-route-audit">TF Route Audit</a></strong><br><sub>机器人</sub></p>
<p>检查导出的 TF 记录与原生 URDF 中的环路、断连和边冲突，并根据观测时间范围查询路径。</p>
<ul>
<li>原生 URDF 输入</li>
<li>拓扑诊断</li>
</ul>
<p><a href="https://github.com/Afloat16/tf-route-audit">查看项目 · Star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/sse-toolcall-audit">SSE Toolcall Audit</a></strong><br><sub>大模型接口</sub></p>
<p>从保存的 SSE 流中重组并行工具调用，检查结束标记、JSON 参数及与已保存最终响应的一致性。</p>
<ul>
<li>两类 API 格式</li>
<li>并行调用重组</li>
</ul>
<p><a href="https://github.com/Afloat16/sse-toolcall-audit">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/pose-convention-bridge">Pose Convention Bridge</a></strong><br><sub>三维几何</sub></p>
<p>转换 OpenCV/OpenGL 坐标轴与世界到相机、相机到世界位姿，校验刚体变换并导出 Nerfstudio 格式。</p>
<ul>
<li>COLMAP 与 TUM 输入</li>
<li>刚体变换校验</li>
</ul>
<p><a href="https://github.com/Afloat16/pose-convention-bridge">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/colmap-model-audit">COLMAP Model Audit</a></strong><br><sub>三维几何</sub></p>
<p>检查 COLMAP 文本模型的相机字段、互相引用的轨迹及视图连接图的连通性，还可核对图像路径与模型重叠。</p>
<ul>
<li>只读模型检查</li>
<li>双向轨迹校验</li>
</ul>
<p><a href="https://github.com/Afloat16/colmap-model-audit">查看项目 · Star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/tooltrace-audit">Tooltrace Audit</a></strong><br><sub>智能体工作流</sub></p>
<p>分析保存的执行轨迹，定位重叠重试、重复尝试与未匹配结果。可为自己的工具调用接入可选记录器。</p>
<ul>
<li>执行与对话轨迹</li>
<li>重试重叠检查</li>
</ul>
<p><a href="https://github.com/Afloat16/tooltrace-audit">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/debate-direction">Debate Direction</a></strong><br><sub>智能体工作流</sub></p>
<p>让两个智能体提出、质疑并迭代方案，将异议、未决分歧和下一步验证保留在可审阅报告中。</p>
<ul>
<li>持续提案与质疑</li>
<li>问题台账</li>
</ul>
<p><a href="https://github.com/Afloat16/debate-direction">查看项目 · Star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/ai-dev-steward">StewardCheck</a></strong><br><sub>编码工作流 · 0.2.0 Alpha</sub></p>
<p>固定任务起点，按约定范围检查改动，并让测试记录对应其实际检查的文件状态。</p>
<ul>
<li>任务范围检查</li>
<li>工作区指纹</li>
</ul>
<p><a href="https://github.com/Afloat16/ai-dev-steward">查看项目 · Star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/agent-action-notifier">Agent Action Notifier</a></strong><br><sub>智能体工作流 · v0.2.0</sub></p>
<p>将明确的工作流事件转为排队发送的邮件或桌面通知，追踪待处理请求、重试，并在发送中断后恢复。</p>
<ul>
<li>SQLite 发件队列</li>
<li>邮件与桌面渠道</li>
</ul>
<p><a href="https://github.com/Afloat16/agent-action-notifier">查看项目 · Star →</a></p>
</td>
</tr>
</table>

我通常会先隔离症状、明确边界、补充回归测试，并让结果可检查。[六个领域工具](https://github.com/Afloat16/research-to-fix/blob/main/docs/DEMAND_REVIEW.md#validation-for-this-release)在记录的发布版本中有 **67 项本地测试、36 组通过的 OS/Python CI 组合**。这些是实验性诊断与转换工具，各仓库均说明适用范围。

<details>
<summary><b>全部 16 个项目：Stars 与默认分支 commits</b></summary>

截至 **2026-12-21**，按 stars 降序，同星按仓库 commit 数降序排列。这里的 commits 是各仓库默认分支可达的历史提交数（含 merge commits），不是个人作者提交数。完整来源与版本见[项目记录](docs/PROJECTS.md)。

| 项目 | ★ | 默认分支 commits | 主要语言 |
|---|---:|---:|---|
| [Anti-REA Forge](https://github.com/Afloat16/anti-rea-forge) | [18](https://github.com/Afloat16/anti-rea-forge/stargazers) | [40](https://github.com/Afloat16/anti-rea-forge/commits/main/) | Python |
| [AI-Memory-Book](https://github.com/Afloat16/AI-Memory-Book) | [5](https://github.com/Afloat16/AI-Memory-Book/stargazers) | [1,114](https://github.com/Afloat16/AI-Memory-Book/commits/main/) | Python |
| [Research to Fix](https://github.com/Afloat16/research-to-fix) | [3](https://github.com/Afloat16/research-to-fix/stargazers) | [95](https://github.com/Afloat16/research-to-fix/commits/main/) | Python |
| [COLMAP Model Audit](https://github.com/Afloat16/colmap-model-audit) | [3](https://github.com/Afloat16/colmap-model-audit/stargazers) | [4](https://github.com/Afloat16/colmap-model-audit/commits/main/) | Python |
| [StewardCheck](https://github.com/Afloat16/ai-dev-steward) | [2](https://github.com/Afloat16/ai-dev-steward/stargazers) | [11](https://github.com/Afloat16/ai-dev-steward/commits/main/) | Python |
| [Debate Direction](https://github.com/Afloat16/debate-direction) | [2](https://github.com/Afloat16/debate-direction/stargazers) | [8](https://github.com/Afloat16/debate-direction/commits/main/) | Python |
| [Agent Action Notifier](https://github.com/Afloat16/agent-action-notifier) | [2](https://github.com/Afloat16/agent-action-notifier/stargazers) | [6](https://github.com/Afloat16/agent-action-notifier/commits/main/) | Python |
| [ModelDock](https://github.com/Afloat16/modeldock) | [2](https://github.com/Afloat16/modeldock/stargazers) | [6](https://github.com/Afloat16/modeldock/commits/main/) | TypeScript |
| [Pose Convention Bridge](https://github.com/Afloat16/pose-convention-bridge) | [2](https://github.com/Afloat16/pose-convention-bridge/stargazers) | [4](https://github.com/Afloat16/pose-convention-bridge/commits/main/) | Python |
| [Jev MCP](https://github.com/Afloat16/jev-mcp) | [1](https://github.com/Afloat16/jev-mcp/stargazers) | [50](https://github.com/Afloat16/jev-mcp/commits/main/) | TypeScript |
| [LLM Handshake](https://github.com/Afloat16/llm-handshake) | [1](https://github.com/Afloat16/llm-handshake/stargazers) | [6](https://github.com/Afloat16/llm-handshake/commits/main/) | Python |
| [Bag Timeline Audit](https://github.com/Afloat16/bag-timeline-audit) | [1](https://github.com/Afloat16/bag-timeline-audit/stargazers) | [5](https://github.com/Afloat16/bag-timeline-audit/commits/main/) | Python |
| [ReconTrail](https://github.com/Afloat16/recontrail) | [1](https://github.com/Afloat16/recontrail/stargazers) | [5](https://github.com/Afloat16/recontrail/commits/main/) | Python |
| [SSE Toolcall Audit](https://github.com/Afloat16/sse-toolcall-audit) | [1](https://github.com/Afloat16/sse-toolcall-audit/stargazers) | [5](https://github.com/Afloat16/sse-toolcall-audit/commits/main/) | Python |
| [TF Route Audit](https://github.com/Afloat16/tf-route-audit) | [1](https://github.com/Afloat16/tf-route-audit/stargazers) | [5](https://github.com/Afloat16/tf-route-audit/commits/main/) | Python |
| [Tooltrace Audit](https://github.com/Afloat16/tooltrace-audit) | [1](https://github.com/Afloat16/tooltrace-audit/stargazers) | [5](https://github.com/Afloat16/tooltrace-audit/commits/main/) | Python |

</details>

---

[项目指南](https://github.com/Afloat16/research-to-fix/blob/main/docs/PROJECTS.zh-CN.md) · [需求研究](https://github.com/Afloat16/research-to-fix/blob/main/docs/DEMAND_REVIEW.md) · [项目数据](docs/PROJECTS.md) · [贡献记录](docs/CONTRIBUTIONS.md)






