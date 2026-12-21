<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/latent-dark.svg?v=57">
  <img src="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/latent-light.svg?v=57" alt="Afloat16 · Large Language Models · Agent memory / Inference / Evaluation" width="100%">
</picture>

<div align="center">

Research tools and upstream engineering · Robotics · 3D reconstruction<br>
Python · TypeScript · C/C++

**[My projects ↓](#projects-i-build)** · [Upstream contributions](#open-source-contributions) · [简体中文](README.zh-CN.md)

</div>

## Open-source contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/counts-dark.svg?v=64">
  <img src="https://raw.githubusercontent.com/Afloat16/Afloat16/main/assets/counts-light.svg?v=64" alt="2,571 verified merged author PRs across 71 upstream repositories; 41 latest verified top-30 positions among direct-merge upstreams with more than 1,000 stars. Updated 2026-12-21. Stars verified 2026-12-21; Of 62 eligible official graphs, 6 were checked on 2026-12-21. The remaining 56 retain their earlier observation dates." width="100%">
</picture>

Updated **2026-12-21** · Stars verified **2026-12-21** · Rankings verified **2026-12-09–2026-12-21** · Upstream lists: **>1,000 stars** · Totals include all verified merged author PRs. [Evidence](docs/CONTRIBUTIONS.md).

### Selected merged contributions

Representative work is selected for technical depth and practical effect across each repository's complete merged history.

| Merged¹ | Project · ★ | Representative engineering | PRs |
|---|---|---|---|
| 2026-11-20 | **[ECC](https://github.com/affaan-m/ECC)**<br>325,797 ★ | Keep provider queues responsive across event loops with safe cancellation, and limit summary parsing to recent turns (10,000→25 JSON decodes in a 10,000-record fixture; identical output). | [#3911](https://github.com/affaan-m/ECC/pull/3911) · [#3963](https://github.com/affaan-m/ECC/pull/3963) |
| 2026-11-16 | **[Claude-Mem](https://github.com/thedotmack/claude-mem)**<br>123,619 ★ | Index lexical ownership and memory replay lookups: a 5,000-class native-parse fixture fell 829.2 → 402.2 ms; 50 old-note replays in a 100,000-row SQLite fixture fell 1,136.405 → 0.461 ms, with matching outputs. | [#6122](https://github.com/thedotmack/claude-mem/pull/6122) · [#6016](https://github.com/thedotmack/claude-mem/pull/6016) |
| 2026-11-30 | **[REA](https://github.com/morluto/rea)**<br>505,697 ★ | Move PNG filter dispatch outside byte loops (29–52% lower warm comparison time in six reported benchmarks) and bound text-line allocations while preserving full counts. | [#11818](https://github.com/morluto/rea/pull/11818) · [#10207](https://github.com/morluto/rea/pull/10207) |
| 2026-12-09 | **[Orca](https://github.com/stablyai/orca)**<br>199,054 ★ | Bound retained Codex rollout text to 256 KiB (reported stress fixture: 5 MiB→≤256 KiB; 24.0→0.85 ms over 40 polls) and preserve UTF-8 across SSH packets with bounded byte capture (reported 1 MB output fixture: 3.24→0.055 ms). | [#50315](https://github.com/stablyai/orca/pull/50315) · [#60857](https://github.com/stablyai/orca/pull/60857) |
| 2026-11-25 | **[Craft Anything](https://github.com/storytold/craft-anything)**<br>54,435 ★ | Bound native data-flow graph construction before decoding (105.389→0.173 ms in a synthetic fixture) and reuse byte-verified evidence (five unchanged refreshes: 256.61→28.55 ms in a development test). | [#1598](https://github.com/storytold/craft-anything/pull/1598) · [#2211](https://github.com/storytold/craft-anything/pull/2211) |
| 2026-12-09 | **[Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**<br>148,700 ★ | Vectorize multimodal RAG projection and keep embedding waits outside the index lock (reported local snapshot for 500 sources at 768 dimensions: 3,427.70→473.48 ms); read video frames in batches of six, reducing reported peak Python allocations by about 90% in a fixture with 60 frames. | [#1460](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1460) · [#1452](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1452) |
| 2026-11-28 | **[COLMAP](https://github.com/colmap/colmap)**<br>13,494 ★ | Preserve requested image crops during undistortion and export; apply FAISS thread limits to vocabulary construction and search, restoring OpenMP settings before rethrowing exceptions. | [#5121](https://github.com/colmap/colmap/pull/5121) · [#5132](https://github.com/colmap/colmap/pull/5132) |

¹ Latest date among the selected PRs in each row. Timing and memory figures come from the corresponding PR's historical test scenarios; ECC's parsing result is an operation count reproduced on 2026-12-02. Workload and validation scope are recorded in the evidence. [Implementation scope and merge commits](docs/CONTRIBUTIONS.md#selected-merges-by-project).

### Latest verified top-30 contributor positions

**41 latest verified Top-30 projects.** ² GitHub Contributors: **All / Commits / default branch**, with observation dates of **2026-12-14–2026-12-21**. Sorted by stars. [Ranking evidence](docs/CONTRIBUTIONS.md#verification-method).

| Project | Upstream ★ | Position² | Merged PRs | Representative engineering |
|---|---:|---:|---:|---|
| **[REA](https://github.com/morluto/rea)** | 505,697 | [#27](https://github.com/morluto/rea/graphs/contributors?all=1) | **[27](https://github.com/morluto/rea/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Move PNG filter dispatch outside byte loops (29–52% lower warm comparison time in six reported benchmarks) and bound text-line allocations while preserving full counts. [#11818](https://github.com/morluto/rea/pull/11818) · [#10207](https://github.com/morluto/rea/pull/10207) |
| **[ECC](https://github.com/affaan-m/ECC)** | 325,797 | [#5](https://github.com/affaan-m/ECC/graphs/contributors?all=1) | **[31](https://github.com/affaan-m/ECC/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Keep provider queues responsive across event loops with safe cancellation, and limit summary parsing to recent turns (10,000→25 JSON decodes in a 10,000-record fixture; identical output). [#3911](https://github.com/affaan-m/ECC/pull/3911) · [#3963](https://github.com/affaan-m/ECC/pull/3963) |
| **[Ponytail](https://github.com/DietrichGebert/ponytail)** | 217,213 | [#6](https://github.com/DietrichGebert/ponytail/graphs/contributors?all=1) | **[2](https://github.com/DietrichGebert/ponytail/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Decode hook stdin as a continuous UTF-8 stream and retain readable subagent usage when individual transcript reads fail. [#1461](https://github.com/DietrichGebert/ponytail/pull/1461) · [#1495](https://github.com/DietrichGebert/ponytail/pull/1495) |
| **[Orca](https://github.com/stablyai/orca)** | 199,054 | [#20](https://github.com/stablyai/orca/graphs/contributors?all=1) | **[56](https://github.com/stablyai/orca/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Bound retained Codex rollout text to 256 KiB (reported stress fixture: 5 MiB→≤256 KiB; 24.0→0.85 ms over 40 polls) and preserve UTF-8 across SSH packets with bounded byte capture (reported 1 MB output fixture: 3.24→0.055 ms). [#50315](https://github.com/stablyai/orca/pull/50315) · [#60857](https://github.com/stablyai/orca/pull/60857) |
| **[Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** | 148,700 | [#3](https://github.com/Shubhamsaboo/awesome-llm-apps/graphs/contributors?all=1) | **[115](https://github.com/Shubhamsaboo/awesome-llm-apps/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Vectorize multimodal RAG projection and keep embedding waits outside the index lock (reported local snapshot for 500 sources at 768 dimensions: 3,427.70→473.48 ms); read video frames in batches of six, reducing reported peak Python allocations by about 90% in a fixture with 60 frames. [#1460](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1460) · [#1452](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1452) |
| **[Claude-Mem](https://github.com/thedotmack/claude-mem)** | 123,619 | [#3](https://github.com/thedotmack/claude-mem/graphs/contributors?all=1) | **[451](https://github.com/thedotmack/claude-mem/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Index lexical ownership and memory replay lookups: a 5,000-class native-parse fixture fell 829.2 → 402.2 ms; 50 old-note replays in a 100,000-row SQLite fixture fell 1,136.405 → 0.461 ms, with matching outputs. [#6122](https://github.com/thedotmack/claude-mem/pull/6122) · [#6016](https://github.com/thedotmack/claude-mem/pull/6016) |
| **[Open Code Review](https://github.com/alibaba/open-code-review)** | 59,704 | [#20](https://github.com/alibaba/open-code-review/graphs/contributors?all=1) | **[7](https://github.com/alibaba/open-code-review/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Keep finding identity fields separate so review-session comparisons distinguish new, resolved and persisting findings without delimiter collisions. [#1955](https://github.com/alibaba/open-code-review/pull/1955) |
| **[Craft Anything](https://github.com/storytold/craft-anything)** | 54,435 | [#1](https://github.com/storytold/craft-anything/graphs/contributors?all=1) | **[272](https://github.com/storytold/craft-anything/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Bound native data-flow graph construction before decoding (105.389→0.173 ms in a synthetic fixture) and reuse byte-verified evidence (five unchanged refreshes: 256.61→28.55 ms in a development test). [#1598](https://github.com/storytold/craft-anything/pull/1598) · [#2211](https://github.com/storytold/craft-anything/pull/2211) |
| **[reverse-skill](https://github.com/zhaoxuya520/reverse-skill)** | 46,628 | [#8](https://github.com/zhaoxuya520/reverse-skill/graphs/contributors?all=1) | **[1](https://github.com/zhaoxuya520/reverse-skill/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Validate case-graph identities, references and local evidence before consolidation writes, preventing ambiguous or invalid knowledge graphs. [#181](https://github.com/zhaoxuya520/reverse-skill/pull/181) |
| **[Claude SEO](https://github.com/AgriciDaniel/claude-seo)** | 36,411 | [#3](https://github.com/AgriciDaniel/claude-seo/graphs/contributors?all=1) | **[67](https://github.com/AgriciDaniel/claude-seo/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Compare Core Web Vitals within matching field-data scopes and keep failed crawls from producing misleading low-risk assessments. [#427](https://github.com/AgriciDaniel/claude-seo/pull/427) · [#431](https://github.com/AgriciDaniel/claude-seo/pull/431) |
| **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | 32,969 | [#6](https://github.com/milind-soni/OpenMausBot/graphs/contributors?all=1) | **[263](https://github.com/milind-soni/OpenMausBot/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Separate MCP stream lifetime from request cancellation and distinguish reverse requests from replies, preserving shared transport correctness. [#5392](https://github.com/milind-soni/OpenMausBot/pull/5392) · [#5393](https://github.com/milind-soni/OpenMausBot/pull/5393) |
| **[DeepFace](https://github.com/serengil/deepface)** | 23,819 | [#2](https://github.com/serengil/deepface/graphs/contributors?all=1) | **[70](https://github.com/serengil/deepface/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Correct Milvus-to-DeepFace distance semantics and serialize shared native detectors to prevent cross-request inference corruption. [#1634](https://github.com/serengil/deepface/pull/1634) · [#1756](https://github.com/serengil/deepface/pull/1756) |
| **[MuJoCo](https://github.com/google-deepmind/mujoco)** | 19,119 | [#21](https://github.com/google-deepmind/mujoco/graphs/contributors?all=1) | **[22](https://github.com/google-deepmind/mujoco/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Restore quintic interpolation for system identification, with regression coverage for polynomial accuracy and endpoint clamping. [#3765](https://github.com/google-deepmind/mujoco/pull/3765) |
| **[Unstructured](https://github.com/Unstructured-IO/unstructured)** | 16,003 | [#19](https://github.com/Unstructured-IO/unstructured/graphs/contributors?all=1) | **[29](https://github.com/Unstructured-IO/unstructured/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Make dense XY-cut projections linear in box count plus axis length, and remove repeated table scans during chunk admission. [#4748](https://github.com/Unstructured-IO/unstructured/pull/4748) · [#4744](https://github.com/Unstructured-IO/unstructured/pull/4744) |
| **[FreeHand](https://github.com/microsoft/FreeHand)** | 13,867 | [#3](https://github.com/microsoft/FreeHand/graphs/contributors?all=1) | **[12](https://github.com/microsoft/FreeHand/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Complete MCP HTTP calls as soon as the matching result arrives, and reject cyclic or incomplete tool pagination instead of silently truncating available tools. [#122](https://github.com/microsoft/FreeHand/pull/122) · [#136](https://github.com/microsoft/FreeHand/pull/136) |
| **[COLMAP](https://github.com/colmap/colmap)** | 13,494 | [#5](https://github.com/colmap/colmap/graphs/contributors?all=1) | **[54](https://github.com/colmap/colmap/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve requested image crops during undistortion and export; apply FAISS thread limits to vocabulary construction and search, restoring OpenMP settings before rethrowing exceptions. [#5121](https://github.com/colmap/colmap/pull/5121) · [#5132](https://github.com/colmap/colmap/pull/5132) |
| **[Kornia](https://github.com/kornia/kornia)** | 12,572 | [#15](https://github.com/kornia/kornia/graphs/contributors?all=1) | **[49](https://github.com/kornia/kornia/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Stabilize small-root quartic solving and parallel line–plane derivatives, preserving usable roots and finite geometry gradients. [#5474](https://github.com/kornia/kornia/pull/5474) · [#5517](https://github.com/kornia/kornia/pull/5517) |
| **[Edge0](https://github.com/Edge0-AI/Edge0)** | 11,242 | [#6](https://github.com/Edge0-AI/Edge0/graphs/contributors?all=1) | **[13](https://github.com/Edge0-AI/Edge0/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Stream safetensors directly into final buffers and bound top-logprob candidate storage by requested count, reducing avoidable inference-tool allocations. [#171](https://github.com/Edge0-AI/Edge0/pull/171) · [#183](https://github.com/Edge0-AI/Edge0/pull/183) |
| **[Denoising Diffusion](https://github.com/lucidrains/denoising-diffusion-pytorch)** | 10,730 | [#9](https://github.com/lucidrains/denoising-diffusion-pytorch/graphs/contributors?all=1) | **[1](https://github.com/lucidrains/denoising-diffusion-pytorch/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve external conditioning and self-conditioning throughout 1D diffusion training, DDPM sampling and DDIM sampling. [#373](https://github.com/lucidrains/denoising-diffusion-pytorch/pull/373) |
| **[SoduWork](https://github.com/mdiri-ai/SoduWork)** | 10,436 | [#8](https://github.com/mdiri-ai/SoduWork/graphs/contributors?all=1) | **[73](https://github.com/mdiri-ai/SoduWork/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Recognize CSS imports separated by comments so website deliveries retain transitive stylesheet and image dependencies. [#457](https://github.com/mdiri-ai/SoduWork/pull/457) |
| **[GestaltX](https://github.com/huami1314/GestaltX)** | 10,043 | [#1](https://github.com/huami1314/GestaltX/graphs/contributors?all=1) | **[44](https://github.com/huami1314/GestaltX/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Recover original device values from matching cache generations and reject identity-changing system writes before backup or mutation. [#65](https://github.com/huami1314/GestaltX/pull/65) · [#67](https://github.com/huami1314/GestaltX/pull/67) |
| **[billion-context](https://github.com/ranxianglei/billion-context)** | 9,584 | [#2](https://github.com/ranxianglei/billion-context/graphs/contributors?all=1) | **[105](https://github.com/ranxianglei/billion-context/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Scan compaction SSE frames in linear time and batch message-body reads, removing repeated stream scans and per-message database queries. [#6579](https://github.com/ranxianglei/billion-context/pull/6579) · [#6733](https://github.com/ranxianglei/billion-context/pull/6733) |
| **[llm.asm](https://github.com/alesha-pro/llm.asm)** | 9,224 | [#3](https://github.com/alesha-pro/llm.asm/graphs/contributors?all=1) | **[50](https://github.com/alesha-pro/llm.asm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Restore checkpoint loading for quantization evaluation, supporting sharded weights and reading only the required embedding rows. [#335](https://github.com/alesha-pro/llm.asm/pull/335) |
| **[ThinkRail](https://github.com/JetBrains/thinkrail)** | 8,632 | [#6](https://github.com/JetBrains/thinkrail/graphs/contributors?all=1) | **[24](https://github.com/JetBrains/thinkrail/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Parse XML roots and terminal control sequences structurally, preventing false SVG classification and preserving notebook text around cancelled or replaced controls. [#1184](https://github.com/JetBrains/thinkrail/pull/1184) · [#1258](https://github.com/JetBrains/thinkrail/pull/1258) |
| **[Linger](https://github.com/simplexai-labs/linger)** | 7,047 | [#10](https://github.com/simplexai-labs/linger/graphs/contributors?all=1) | **[55](https://github.com/simplexai-labs/linger/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Prevent canceled installation jobs from starting, drain pending writes during shutdown, and isolate cancellation across shared region probes. [#291](https://github.com/simplexai-labs/linger/pull/291) · [#282](https://github.com/simplexai-labs/linger/pull/282) |
| **[Argos Translate](https://github.com/argosopentech/argos-translate)** | 6,748 | [#12](https://github.com/argosopentech/argos-translate/graphs/contributors?all=1) | **[3](https://github.com/argosopentech/argos-translate/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Remove exact sentence-leading language tokens before decoding, and key model downloads by package metadata, preventing leaked prefixes and stale archives during upgrades. [#555](https://github.com/argosopentech/argos-translate/pull/555) · [#556](https://github.com/argosopentech/argos-translate/pull/556) |
| **[Atomic Agents](https://github.com/Eigenwise/atomic-agents)** | 6,372 | [#3](https://github.com/Eigenwise/atomic-agents/graphs/contributors?all=1) | **[70](https://github.com/Eigenwise/atomic-agents/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve recursive MCP schemas, reserved field identities and explicitly allowed object extensions through validation and tool transport. [#389](https://github.com/Eigenwise/atomic-agents/pull/389) |
| **[PyTorch Metric Learning](https://github.com/KevinMusgrave/pytorch-metric-learning)** | 6,342 | [#2](https://github.com/KevinMusgrave/pytorch-metric-learning/graphs/contributors?all=1) | **[59](https://github.com/KevinMusgrave/pytorch-metric-learning/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Stabilize NT-Xent against common score shifts and compute VICReg statistics safely under mixed precision, preserving training gradients. [#758](https://github.com/KevinMusgrave/pytorch-metric-learning/pull/758) · [#785](https://github.com/KevinMusgrave/pytorch-metric-learning/pull/785) |
| **[Sandstorm](https://github.com/deeplethe/sandstorm)** | 6,092 | [#4](https://github.com/deeplethe/sandstorm/graphs/contributors?all=1) | **[58](https://github.com/deeplethe/sandstorm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Avoid unnecessary process-group shutdown waits by reaping exited leaders, and bound warmup handshakes with cleanup of failed helper groups. [#478](https://github.com/deeplethe/sandstorm/pull/478) · [#490](https://github.com/deeplethe/sandstorm/pull/490) |
| **[NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** | 5,068 | [#4](https://github.com/NVIDIA/SkillEvaluator/graphs/contributors?all=1) | **[58](https://github.com/NVIDIA/SkillEvaluator/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Keep AST linting iterative for deep valid expressions and reject ambiguous pricing inputs before evaluation budget accounting. [#760](https://github.com/NVIDIA/SkillEvaluator/pull/760) · [#749](https://github.com/NVIDIA/SkillEvaluator/pull/749) |
| **[Flow Matching](https://github.com/facebookresearch/flow_matching)** | 4,888 | [#3](https://github.com/facebookresearch/flow_matching/graphs/contributors?all=1) | **[4](https://github.com/facebookresearch/flow_matching/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Broadcast schedule coefficients per example and keep gradients finite at zero tangent on the sphere. [#93](https://github.com/facebookresearch/flow_matching/pull/93) · [#97](https://github.com/facebookresearch/flow_matching/pull/97) |
| **[Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python)** | 3,643 | [#6](https://github.com/petercorke/robotics-toolbox-python/graphs/contributors?all=1) | **[26](https://github.com/petercorke/robotics-toolbox-python/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Correct operational-space Coriolis dynamics and arbitrary-axis half-turn residuals used by Python and native inverse kinematics. [#793](https://github.com/petercorke/robotics-toolbox-python/pull/793) · [#796](https://github.com/petercorke/robotics-toolbox-python/pull/796) |
| **[RSL-RL](https://github.com/leggedrobotics/rsl_rl)** | 3,209 | [#5](https://github.com/leggedrobotics/rsl_rl/graphs/contributors?all=1) | **[3](https://github.com/leggedrobotics/rsl_rl/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Retain every rollout sample in recurrent and feedforward minibatches, and resume RND exploration schedules consistently from PPO checkpoints. [#240](https://github.com/leggedrobotics/rsl_rl/pull/240) · [#244](https://github.com/leggedrobotics/rsl_rl/pull/244) |
| **[Manifold](https://github.com/elalish/manifold)** | 2,519 | [#4](https://github.com/elalish/manifold/graphs/contributors?all=1) | **[96](https://github.com/elalish/manifold/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Correct rotation range reduction and skip unrequested curvature channels, preserving geometric results while eliminating unnecessary curvature computation. [#1948](https://github.com/elalish/manifold/pull/1948) · [#1981](https://github.com/elalish/manifold/pull/1981) |
| **[Agentes Chat](https://github.com/agentes-chat/agentes-chat)** | 2,422 | [#15](https://github.com/agentes-chat/agentes-chat/graphs/contributors?all=1) | **[5](https://github.com/agentes-chat/agentes-chat/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Validate embedding identities before mapping vectors to text, and reject inconsistent ZIP metadata before archive imports. [#336](https://github.com/agentes-chat/agentes-chat/pull/336) · [#354](https://github.com/agentes-chat/agentes-chat/pull/354) |
| **[OpenSet LLM](https://github.com/opensetlabs/openset-llm)** | 1,944 | [#1](https://github.com/opensetlabs/openset-llm/graphs/contributors?all=1) | **[50](https://github.com/opensetlabs/openset-llm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve GGUF tensor alignment when grafting MTP heads, and validate staged prebuilt engines before replacing working binaries. [#70](https://github.com/opensetlabs/openset-llm/pull/70) · [#72](https://github.com/opensetlabs/openset-llm/pull/72) |
| **[PyPose](https://github.com/pypose/pypose)** | 1,629 | [#16](https://github.com/pypose/pypose/graphs/contributors?all=1) | **[4](https://github.com/pypose/pypose/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Restore the least-squares optimum in SVD rigid alignment by correcting only the weakest singular direction when removing reflections. [#437](https://github.com/pypose/pypose/pull/437) |
| **[Awesome MCP Servers](https://github.com/TensorBlock/awesome-mcp-servers)** | 1,492 | [#9](https://github.com/TensorBlock/awesome-mcp-servers/graphs/contributors?all=1) | **[51](https://github.com/TensorBlock/awesome-mcp-servers/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Register AI-Memory-Book with installation commands, stdio transport and client metadata in the memory-server directory. [#6055](https://github.com/TensorBlock/awesome-mcp-servers/pull/6055) |
| **[RL Games](https://github.com/Denys88/rl_games)** | 1,416 | [#5](https://github.com/Denys88/rl_games/graphs/contributors?all=1) | **[30](https://github.com/Denys88/rl_games/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve the newest replay transitions under oversized batches and include every occupied slot in prioritized sampling. [#384](https://github.com/Denys88/rl_games/pull/384) · [#393](https://github.com/Denys88/rl_games/pull/393) |
| **[Geoopt](https://github.com/geoopt/geoopt)** | 1,112 | [#2](https://github.com/geoopt/geoopt/graphs/contributors?all=1) | **[22](https://github.com/geoopt/geoopt/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Correct canonical Stiefel projection and Cayley curve derivatives so manifold optimization preserves tangent momentum and consistent line-search slopes. [#280](https://github.com/geoopt/geoopt/pull/280) |
| **[skrl](https://github.com/Toni-SM/skrl)** | 1,107 | [#3](https://github.com/Toni-SM/skrl/graphs/contributors?all=1) | **[5](https://github.com/Toni-SM/skrl/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Correct Gaussian policy variance and TRPO KL divergence, restoring the intended sampling scale, likelihoods and trust-region checks. [#467](https://github.com/Toni-SM/skrl/pull/467) · [#469](https://github.com/Toni-SM/skrl/pull/469) |

### More merged upstream work

| Project | Upstream ★ | Position² | Merged PRs | Representative engineering |
|---|---:|---:|---:|---|
| **[t3code](https://github.com/pingdotgg/t3code)** | 106,691 | [—](https://github.com/pingdotgg/t3code/graphs/contributors?all=1) | **[1](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Fix Linear label-edit data loss by expanding the issue-detail label query and preserving labels beyond the default page. [#51269](https://github.com/pingdotgg/t3code/pull/51269) |
| **[vLLM](https://github.com/vllm-project/vllm)** | 99,213 | [—](https://github.com/vllm-project/vllm/graphs/contributors?all=1) | **[1](https://github.com/vllm-project/vllm/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Normalize NumPy embedding byte order before tensor conversion, preserving multimodal values and precision across image and video inputs. [#67479](https://github.com/vllm-project/vllm/pull/67479) |
| **[MiniMind](https://github.com/jingyaogong/minimind)** | 77,607 | [—](https://github.com/jingyaogong/minimind/graphs/contributors?all=1) | **[5](https://github.com/jingyaogong/minimind/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Accumulate LoRA weight updates in FP32 before final FP16 rounding, and keep greedy decoding independent of sampling temperature and filters. [#919](https://github.com/jingyaogong/minimind/pull/919) · [#912](https://github.com/jingyaogong/minimind/pull/912) |
| **[PyTorch Lightning](https://github.com/Lightning-AI/pytorch-lightning)** | 31,535 | [—](https://github.com/Lightning-AI/pytorch-lightning/graphs/contributors?all=1) | **[3](https://github.com/Lightning-AI/pytorch-lightning/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve training weights separately from final averaged weights in checkpoints, and enforce per-loader batch limits during combined iteration so resume restores matching weights and cycling uses only allowed batches. [#22156](https://github.com/Lightning-AI/pytorch-lightning/pull/22156) · [#22161](https://github.com/Lightning-AI/pytorch-lightning/pull/22161) |
| **[Qwen Code](https://github.com/QwenLM/qwen-code)** | 31,502 | [#47](https://github.com/QwenLM/qwen-code/graphs/contributors?all=1) | **[31](https://github.com/QwenLM/qwen-code/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Share immutable transcript pages and return request-correlated callback errors, improving Java session replay efficiency and control-protocol reliability. [#17113](https://github.com/QwenLM/qwen-code/pull/17113) · [#17115](https://github.com/QwenLM/qwen-code/pull/17115) |
| **[LeRobot](https://github.com/huggingface/lerobot)** | 29,599 | [—](https://github.com/huggingface/lerobot/graphs/contributors?all=1) | **[2](https://github.com/huggingface/lerobot/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Apply V-JEPA 2's pairwise RoPE correction to the training predictor, preserving rotation norms and relative-position inner products; retain small rotation vectors through conversion and composition. [#4835](https://github.com/huggingface/lerobot/pull/4835) · [#5159](https://github.com/huggingface/lerobot/pull/5159) |
| **[Promptfoo](https://github.com/promptfoo/promptfoo)** | 28,670 | [#42](https://github.com/promptfoo/promptfoo/graphs/contributors?all=1) | **[11](https://github.com/promptfoo/promptfoo/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Close abandoned A2A response streams and logger clones without waiting for cleanup or replacing the original task result or error. [#12998](https://github.com/promptfoo/promptfoo/pull/12998) |
| **[Haystack](https://github.com/deepset-ai/haystack)** | 27,290 | [—](https://github.com/deepset-ai/haystack/graphs/contributors?all=1) | **[2](https://github.com/deepset-ai/haystack/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Keep pipeline checkpoints reusable across repeated resumes by isolating mutable visit counters from the saved execution state. [#13076](https://github.com/deepset-ai/haystack/pull/13076) |
| **[Recommenders](https://github.com/recommenders-team/recommenders)** | 22,041 | [#47](https://github.com/recommenders-team/recommenders/graphs/contributors?all=1) | **[20](https://github.com/recommenders-team/recommenders/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Keep user-provided columns intact during stratified splitting and honor custom user/item identifiers throughout iterative k-core filtering. [#2419](https://github.com/recommenders-team/recommenders/pull/2419) · [#2389](https://github.com/recommenders-team/recommenders/pull/2389) |
| **[Sentence Transformers](https://github.com/huggingface/sentence-transformers)** | 19,413 | [#35](https://github.com/huggingface/sentence-transformers/graphs/contributors?all=1) | **[6](https://github.com/huggingface/sentence-transformers/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve LambdaLoss/RankNet gradients for strongly misranked pairs with log-space computation, and keep CNN sentence embeddings invariant to padding. [#4116](https://github.com/huggingface/sentence-transformers/pull/4116) · [#4323](https://github.com/huggingface/sentence-transformers/pull/4323) |
| **[CVAT](https://github.com/cvat-ai/cvat)** | 17,326 | [#89](https://github.com/cvat-ai/cvat/graphs/contributors?all=1) | **[2](https://github.com/cvat-ai/cvat/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Prevent the SDK from deleting all annotations when the caller passes an empty list of IDs. [#11488](https://github.com/cvat-ai/cvat/pull/11488) |
| **[CARLA](https://github.com/carla-simulator/carla)** | 14,870 | [#53](https://github.com/carla-simulator/carla/graphs/contributors?all=1) | **[7](https://github.com/carla-simulator/carla/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Support RGB/RGBA texture inputs and partial material updates in CARLA's texture utility. [#10194](https://github.com/carla-simulator/carla/pull/10194) |
| **[LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)** | 14,713 | [—](https://github.com/EleutherAI/lm-evaluation-harness/graphs/contributors?all=1) | **[1](https://github.com/EleutherAI/lm-evaluation-harness/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Count matching SCORE answers by frequency to avoid enumerating every answer pair. [#4597](https://github.com/EleutherAI/lm-evaluation-harness/pull/4597) |
| **[Betaflight](https://github.com/betaflight/betaflight)** | 11,927 | [—](https://github.com/betaflight/betaflight/graphs/contributors?all=1) | **[1](https://github.com/betaflight/betaflight/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Recover S-record payloads correctly and validate lengths, checksums and address ranges before producing flashable DfuSe images. [#15983](https://github.com/betaflight/betaflight/pull/15983) |
| **[OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)** | 10,232 | [#40](https://github.com/OpenRLHF/OpenRLHF/graphs/contributors?all=1) | **[1](https://github.com/OpenRLHF/OpenRLHF/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Normalize consecutive thousands-separated groups in math-reward answers. [#1409](https://github.com/OpenRLHF/OpenRLHF/pull/1409) |
| **[TileLang](https://github.com/tile-ai/tilelang)** | 9,152 | [—](https://github.com/tile-ai/tilelang/graphs/contributors?all=1) | **[1](https://github.com/tile-ai/tilelang/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Allocate benchmark cache-flush buffers on the active CUDA device when no explicit device is provided. [#3357](https://github.com/tile-ai/tilelang/pull/3357) |
| **[openMVG](https://github.com/openMVG/openMVG)** | 6,630 | [#94](https://github.com/openMVG/openMVG/graphs/contributors?all=1) | **[1](https://github.com/openMVG/openMVG/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Restore bearing-aware triangulation cheirality so spherical cameras retain valid observations across both front and rear hemispheres. [#2445](https://github.com/openMVG/openMVG/pull/2445) |
| **[MLxtend](https://github.com/rasbt/mlxtend)** | 5,203 | [#54](https://github.com/rasbt/mlxtend/graphs/contributors?all=1) | **[1](https://github.com/rasbt/mlxtend/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve separate word and emoticon tokens in the text tokenizer, preventing the first extracted emoticon from merging with the final word. [#1207](https://github.com/rasbt/mlxtend/pull/1207) |
| **[Trimesh](https://github.com/mikedh/trimesh)** | 3,779 | [—](https://github.com/mikedh/trimesh/graphs/contributors?all=1) | **[1](https://github.com/mikedh/trimesh/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Apply correspondence weights to the Procrustes covariance, correcting nonuniform-weight rotations while preserving equal-weight fits. [#2618](https://github.com/mikedh/trimesh/pull/2618) |
| **[Geomstats](https://github.com/geomstats/geomstats)** | 1,541 | [#47](https://github.com/geomstats/geomstats/graphs/contributors?all=1) | **[3](https://github.com/geomstats/geomstats/pulls?q=is%3Apr%20author%3AAfloat16%20is%3Amerged)** | Preserve automatic differentiation in symmetric-matrix reconstruction and batch axes in pointwise Jacobians and Hessians. [#2235](https://github.com/geomstats/geomstats/pull/2235) · [#2238](https://github.com/geomstats/geomstats/pull/2238) |

² Same graph settings; per-repository verification dates are recorded in the evidence. `—` means not observed on the displayed contributor list (up to 100) at its recorded check. Graph positions and merged PR counts are separate metrics. Of 62 eligible official graphs, 6 were checked on 2026-12-21. The remaining 56 retain their earlier observation dates.

### Code adopted into the default branch

<details>
<summary><b>Maintainer integrations and cherry-picks · verified attribution</b></summary>

These records track adopted source commits separately from directly merged author PRs. [Complete adoption record and scope](docs/CONTRIBUTIONS.md#other-accepted-work).

| Project · ★ | Adopted work / provenance |
|---|---|
| **[Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python)** · 3,627 ★ | Circular particle-heading estimates and trajectory work. [#883](https://github.com/petercorke/robotics-toolbox-python/pull/883) · [#805](https://github.com/petercorke/robotics-toolbox-python/pull/805) |
| **[Craft Anything](https://github.com/storytold/craft-anything)** · 52,566 ★ | 101 source PRs adopted through 11 maintainer integrations. [#1217](https://github.com/storytold/craft-anything/pull/1217) |
| **[Claude-Mem](https://github.com/thedotmack/claude-mem)** · 122,870 ★ | 17 maintainer rehosts preserving 62 author commits. [#6017](https://github.com/thedotmack/claude-mem/pull/6017) · [#6296](https://github.com/thedotmack/claude-mem/pull/6296) |
| **[billion-context](https://github.com/ranxianglei/billion-context)** · 9,373 ★ | Batch integrations with verified source-commit attribution. [#6439](https://github.com/ranxianglei/billion-context/pull/6439) · [#7101](https://github.com/ranxianglei/billion-context/pull/7101) |
| **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** · 32,288 ★ | One separately credited source commit in a maintainer integration. [#6021](https://github.com/milind-soni/OpenMausBot/pull/6021) |
| **[TD-MPC2](https://github.com/nicklashansen/tdmpc2)** · 1,022 ★ | Preserve target Q history and evaluation mode during conversion. [`332f19e`](https://github.com/nicklashansen/tdmpc2/commit/332f19e4aba4bffe2dc736f45ea7f7bdc585903a) |

</details>

## Projects I build

Small tools for concrete engineering problems. Explore a project, try its examples, and star it if it fits your work.

<table>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/anti-rea-forge">Anti-REA Forge</a></strong><br><sub>Native protection · v1.4.0</sub></p>
<p>Seal native data with independently supplied keys and generated C++17/OpenSSL readers. Explore experimental LLVM 18 function virtualization and recorded analyzer controls.</p>
<ul>
<li>Externally keyed native data</li>
<li>Experimental LLVM 18 profiles</li>
</ul>
<p><a href="https://github.com/Afloat16/anti-rea-forge">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/AI-Memory-Book">AI-Memory-Book</a></strong><br><sub>Agent memory · v0.13.0</sub></p>
<p>Give agents shared local memory, organized as project books and task chapters. Opt in to background capture of supported conversations, then use MCP to recall bounded original evidence with source references when continuing earlier work.</p>
<ul>
<li>Opt-in background capture</li>
<li>Cited MCP recall</li>
</ul>
<p><a href="https://github.com/Afloat16/AI-Memory-Book">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/research-to-fix">Research to Fix</a></strong><br><sub>Research workflow</sub></p>
<p>Research similar failures, map relevant solutions to your code and verify the repair. Save cases with source links and before-and-after evidence.</p>
<ul>
<li>Source-backed diagnosis</li>
<li>Local applicability checks</li>
</ul>
<p><a href="https://github.com/Afloat16/research-to-fix">Explore &amp; star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/modeldock">ModelDock</a></strong><br><sub>3D &amp; CAD · v0.2.0</sub></p>
<p>Preview, align and compare meshes or point clouds locally. Explore sampled binary PLY/STL previews above 5 GiB and export comparison reports.</p>
<ul>
<li>Multi-model comparison</li>
<li>5+ GiB sampled previews</li>
</ul>
<p><a href="https://github.com/Afloat16/modeldock">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/jev-mcp">Jev MCP</a></strong><br><sub>MCP tools · v0.5.0</sub></p>
<p>Bring TypeSafe Jev advice to bounded choices, routing and risk checks through four MCP tools, with installers for multiple coding clients.</p>
<ul>
<li>Four stdio tools</li>
<li>Explicit bounded choices</li>
</ul>
<p><a href="https://github.com/Afloat16/jev-mcp">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/bag-timeline-audit">Bag Timeline Audit</a></strong><br><sub>Robotics</sub></p>
<p>Find timestamp gaps, reversals and duplicates in ROS 2 SQLite or MCAP recordings, then compare topics using an explicitly shared clock.</p>
<ul>
<li>SQLite + MCAP</li>
<li>Integer nanoseconds</li>
</ul>
<p><a href="https://github.com/Afloat16/bag-timeline-audit">Explore &amp; star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/llm-handshake">LLM Handshake</a></strong><br><sub>LLM interfaces · 0.1.0</sub></p>
<p>Probe OpenAI-compatible endpoints for streaming, tool calls and structured output. Preview exact requests and compare reports after a gateway or model upgrade.</p>
<ul>
<li>Seven focused probes</li>
<li>Request preview</li>
</ul>
<p><a href="https://github.com/Afloat16/llm-handshake">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/recontrail">ReconTrail</a></strong><br><sub>Photogrammetry</sub></p>
<p>Check photo quality, reconstruct sparse 3D geometry on a CPU, and share a self-contained interactive report that opens offline.</p>
<ul>
<li>Capture diagnostics</li>
<li>CPU sparse reconstruction</li>
</ul>
<p><a href="https://github.com/Afloat16/recontrail">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/tf-route-audit">TF Route Audit</a></strong><br><sub>Robotics</sub></p>
<p>Check exported TF records and native URDF for cycles, disconnected frames and conflicting edges. Query routes against observed time windows.</p>
<ul>
<li>Native URDF input</li>
<li>Topology diagnostics</li>
</ul>
<p><a href="https://github.com/Afloat16/tf-route-audit">Explore &amp; star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/sse-toolcall-audit">SSE Toolcall Audit</a></strong><br><sub>LLM interfaces</sub></p>
<p>Reassemble parallel tool calls from saved SSE captures and check completion markers, JSON arguments and consistency with a saved final response.</p>
<ul>
<li>Chat Completions + Responses</li>
<li>Parallel-call assembly</li>
</ul>
<p><a href="https://github.com/Afloat16/sse-toolcall-audit">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/pose-convention-bridge">Pose Convention Bridge</a></strong><br><sub>3D geometry</sub></p>
<p>Convert camera poses between OpenCV and OpenGL axes or world-to-camera and camera-to-world forms, with validated transforms and Nerfstudio export.</p>
<ul>
<li>COLMAP + TUM inputs</li>
<li>Rigid-transform checks</li>
</ul>
<p><a href="https://github.com/Afloat16/pose-convention-bridge">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/colmap-model-audit">COLMAP Model Audit</a></strong><br><sub>3D geometry</sub></p>
<p>Audit COLMAP text models for camera-field errors, broken reciprocal tracks and disconnected view graphs, with optional image-path and model-overlap checks.</p>
<ul>
<li>Read-only model checks</li>
<li>Reciprocal track validation</li>
</ul>
<p><a href="https://github.com/Afloat16/colmap-model-audit">Explore &amp; star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/tooltrace-audit">Tooltrace Audit</a></strong><br><sub>Agent workflows</sub></p>
<p>Review saved execution traces for overlapping retries, duplicate attempts and unmatched results. Add the optional recorder around your own tool calls.</p>
<ul>
<li>Execution + conversation traces</li>
<li>Retry overlap checks</li>
</ul>
<p><a href="https://github.com/Afloat16/tooltrace-audit">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/debate-direction">Debate Direction</a></strong><br><sub>Agent workflows</sub></p>
<p>Let two agents propose, challenge and revise a plan. Keep the objections, remaining disagreements and next validation steps in a reviewable report.</p>
<ul>
<li>Persistent proposer + critic</li>
<li>Issue ledger</li>
</ul>
<p><a href="https://github.com/Afloat16/debate-direction">Explore &amp; star →</a></p>
</td>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/ai-dev-steward">StewardCheck</a></strong><br><sub>Coding workflow · 0.2.0 Alpha</sub></p>
<p>Pin a task baseline, inspect edits against the agreed scope and keep test receipts tied to the files they actually checked.</p>
<ul>
<li>Task-scoped Git checks</li>
<li>Workspace fingerprints</li>
</ul>
<p><a href="https://github.com/Afloat16/ai-dev-steward">Explore &amp; star →</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<p><strong><a href="https://github.com/Afloat16/agent-action-notifier">Agent Action Notifier</a></strong><br><sub>Agent workflows · v0.2.0</sub></p>
<p>Turn explicit workflow events into queued email or desktop alerts, with pending-request tracking, retries and recovery after interrupted delivery.</p>
<ul>
<li>SQLite outbox</li>
<li>Email + desktop channels</li>
</ul>
<p><a href="https://github.com/Afloat16/agent-action-notifier">Explore &amp; star →</a></p>
</td>
</tr>
</table>

I isolate the symptom, understand the boundary, write a regression, and make the result inspectable. The [six domain utilities](https://github.com/Afloat16/research-to-fix/blob/main/docs/DEMAND_REVIEW.md#validation-for-this-release) have **67 local tests and 36 passing OS/Python CI combinations** at the recorded release. These are experimental diagnostics and conversion tools; each repository documents its limits.

<details>
<summary><b>All 16 projects: stars and default-branch commits</b></summary>

Snapshot: **2026-12-21**. Sorted by stars, then repository commit count. Commits count reachable default-branch history, including merge commits; they are not personal authored-commit counts. [Sources and versions](docs/PROJECTS.md).

| Project | ★ | Default-branch commits | Main language |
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

[Project guide](https://github.com/Afloat16/research-to-fix/blob/main/docs/PROJECTS.md) · [Demand research](https://github.com/Afloat16/research-to-fix/blob/main/docs/DEMAND_REVIEW.md) · [Project metrics](docs/PROJECTS.md) · [Contribution record](docs/CONTRIBUTIONS.md)






