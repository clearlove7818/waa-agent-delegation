# waa-agent-delegation
<!-- doc-vibe-map
角色与主权：单篇（全仓唯一结果母本）；唯一维护全局基线与当前状态、跨端受控子代理委派与多子代理协作边界、仓库结构、安装回退及现役防重踩红线；维护流程与验证清单归属 MAINTAINING.md，协作与安全报告归属 CONTRIBUTING.md 与 SECURITY.md
结构与冷热：双区止步线；上半区为面向产品与项目负责人的业务视图，下半区为研发与跨会话 AI 查阅的技术契约、唯一基线槽 #baseline 与文末倒序演进节
维护自检：写前重读磁盘最新稿；上半区零代码字面量、路径、配置键、提交号、版本号与跳转链；改标题直刷同树链接、仅基线槽留 <a id>；外链沉底、纯结果自包含
-->
本规范用于治理主会话在已经决定委派子代理后的完整流程，以一套统一规则同时适配 Codex、Claude Code、Agy 与 OpenCode 四大客户端。

它按改动风险与判断深度自动分层，将权限审查、交付边界与多子代理协作收口在同一语义源，确保方向拍板、结果验收与最终责任始终留在主会话。

English overview: A cross-platform delegation governance skill for Codex, Claude Code, Agy, and OpenCode that activates only after a primary agent chooses to delegate, enforcing risk-tiered task packets, permission and scope gates, multi-subagent isolation boundaries, and primary-agent verification without transferring final accountability.

## 治理范围与排除边界

本规范只在主会话已经确认需要委派子代理时启用，聚焦受控执行、证据验收与风险收口，绝不越界替主会话做业务决策或自动扩权。

- 只治理已选定的真实委派，不因任务复杂或提及协作词汇就强行拆分，也不替代主会话判断任务方向与最终取舍。
- 不自动激活具名角色：任何具名专家或评审角色都必须由用户在当前任务中明确点名或授权选用，绝不因角色可见、可用或领域匹配而自行启用。
- 不自动启动独立评估或优化循环：独立评估与多轮打磨是单独授权的分支，不会因高风险、低评价或评审角色在线而自动触发。
- 不扩大权限且不转移最终责任：子代理只能在既定边界内作业，验收、整合与对外沟通责任始终由主会话承担，且子代理不得自行再派发其他子代理。
- 不篡改本机客户端配置：本仓库不内置安装脚本，也不会自动修改 Codex、Claude Code、Agy 或 OpenCode 的本地设置与共享链接。

## 风险分层委派与角色边界

每次真实委派只能选定一种执行角色，按改动风险与判断复杂度匹配对应的轻重流程，避免简单只读核对套用沉重仪式，也防止高风险写入与专家判断跳过开工前确认。

| 执行角色 | 适用场景 | 是否需开工前握手 | 核心边界与产出形式 |
| --- | --- | --- | --- |
| 只读快审工友 | 按明确规则或检查清单开展的只读核查、信息抽取与盲审分析，无外部影响 | 可省略，改用单轮合并回执 | 严禁写文件、起进程或发外部请求；一轮交付任务绑定信息、待核假设、微调说明与可核查结论 |
| 状态变更执行工友 | 涉及文件修改、配置调整、命令执行、范围尚有歧义或失败成本较高的明确任务 | 必须先握手，确认通过后开工 | 开工前复述目标、排除范围、读写与发布边界并列出未核假设，完工后逐项核销并按实回报完成度 |
| 临时领域专家 | 需要非机械式专业判断的架构审查、规则评估或专项分析，不建立持久人设 | 必须先握手，无论任务大小 | 随任务附带一次性临时专家契约，仅在当前交付物版本内给出专业判断，任务结束即失效且不得修改标准 |
| 授权具名角色 | 用户在当前任务中明确点名或书面授权选用且记录在案的固定具名角色 | 必须先握手并复核授权依据 | 点名不附带任何新增权限，不得自行再派子代理或转交产物归属，完工后仍由主会话核验与整合 |

## 四端统一的多子代理协作模式

当任务需要同时或接力调度多名子代理时，四大客户端遵循同一套多子代理协作边界，将「上下文是否隔离」与「执行是否并发」分开治理，优先复用主会话一次性采集的共享快照，避免多名工友重复扫库消耗额度。

- **隔离盲审**：面向多视角独立评审，主会话只提供原始诉求、共享快照与各自独立视角，要求提交初稿前彼此不可见，交卷时如实标注实际达成的隔离等级（严格私密隔离、共享讨论板软隔离或单人降级自查）。
- **主控单次快照分片**：面向大范围只读核查或模块级并行修改，由主会话先完成一次全仓勘察并切分互不重叠的目标清单，各工友只读写各自锁定范围或独立工作区副本，杜绝多人并发改同一文件。
- **非对称独立证伪**：面向高风险交付且配额充足的场景，预留一名未参与初稿产出的干净工友专门挑刺，逐条核查行号证据、漏洞定级是否夸大以及遗漏反例，用独立核验替代无新增事实的空转辩论。
- **诚实隔离边界**：串行客户端按顺序逐个开启干净私密上下文完成盲审，与并发展开同样属于真实上下文隔离，差异只在总耗时而不在独立性；若遇到并发上限为单路且无法确认主会话能否让出请求槽位，则主动停止派发并降级为主会话独立完成加反向自查，绝不把提示词纪律伪装成底层物理限流，也不把共享讨论板协作伪装成严格私密隔离。

---
> 以下为研发、运维与跨会话 AI 查阅的技术契约与维护红线；产品阅读可到此结束。

<a id="baseline"></a>
## 全局基线与当前交接状态

本节为全仓唯一基线槽，汇总主线合并基线、跨端安装同步提示、仓库布局以及已验与未验边界。

- **当前主线基线**：已通过 GitHub **`PR #2`**（`2026-12-24`）合入 [clearlove7818/waa-agent-delegation][repo] `main` 分支（基于上一主线基线 `PR #1` / `main@432086b` 及历史稳定检查点标签 `checkpoint-2026-08-31-post-streamlining` / `8e5c75a` 演进）。本批针对 Agy 真机实跑暴露的 4 项协议与宿主缺口及四端一致项完成修复：在完整骨架与 `R0` 微包中内置行内 `pre_execution_failure_labels` 并将 `Blocked form` 纳入 `references/protocol.md` 与 `references/packet-template.md` 全部 `6/6` 围栏块镜像（凡未将 `references/protocol.md` 列入可读输入的任务包均随包携带，并在协议与模板中明确读前校验，把缺表非递归纯文本兜底与握手后禁止回溯 `Handshake: BLOCKED` 规则直接内置进围栏块）；将单轮合并回执中的 `Definition conflict` 范围严格恢复为常驻定义与权威协议冲突，并明确 Stage-1 `ACCEPTED` 之后、Stage-2 执行前续跑／门禁失败归属 `ACCEPTED / FAILED`（或已有验证交付时的 `ACCEPTED / PARTIAL`）；在 `references/platform-agy-cli.md` 补齐 Agy `/swarm` 仅 `#seq` 指针唤醒下的两阶段精确作用域 `read_board(seqs=[<wakeup-seq>])` 续跑、全拓扑工友围栏（禁用 `swarm` 全子命令含 `fork` 与 `title`、`run_workflow`、`invoke_subagent`、`read_board(status=true)` 与 `swarm_wait(mentions_only=false)`）、行首 `[done]` 抑制与正文免裸 `@` 提及纯文本规范及 `kill` 删前检查与孤儿帮手核验；同步在四端平台映射统一补齐 `CAPABILITY_OUT_OF_SCOPE` 的 `Rules or` 判定口径，并微调 Case 86、新增 Case 87–88 回归用例与夹具。
- **安装同步提示**：远端 `main` 更新后，经 CC Switch 及独立物理安装副本拉取主线即可完成四端同步追平。
- **仓库文件布局（按磁盘核验）**：
  - 根目录：`SKILL.md`（共享语义唯一入口）、`README.md`（本结果母本）、`MAINTAINING.md`、`CONTRIBUTING.md`、`SECURITY.md`、`LICENSE`。
  - `references/`（共 9 份）：`protocol.md`（权威协议）、`packet-template.md`（发包渲染模板）、`multi-subagent.md`（`N >= 2` 多子代理协作）、`platform-compatibility.md`（跨端兼容总览）、`platform-codex.md`、`platform-claude-code.md`、`platform-agy-cli.md`、`platform-opencode.md`（四端按需单选其一）、`evaluation.md`（仅授权独立评估时加载）。
  - `evals/`：`cases.md`（叙事回归用例）、`trigger-cases.json`（机器可读回归夹具）、`fixture_conformance_runner.py`（可证伪结构一致性校验器）与 `evidence/`（历史观测记录）。
  - `agents/openai.yaml`（仅 Codex UI 元数据）。
- **已验范围与未验真实宿主边界**：`references/protocol.md` 对 `references/packet-template.md` 全部 `6/6` 围栏块（`完整任务包骨架`、`R0 只读微包`、`握手接受表单`、`握手／执行前阻断表单`、`单轮合并回执表单`、`完整交付回执表单`）已确认字节一致；全量 `85` 条夹具经 `evals/fixture_conformance_runner.py` `12/12` 项可证伪自检全部通过、零 findings、零 vacuous，且 `doc-vibe-map` 文档门禁与相对链接检查均已实测通过；新增 Case 84–88 及四端真机端到端前向实跑仍标记为 `missing evidence`，留待后续真机验证（绝不以静态校验冒充模型行为通过）。

## 安装、使用与回退

本仓库不内置也不执行安装脚本，通过 CC Switch 分发共享语义源；任何摘要、平台映射或发包渲染与 `references/protocol.md` 冲突时，一律以 `references/protocol.md` 为准。

- **通过 CC Switch 安装**：添加公开仓库根地址 `https://github.com/clearlove7818/waa-agent-delegation` 并选择 `main` 分支（不要包含 `/tree/main`、`/blob/...`、尾部斜杠或文件路径）。CC Switch 在本机 `~/.agents/skills/waa-agent-delegation/` 维护四端共享源，仓库本身不创建或修改该链接。
- **运行时标准链路**：
  1. 确认主会话已决定执行真实委派，且在独立工作流、专业判断、并行收益或独立核验上具备价值。
  2. 选定唯一精确大写 `assembly_type`（`EXECUTION_SUBAGENT`、`TASK_SPECIALIST_SUBAGENT` 或已获当前任务授权的 `NAMED_AGENT`）。
  3. 逐一校验 Rules、当前任务授权与平台权限三道门禁，不借可用能力绕过边界。
  4. 按风险从 `references/packet-template.md` 渲染自包含 TASK-006 任务包（低风险只读 `EXECUTION_SUBAGENT` 可用 `R0`，其余用完整双阶段骨架），仅加载当前宿主对应的 `references/platform-*.md`，并在 `N >= 2` 时加载 `references/multi-subagent.md`。
  5. 执行对应握手与原生续接，在主会话核验全部身份字段、证据与未解风险后再整合；独立评估仅在单独授权时按 `references/evaluation.md` 接入。
- **版本检查点与回退**：Git 历史为唯一演进记录，稳定节点以 `checkpoint-YYYY-MM-DD-<slug>` 注释标签标记。检查提交历史或在不移动 `main` 的前提下基于 `checkpoint-2026-08-31-post-streamlining`（`8e5c75a`）切出恢复分支：

```bash
git log --oneline --decorate
git switch -c restore/<name> checkpoint-2026-08-31-post-streamlining
```

- **许可声明**：本仓库源码公开可见，但未授予任何开源许可证，详见 [LICENSE](./LICENSE)。

## 现役防重踩维护红线

以下六条红线对应当前高发漂移点与协议不可协商底线，任何改稿与审阅均须满足。

1. **协议与模板 `6/6` 围栏块严格字节一致**：`references/protocol.md` 与 `references/packet-template.md` 的全部 6 个对应围栏代码块（`完整任务包骨架`、`R0 只读微包`、`握手接受表单`、`握手／执行前阻断表单`、`单轮合并回执表单`、`完整交付回执表单`）必须同批更新并逐字节核验一致。
2. **三类执行枚举与四类失败标签零漂移**：`assembly_type` 仅允许 `EXECUTION_SUBAGENT`、`TASK_SPECIALIST_SUBAGENT`、`NAMED_AGENT`；执行前根因标签固定为 `BLOCKED`、`MISSING_CAPABILITY`、`CAPABILITY_OUT_OF_SCOPE`、`PLATFORM_PERMISSION_BLOCKED`；`RECORD_CONTRACT_ANOMALY` 仅供已授权评估者在记录存在或已尝试写入后使用，严禁并入通用失败表。
3. **`R0` 严格限于零外部影响的只读 `EXECUTION_SUBAGENT`**：禁止对文件／状态写入、进程／服务启动、外部请求、`TASK_SPECIALIST_SUBAGENT` 或 `NAMED_AGENT` 使用 `R0` 或单轮合并回执；使用 `R0` 时须保留六项身份字段、九类 TASK-006 信息定位与填槽、`required_form_defect_rule` 及合并回执中的 `Taken on faith`、`Filled in` 与 `Handoff`。
4. **零递归子委派与零隐式扩权**：任何子代理均不得再次派发 Agent、子代理、后台任务或并行执行器，也不得转交产物 `owner`；任务包 `forbidden_actions` 缺失该通用底线即属缺陷，须执行前返回 `BLOCKED`。
5. **未实跑行为夹具严守 `missing evidence` 口径**：凡未经真机前向实跑验证的回归夹具，`status` 必须保持 `missing evidence` 且 `evidence` 必须包含 `no forward run of this fixture`；禁止将 `evals/fixture_conformance_runner.py` 的结构校验结果解释为模型行为通过。
6. **单子代理委派跳过 `multi-subagent.md`**：`N = 1` 委派不加载 `references/multi-subagent.md`；仅在 `N >= 2`、盲审、分片或对抗证伪时加载，且遇到 `K = 1` 无法确认主会话让位时必须停止派发、降级为 `SOLO_FALLBACK` 并披露提示词调度仅属协作纪律。

## 演进与防重踩记录

现行规则以前文为准。本节按倒序记录关键演进锚点、改动成因与当批未验边界。

- **2026-12-24 · `PR #2`（基于 `PR #1` / `main@432086b` 合入主线）** → 修复 Agy 真机实跑暴露的 4 项协议与宿主缺口及四端一致项：在完整骨架与 `R0` 微包中内置行内 `pre_execution_failure_labels` 并将 `Blocked form` 纳入 `references/protocol.md` 与 `references/packet-template.md` 全部 `6/6` 围栏块镜像（凡未将 `references/protocol.md` 列入可读输入的任务包均随包携带，并在协议与模板中明确读前校验，把缺表非递归纯文本兜底与握手后禁止回溯 `Handshake: BLOCKED` 规则直接内置进围栏块）；将 `combined_return_form` 中的 `Definition conflict` 范围严格恢复为常驻定义与权威协议冲突，并明确 Stage-1 `ACCEPTED` 之后、Stage-2 执行前续跑／门禁失败归属 `ACCEPTED / FAILED`（或已有验证交付时的 `ACCEPTED / PARTIAL`）；在 `references/platform-agy-cli.md` 补齐 Agy `/swarm` 仅 `#seq` 指针唤醒下的两阶段精确作用域 `read_board(seqs=[<wakeup-seq>])` 续跑、全拓扑工友围栏、`[done]` 抑制与正文免裸 `@` 提及纯文本规范以及 `kill` 删前检查与孤儿帮手核验；同步对齐四端平台映射 `CAPABILITY_OUT_OF_SCOPE` 的 `Rules or` 判定口径，微调 Case 86 并新增 Case 87–88 回归用例与夹具 → **不可回退红线**：凡未将 `references/protocol.md` 列入可读输入的任务包须随包携带行内四类失败标签与 `Blocked form` 以防三类具体失败塌缩为泛化 `BLOCKED`，Stage-1 握手之后禁止回溯宣称 `Handshake: BLOCKED`，Agy `/swarm` 两阶段续跑仅允许精确 `seqs` 作用域读取且全拓扑工友禁用 `swarm` 全子命令／嵌套派发／无界拉取，且 `6/6` 围栏块须持续字节一致；**当批专属未验边界**：Case 84–88 均标 `missing evidence`（无对应夹具的四端真机前向实跑）。
- **2026-12-24 · `PR #1`（基于 `main@ab49b4d` 合入主线）** → 引入紧凑只读 `R0` 微包（含第 6–8 类填槽）与单轮合并回执表单（补齐 Case 54 所需的 `Taken on faith`、`Filled in` 与 `Handoff` 渲染），新增按需加载的 `references/multi-subagent.md` 统一四端三轴隔离、`N / K` 与单轮单调用调度并显式隔离正式独立评估，将 Agy `/swarm` 下沉封装至 `references/platform-agy-cli.md`（含 `mandatory_reply_prefix` 映射），按运行时实际暴露接口校准 OpenCode 映射，升级 `README.md` 为 `doc-vibe-map` 单篇结果母本并补充 Case 84–86 回归夹具 → **不可回退红线**：禁止以 `R0` 弱化写入／专家／具名角色双阶段握手，禁止无用户激活自动启动 `/swarm` 或将其标为 `HARD_ISOLATED`，禁止无仓内证据写死未验平台字段名，且 `5/5` 围栏块须持续字节一致；**当批专属未验边界**：Case 84–86 与四端真机多子代理端到端前向实跑均标 `missing evidence` 留待后续真机验证。
- **2026-08-31 · `checkpoint-2026-08-31-post-streamlining`（`8e5c75a`，含后续文档提交 `ab49b4d`）** → 清理运行时治理冗余与平台发现路径副本，固化单语义入口、四端运行时映射以及检查点回退流程 → **不可回退红线**：保留 `SKILL.md` 单一语义源与四端按需单选映射，不内置安装脚本或持久角色定义；**当批专属未验边界**：该检查点仅通过结构与文档校验，未声明新的四端模型行为前向实跑。

## 关联模块

以下同树相对路径按职责指向全仓现役文档与治理契约，长外链沉底维护。

| 模块 | 说明 |
| --- | --- |
| [SKILL.md](./SKILL.md) | 共享运行时语义入口与主委派循环 |
| [references/protocol.md](./references/protocol.md) | 权威任务包、握手、回执与失败标签协议 |
| [references/packet-template.md](./references/packet-template.md) | 发包与回执渲染模板（与协议 `6/6` 围栏块字节一致） |
| [references/multi-subagent.md](./references/multi-subagent.md) | `N >= 2` 多子代理三轴隔离、`N / K` 调度与三大拓扑 |
| [references/platform-compatibility.md](./references/platform-compatibility.md) | 四端运行时表面与共享加载基线总览（配套 [Codex](./references/platform-codex.md)、[Claude Code](./references/platform-claude-code.md)、[Agy](./references/platform-agy-cli.md)、[OpenCode](./references/platform-opencode.md)） |
| [references/evaluation.md](./references/evaluation.md) | 独立评估与评估优化循环交接契约（仅授权时加载） |
| [MAINTAINING.md](./MAINTAINING.md) | 维护流程、最小改层映射与发布前验证清单 |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | 外部贡献流程与提交规范 |
| [SECURITY.md](./SECURITY.md) | 安全敏感问题报告渠道与边界 |
| [LICENSE](./LICENSE) | 源码可见但未授予开源许可的声明 |

[repo]: https://github.com/clearlove7818/waa-agent-delegation
