# 上游项目、官方手册与工程依据

本索引集中记录 CLI-First Decision 所涉及工具、运行时和工程原则的一手资料。它不是“安装清单”：**是否可用、实际参数和真实行为，以当前机器/会话的版本、二进制帮助、MCP schema 和项目锁定版本为准**。

## 1. 资料使用规则

1. **先确定实际版本**：检查 `command -v <tool>`、`<tool> --version`、项目 lockfile/package manifest、MCP server version 和部署 commit。
2. **使用版本匹配的资料**：优先当前已安装版本对应的 release/tag/manual。主分支文档可能描述未发布行为；不能直接套用。
3. **规范和官方手册优先**：语言/协议规范、项目官方仓库、官方 API 手册和 release notes 优先于博客、搜索摘要和第三方教程。
4. **schema 优先于记忆**：MCP 工具以当前宿主实际注册的 input schema 为准；PTC 以当前注入的 `tools:sdk` 和 DSH 对应版本为准。
5. **帮助文本优先于旧命令示例**：参数存在版本差异时，执行本机 `--help` 或 `man`，并做最小无副作用验证。
6. **记录不确定性**：项目仓库 main、release tag、已安装构建不一致时，记录各自 commit/version；不把未经验证的参数写成稳定契约。
7. **没有权威资料就明说**：不能把名称相似的其他工具文档当作来源，也不能推断本机 PATH alias 的实现来源。

## 2. DSH / DeepSeek Harness：PTC、工具 SDK 与执行管线

### 官方项目与源码入口

- [DeepSeek Harness 源码仓库](https://github.com/deepseek-ai/deepseek-harness) — DSH 项目本体；检查实际安装构建对应的 tag/commit。
- [包目录总览](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md) — 包职责和目录导航。
- [工具注册/执行管线：`@deepseek-ai/dsh-tools` 中文 README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/README.zh.md) · [English](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/README.md) — native/PTC presentation、工具 schema、策略、调用生命周期、取消和并发安全约定。
- [官方工具目录（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/tool-catalog.zh.md) — 当前工具名称、参数 schema、说明和源码归属；包含 `run_code` 的真实输入定义。
- [PTC executor package 文档（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tool-executor-ptc/README.zh.md) · [English](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tool-executor-ptc/README.md) — PTC schema、SDK 呈现、子调用调度、并发上限、输出与已知限制。
- [PTC SDK 生成入口](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/src/ptc.ts) · [TypeScript 类型 renderer](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/src/ts-types.ts) · [Python 类型 renderer](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tools/src/py-types.ts) — 从源码核实生成语言和类型投影。
- [PTC runtime 抽象契约（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/ptc-runtime/ptc-runtime/README.zh.md) · [English](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/ptc-runtime/ptc-runtime/README.md) — runtime language、request/result、sandbox descriptor 和 provider 边界。
- [官方 Node PTC runtime 文档（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/ptc-runtime/ptc-runtime-node/README.zh.md) · [English](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/ptc-runtime/ptc-runtime-node/README.md) — 当前 Node provider 的执行模式、沙箱后端、超时、输出和 V8 heap 限制。
- [实验性 Python PTC runtime](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/experimental/ptc-runtime-python) · [中文 README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/experimental/ptc-runtime-python/README.zh.md) — Python provider；当前为显式组合的实验包，没有已发布 profile 默认启用，且文件隔离能力不同于已发布 Node provider。
- [模块依赖图](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/module-graph.md) — 核验当前 PTC runtime、Node provider、sandbox 和 executor 的真实包边界。
- [PTC dispatcher implementation](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tool-executor-ptc/src/ptc.ts) — 活跃 runtime language、额外上下文转发、绑定失败/取消与 drain 行为；对照对应行号和当前 commit 核验。
- [并行工具调用实现说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/.agents/notes/implemented/feature/2026-07-10-parallel-tool-call-execution.md) — 并发调度的实现背景；以当前代码/schema 为最终准据。
- [PTC Runtime 开发者文档](https://deepseek-harness.github.io/deepseek-harness/en/reference/subsystems/ptc-runtime) — runtime request/result、provider、sandbox facts 和错误分类。
- [工具目录在线文档](https://deepseek-harness.github.io/deepseek-harness/en/reference/tool-catalog) — 发布文档入口；版本敏感细节应回到已安装 commit 的仓库源码。

### 已从当前官方工具文档核实的 PTC 契约

- PTC 模式对模型公开 `run_code` 入口和由当前运行时语言生成的 SDK；其它工具通过程序内的 `tools.<name>(args)` 绑定访问。**不要绕开 PTC 调用模式，直接假设每个 MCP 工具都能作为模型顶层工具调用。**
- 当前工具目录中 TypeScript `run_code` schema 的必填字段是 `code` 与 `description`；程序体是异步 TypeScript 函数体，支持顶层 `await` / `return`，只允许可擦除类型语法。运行时/schema 变更时以注入说明为准。
- SDK 语言取决于加载的 `ctx.ptcRuntime.language` 和已注册 renderer。`dsh-tools` 当前包含 TypeScript 与 Python SDK renderer；已发布 Node provider 执行 TypeScript，Python provider 位于实验性 package，需显式组合。PTC presentation 按 Agent 统一，不能在同一 Agent 内假设不同工具分别使用 Native/PTC；不能把某次会话的 TS 声明当成所有 PTC preset 的永久约定。
- 当前 `@deepseek-ai/dsh-tool-executor-ptc` 文档给出的 `maxParallelSubCalls` 默认值为 10；设为 1 可串行执行，必须为正整数。根 `run_code` 调用本身是 exclusive；该值限制每个程序内部并行安全的嵌套调用数。它是该 DSH 版本的配置默认值，不应硬编码成所有运行时的固定上限。
- `Promise.all` 只表达程序端的并发意图。工具定义的参数敏感 parallel/exclusive 分类和执行 scheduler 决定是否真正重叠；未知工具 fail-closed 为 exclusive。连续 parallel calls 可组成有界 pool，exclusive 调用形成单独屏障；不支持按兄弟调用之间资源冲突作关系型判断，因此可能冲突的写入应串行化。工具主体必须遵守 `exec.signal` 合作式取消；中止后等待已启动工作清理，但不会撤销已经完成的副作用。
- PTC 程序内的 canonical binding 对象值只存在于本次执行环境，不能从 Session replay 还原，且没有字节数上限；但这**不代表子调用不留审计记录**。DSH 会持久化 `tool/ptc-dispatch-start` 与 `tool/ptc-dispatch` log-only 事件：包含工具名、JSON-normalized 参数，以及渲染后的结果内容、`isError`、可选 presentation metadata 和结构化错误；这些事件不重新注入模型 transcript。外层 `run_code` 程序和可见结果也按 Session 事件规则记录。参见 [PTC dispatch event types](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/tool-executor-ptc/src/types.ts) 与 [Session persistence catalog](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/persistence-catalog.zh.md)。中间 binding 值仍没有字节数上限，可能耗尽进程/worker 内存。`maxMessageBytes` 约束控制消息、待处理 binding 参数字节和排队控制写入，不是中间返回对象图总内存上限；`maxOutputBytes` 约束 Node provider 序列化 logs 与完成值/诊断预算。只取需要字段、分块/流式处理并及时释放大结果。
- 当前 Node runtime 的 `timeoutMs` 默认 120,000 ms、上限 600,000 ms，并纳入嵌套工具与审批等待；它是经过时间 deadline，不是 CPU 时间计量。
- 当前 Node provider 有三种 `executionMode`：`per-call`（默认，每次使用新进程执行 async function body）；`vm-script`（通过 `node:vm` Script 执行，默认 `scriptPersistence: false`，设为 `true` 才按 owner 保留上下文）；`persistent-in-memory`（按 Agent/owner 保留 Node REPL）。Script context 本身不是安全边界；三种模式都服从 provider 选择的文件 sandbox policy。当前 README 示例默认值包括 `timeoutMs: 120000`、`maxTimeoutMs: 600000`、`maxOutputBytes: 67108864`、`maxOldGenerationSizeMb: 512`、`maxMessageBytes: 134217728`、`maxPendingCalls: 128`。其中 maxOutputBytes 是序列化 logs + completion/diagnostic 的预算；maxOldGenerationSizeMb 只限 V8 old-generation heap；maxMessageBytes 限制单条控制消息、未完成 binding 参数字节和控制写队列。它们均是 Node provider 特定配置，不是 PTC SDK 通用限制，也不能当作全进程 RSS 或任意中间对象图的总内存上限。
- 请求更宽的 `sandbox_permissions` 时需要 `justification` 和审批。要检查 provider 实际报告的 sandbox enforcement/facts；不能把 `isolation` 一词当成 OS 级安全保证，也不能把 sandbox policy 扩权理解为永久授权。
- 子调用失败按真实错误对象处理（例如 `ToolCallError` 的 `toolName`）；外层程序异常与工具调用异常需要区分。执行失败不自动回滚此前副作用，不自动重放非幂等调用；重试前核对实际状态。

**运行原则**：当前会话注入的 `tools:sdk` / tool schema > 安装版本对应的 DSH 官方文档与源码 > 本文摘要 > 模型记忆。开发预览版本可能存在 breaking changes；更新 DSH 后重新核验。

## 3. T-Auto/dsh-ops：DSH 原生文件、Bash 与 PTC API

### 上游项目与版本

- [T-Auto/dsh-ops 官方仓库](https://github.com/T-Auto/dsh-ops) — DSH 原生工具插件；可用性由安装版本、preset、作用域和工具 schema 决定。
- [使用指南](https://github.com/T-Auto/dsh-ops/blob/main/docs/使用指南.md) · [English usage](https://github.com/T-Auto/dsh-ops/blob/main/docs/usage.md) — 安装、preset、工具发布和 CLI 命令。
- [组件参考](https://github.com/T-Auto/dsh-ops/blob/main/docs/组件参考.md) — Native/PTC 工具、参数、安全和结果契约。
- [当前 Bash tool schema](https://github.com/T-Auto/dsh-ops/blob/main/src/shells/tool.ts) · [参数与超时常量](https://github.com/T-Auto/dsh-ops/blob/main/src/shells/constants.ts) — 核验 `timeoutMs`、BASH_ARGUMENTS 与实际 timeout 上界；不要仅凭旧组件参考推断当前参数。
- [PTC SDK 按需加载](https://github.com/T-Auto/dsh-ops/blob/main/docs/PTC按需加载.md) · [English](https://github.com/T-Auto/dsh-ops/blob/main/docs/ptc-sdk-loading.md) — `ops_load_sdk` 选择、下一轮发布和权限边界。
- [文件批量操作](https://github.com/T-Auto/dsh-ops/blob/main/docs/文件批量操作.md) · [English](https://github.com/T-Auto/dsh-ops/blob/main/docs/file-batching.md) — `ops_read_files`、revision、分页和部分结果。
- [运维 CLI 源码](https://github.com/T-Auto/dsh-ops/blob/main/bin/dsh-ops.mjs) · [package.json](https://github.com/T-Auto/dsh-ops/blob/main/package.json) · [Changelog](https://github.com/T-Auto/dsh-ops/blob/main/docs/CHANGELOG.md)。

本次读取的上游 `main` 中，package 版本标注为 `0.5.7`；这是仓库检出版本，不代表本机安装必然运行该版本。通过实际插件 manifest/package metadata 和会话 schema 确认部署版本。

### 按 preset 发布工具

| DSH preset | 文件/命令路由 |
|---|---|
| Standard / Cordis | 常驻 `ops_inspect_local_file`、`ops_glob`、`ops_grep`；`ops_read_files` / `ops_result` 等可按需发现 |
| Minimal | 无常驻文件工具基线；通过动态 discovery 激活 Native 工具 |
| PTC / OPS-PTC | 使用 `run_code` 和当前类型化 SDK；通过 `ops_load_sdk` 加载高级 API |

### 工具和参数速查

| 工具 | 作用与边界 |
|---|---|
| `ops_inspect_local_file` | 有界 UTF-8 文本行或 hex；目录交给 glob/grep |
| `ops_read_files` | 一次读取 1–32 个文件范围；每个文件独立错误、状态与续读 |
| `ops_glob` | glob 模式数组；`!pattern` 可排除 |
| `ops_grep` | 单个 Rust regex；有界结果与分页；不是 AST |
| `ops_replace` | 字面文本（非 regex）跨文件替换；先 dry-run；写入校验 revision/CAS |
| `ops_edit_file` | 单文件 1–100 段原子编辑；需准确 `expectedRevision`；非跨文件事务 |
| `ops_bash` | 通用 Bash；短命令 `command`，长脚本 `script_path`；受 DSH OS sandbox |
| `ops_batch` | 经预检/审计/恢复的 copy、move、remove |
| `ops_result` | 有界结果引用、分页和释放 |
| `ops_load_sdk` | PTC-only；为下一轮请求加载 1–5 个 API，不执行文件操作 |

- `ops_glob.pattern` 是字符串数组，`ops_grep.pattern` 是单一 regex 字符串，`ops_replace.pattern` 是字面字符串。
- Native `ops_glob` / `ops_grep` 默认跳过点前缀目录；需要隐藏目录时传 `includeHidden: true`（默认 `false`）。即便启用，仍排除 `node_modules`、`target`、`.venv`、`.git` 与 `.dsh-ops` 内务项，且不跟随 symlink、junction、reparse point。
- 固定文件操作受凭据围栏及当前授权控制。read-only 会话拒绝替换（包括 dry-run）；写入使用 CAS/revision 与原子发布。Bash/`run_code` 受 OS sandbox，失败不得裸执行。
- PTC 文件、batch、result API 的失败可能作为 Outcome 值返回；检查状态、错误码、覆盖信息和副作用状态。Bash 返回 foreground/background/promoted；副作用未知时不得自动重放。

### PTC SDK 与长任务

PTC 模型入口是 `run_code`。先读取当前 `tools:sdk`、`ctx.ptcRuntime.language` 与 schema；需要 API 时用 `tools.ops_load_sdk({ tools: ['grep', 'read_files'] })` 请求准确名称，一次 1–5 个。成功 Outcome 的 `data.nextTurn: true` 表示 API 在当前步骤提交后的下一轮模型请求发布；当前冻结 SDK 快照不能立即使用新 API。加载器不执行文件操作、不授予权限。除 `result` 的特定隐式加载例外外，API 仍受 allowedTools 和运行时权限约束。

`ops_bash` 当前源码的超时字段为 `timeoutMs`（毫秒），默认 120,000 ms。当前上游 `main` 的 `src/shells/constants.ts` 将 `MAX_BASH_TIMEOUT_MS` 定义为 2,147,483,647 ms，而组件参考和 troubleshooting 文档仍写 600 秒；应以已安装版本的实际 schema/源码为准，不要跨版本硬编码上限。当前源码的 `BASH_ARGUMENTS` 不含 `run_in_background`；只有实际运行时 schema 声明它且宿主 jobs 服务可用时才使用后台模式，否则运行有界前台命令。不要使用已移除的旧后台组件名称：`ops_run`、`ops_run_background`、`ops_job_output`、`ops_job_list`、`ops_job_kill`。

### MCP 工具和安全边界

FastCtx 官方 README 当前列出九个同级 MCP 工具：

| 工具 | 官方定义的职责 |
|---|---|
| `inspect_local_file` | 读取受支持文件；支持批量文本读取与分页 |
| `grep` | 搜索单文件或目录树的内容 |
| `glob` | 按路径模式发现文件 |
| `replace` | 机械批量替换；支持 dry-run、候选集冻结和并发变更保护 |
| `run` | 前台执行 Bash |
| `run_background` | 启动后台 Bash 任务 |
| `job_output` | 查看后台任务状态/新增输出 |
| `job_kill` | 终止后台任务进程树 |
| `job_list` | 找回运行中或已保留的任务 |

适用边界：

- `inspect_local_file` 的批量文本读取支持 1–32 个文件；`grep`/`glob` 的搜索并行度默认使用 OS 报告的可用并行度、上限 16。它限制单个搜索请求的有效 worker 数，不是 CPU affinity 或整机 governor。
- **不要混淆 `grep` 与 `glob` 的过滤规则**：v0.2.6 `grep` 默认尊重 `.gitignore` 与 `.ignore`，会搜索隐藏文件，但排除 `.git` 和二进制文件；`glob` 的 `filter_mode: "ignore"` 只尊重普通 `.ignore`，隐藏文件和 `.git` 都可见，且不会读取 `.gitignore`、`.git/info/exclude` 或 global Git ignore。`glob` 要排除这些目录时必须显式使用负 pattern。
- v0.2.6 `replace` 默认最大输入文件/替换结果大小为 256 MiB，可配置为 64 MiB–4 GiB；候选文件数有 10,000 上限。提升文件上限会增加内存耗尽风险；写入前先 dry-run，实际写入仍会重新校验候选文件版本。
- `run` 在无 TTY 的 Bash 环境中执行，默认 timeout 为 120,000 ms、上限 240,000 ms；输出超出预算会截断。需要完整日志时重定向到文件并用 `inspect_local_file` 分页读取。
- `run_background` 无 timeout，由独立监督进程管理；任务存活不依赖 MCP server/session。v0.2.6 将任务输出追加到持久日志文件，不使用 8 MiB 环形缓冲；`job_output` 只窗口化展示最近输出和首段，并报告跳过的行区间，完整日志可用返回路径读取。终态记录没有 TTL，超出用户存储配额时才从最旧终态开始回收；默认存储配额 1,024 MiB，运行中任务不会被回收。
- 文件工具默认发布；Bash/job 工具是否可见取决于 FastCtx 的 Bash terminal 设置及宿主配置，不能假设每台机器都已启用。
- 官方 README 说明 FastCtx server 继承宿主进程本地权限。MCP server 的文件权限边界不应被误认为宿主应用自身 sandbox 的边界。
- `replace` 的 dry-run、候选集冻结、原子替换、CAS 校验、编码/BOM/行尾保留等语义，以已安装版本的 schema/实现为准。
- `run` 在 Windows 使用 Git Bash；POSIX shell 写法仍要考虑 Git Bash/MSYS 路径参数转换。
- 后台任务可跨 FastCtx server/session 留存；使用返回的 job id 查询状态，不能假设前台调用结束就终止后台进程。

## 5. Context7 文档检索

Context7 是库/框架文档检索索引，不是 CLI 运行依赖，也不能替代官方原始文档。

### 使用流程

Context7 是可选的文档检索工具，**不是 DSH 本地运行时依赖，也不需要为运行 FastCtx 而安装**。当前会话若确实提供 Context7 工具，检索第三方库/框架时优先使用它。

1. 仅当当前会话工具列表实际提供 Context7 时才调用；先用 `resolve_library_id` 搜索准确项目名和查询主题。
2. 根据名称匹配、来源声誉、文档覆盖、相关性选择 library ID；用户指定版本或项目锁定版本时，优先选择对应版本 ID。
3. 再用 `query_docs` 检索一个明确主题；跨主题分开查询。不得跳过 resolve 步骤，也不得猜 ID。
4. 阅读返回的来源 URL 和适用版本，打开官方手册/仓库原文核验关键 API、默认值、限制和弃用状态；如果 Context7 结果与锁定版本不符，以锁定版本的一手资料为准。
5. 将 Context7 用于快速发现相关段落、用法和可能遗漏的选项；性能/安全/兼容性关键结论至少回到项目官方文档、规范或源码验证。
6. Context7 不可用、未索引项目或缺少目标版本时，直接搜索并打开官方文档/仓库。不要因此假装 Context7 已查询，也不要要求用户安装插件才能继续。

本次已实际检索的示例 ID（仅供识别，不作为永久 ID 保证）：

- jq：`/jqlang/jq` — 官方 jq 手册/项目索引。
- ripgrep：`/burntsushi/ripgrep` — 上游源码与指南。
- GNU Bash：`/websites/gnu_software_bash_manual_html_node` — GNU Bash 手册索引。
- FastCtx：`/yc-duan/fastctx` — Context7 中可检索的 FastCtx 文档索引；版本敏感行为仍以安装版本对应的官方 release/tag 和 schema 为准。

Context7 检索到的 jq/ripgrep/Bash 行为须按目标版本复核：jq `--slurp` 会把所有输入聚合为数组；对 JSONL/多个顶层 JSON 值使用 `inputs` 时加 `-n`，例如 `jq -n 'inputs | select(.level == "error")' events.jsonl`，否则 jq 的隐式首个输入可能先被消费。单个超大 JSON 文档则评估 `--stream`，不要把 `inputs` 当作等价替代。ripgrep 默认读取 `.rgignore`、`.ignore`、`.gitignore` 过滤规则，忽略隐藏文件和二进制文件，默认不跟随 symlink；规则优先级以当前官方 GUIDE 和安装版本为准。Bash pipeline 默认状态是最后一条命令的状态，启用 `set -o pipefail` 后为最右侧失败命令的状态。实际行为仍应按本机版本复核。

## 6. Shell、POSIX 与 Windows Git Bash

- [Microsoft `cmd` command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd) · [`echo`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/echo) · [`set`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set) — CMD 参数、元字符、环境变量和括号/引号语义。
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) — Bash 自身语法、扩展、参数展开、重定向和执行语义；Bash 不等于纯 POSIX `sh`。
- [POSIX.1-2024 / The Open Group Base Specifications Issue 8](https://pubs.opengroup.org/onlinepubs/9799919799/) — POSIX Shell Command Language 与标准工具的可移植基线。
- [Git for Windows Technical Overview](https://gitforwindows.org/technical-overview.html) — Git for Windows 使用 MSYS2 子集并提供 Git Bash。
- [Git for Windows](https://gitforwindows.org/) — 官方安装、组件与环境入口。
- [MSYS2 Filesystem Paths](https://www.msys2.org/docs/filesystem-paths/) — Unix/Windows 路径转换、argv/environment 自动转换、`MSYS2_ARG_CONV_EXCL` 的参数前缀排除规则和 `cygpath`；跨原生 Windows 程序边界时必须注意。
- [PowerShell about_Character_Encoding](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_character_encoding) — Windows PowerShell 5.1 与 PowerShell 7+ 的文件编码、默认值和 `$OutputEncoding`。
- [PowerShell about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) · [Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy) — policy scope、precedence、Group Policy 覆盖和 Bypass 的安全语义。
- [Windows setx command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setx) — 新进程生效、变量引用展开和 1,024 字符写入上限。
- [Windows maximum path length](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation) — 长路径要同时满足系统开关和应用 manifest opt-in；旧工具仍可能受限。
- [MSYS2 Overview](https://www.msys2.org/wiki/MSYS2-introduction/) — MSYS POSIX 兼容层与 MinGW 原生 Windows 二进制的差别。

在 DSH/FastCtx 里写 Bash 时，需分别核对：调用端 shell、FastCtx 版本、Git Bash/MSYS 版本、目标 CLI 的原生/ MSYS 构建类型。路径转换行为不能只凭字符串外观推断。

## 7. 命令行工具的官方手册/项目仓库

| 工具 | 权威文档 / 上游项目 | 使用时特别核验 |
|---|---|---|
| `sg` / ast-grep | [CLI Reference](https://ast-grep.github.io/reference/cli) · [源码仓库](https://github.com/ast-grep/ast-grep) | `sg --help`、语言 parser、配置发现、rewrite/test 子命令；结构搜索不要退化成宽泛正则 |
| `rg` / ripgrep | [上游 GUIDE.md](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) · [源码仓库](https://github.com/BurntSushi/ripgrep) | ignore 规则、隐藏文件、symlink、glob、编码、`-z` 和预处理行为 |
| `fd` | [源码与手册](https://github.com/sharkdp/fd) | `fd --help`、ignore/filter 选项、NUL 输出与路径边界 |
| `sd` | [源码与用法](https://github.com/chmln/sd) | 正则语法、stdin/文件行为、in-place/预览方式；不要把它用于 AST 改写 |
| `jq` | [jq 1.8 Manual](https://jqlang.org/manual/) | 安装版本手册；注意 `--slurp` 会把全部输入收集成数组，可能显著增加内存 |
| `yq` | [Mike Farah yq 文档](https://mikefarah.gitbook.io/yq) · [源码仓库](https://github.com/mikefarah/yq) | 区分 Mike Farah yq 与 Python/kislyuk 等同名工具；版本、表达式和输入格式 |
| `curl` | [curl Documentation](https://curl.se/docs/) · [Everything curl](https://everything.curl.dev/) | HTTP status、重定向、超时、TLS、代理、退出码和响应体；`-f`/重试行为要按需求选择 |
| `zstd` | [CLI README](https://github.com/meta/zstd/blob/dev/programs/README.md) · [zstd manual](https://facebook.github.io/zstd/zstd_manual.html) · [源码仓库](https://github.com/meta/zstd) | 压缩格式/参数/多线程与解压内存；流式场景使用 `-d -c` |
| `duckdb` | [CLI Overview](https://duckdb.org/docs/current/clients/cli/overview) · [源码仓库](https://github.com/duckdb/duckdb) | CLI 与 SQL 引擎版本；输入读法、外部文件扫描、内存预算和临时目录 |
| `difft` / Difftastic | [Difftastic Manual](https://difftastic.wilfred.me.uk/) · [源码仓库](https://github.com/Wilfred/difftastic) | 语法 parser 支持范围和配置；结构化 diff 是审阅辅助，不替代测试 |
| `delta` | [Delta Manual](https://dandavison.github.io/delta/) · [源码仓库](https://github.com/dandavison/delta) | 它是 Git diff 的展示/pager 工具，不改变 diff 语义，也不负责证明变更正确 |
| `just` | [Just Programmer's Manual](https://just.systems/man/en/) · [源码仓库](https://github.com/casey/just) | 查当前项目 `justfile`、recipe 参数和 dotenv/shell 设置；不能假定仓库已有 recipe |
| `fzf` | [官方源码与 README](https://github.com/junegunn/fzf) | 交互式 TTY 行为；脚本无 TTY 时使用 `--filter` 或其他非交互路径 |
| `bat` | [官方源码与 README](https://github.com/sharkdp/bat) | pager/theme/config 与非 TTY 输出；程序处理优先原始文件读取，不解析彩色展示 |
| `tokei` | [官方源码与 README](https://github.com/XAMPPRocky/tokei) | 语言检测、ignore 行为和统计口径；行数不是性能/质量指标 |
| `mcp2cli` | [官方 Usage Guide](https://mcp2cli.dev/docs/usage-guide/) · [官方源码](https://github.com/mcp2cli/source-code) | 动态发现的 MCP tools/resources/prompts、schema、transport/config；只用已配置的 server，不能臆造 bake 名称 |

### 非标准 Git 辅助命令

`git-tar`、`git-dos2unix`、`git-which` 不是 Git 核心子命令的通用标准接口。它们可能是本机安装包、Git-for-Windows 附加组件、个人 wrapper 或 PATH shim 提供的可执行程序。

- 使用前先运行 `command -v <name>`，再读取其 `--help`、版本、真实路径和包管理器归属。
- 不把某台机器上的行为写成其他 DSH/FastCtx 环境的普遍事实。
- 未能追溯来源时，退回通用 POSIX/Git 工具并标注差异。

## 8. 编程规则、性能分析与工程原则的原始依据

这些原则大多是工程启发式，不是强制标准。链接用于查看原始作者/规范/工具的定义；项目仍需结合实际约束做判断。

- [The Pragmatic Programmer — 20th Anniversary Edition](https://books.pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) — DRY、正交性、可逆性、资源管理、调试、算法速度等工程实践。
- [DRY chapter excerpt by Dave Thomas & Andy Hunt](https://media.pragprog.com/titles/tpp20/dry.pdf) — DRY 原始语义是避免重复表达同一知识，不是消灭所有相似代码。
- [Richard Gabriel — Worse Is Better](https://www.dreamsongs.com/WorseIsBetter.html) — 该设计理念的作者原文。
- [John Gall — Systemantics](https://books.google.com/books/about/Systemantics.html?id=WnJQAAAAMAAJ) — Gall's Law 的原始著作来源；法律式表述属于经验观察。
- [Gene Amdahl, 1967 paper](https://doi.org/10.1145/1465482.1465560) — 并行化总收益受到串行部分限制的原始论文。
- [Google Benchmark User Guide](https://github.com/google/benchmark/blob/main/docs/user_guide.md) — 重复测量、复杂度、统计和自定义内存测量接口。
- [Node.js Performance Measurement APIs](https://nodejs.org/api/perf_hooks.html) — Node `perf_hooks`、PerformanceObserver、mark/measure 等 API。
- [Node.js CLI profiling options](https://nodejs.org/api/cli.html) — `--cpu-prof`、`--heap-prof`、`--max-old-space-size` 等运行时诊断/资源参数；以当前 Node 版本为准。
- [Linux perf record manual](https://man7.org/linux/man-pages/man1/perf-record.1.html) — Linux 硬件/软件性能事件采样和 profile。
- [Python tracemalloc](https://docs.python.org/3/library/tracemalloc.html) — Python 分配跟踪；仅用于 Python runtime。
- [C4 Model](https://c4model.com/)、[AWS ADR process](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) — 架构图和决策记录；详见 [ARCHITECTURE-DESIGN.md](ARCHITECTURE-DESIGN.md)。

## 9. GitHub CLI、Context7 CLI 与 Agent Skills

### GitHub CLI 与官方 Agent Skill

- [GitHub CLI 官方仓库](https://github.com/cli/cli) — GitHub 维护的命令行工具，当前支持 GitHub.com、Enterprise Cloud 和受支持版本的 Enterprise Server。
- [GitHub CLI Manual](https://cli.github.com/manual/) — 每条命令的当前参数、退出码和平台差异；以已安装 gh --help / --version 为最终执行依据。
- [gh auth status](https://cli.github.com/manual/gh_auth_status) · [gh api](https://cli.github.com/manual/gh_api) — 当前 host/account、认证来源、REST/GraphQL 请求和分页。
- [gh skill](https://cli.github.com/manual/gh_skill) · [gh skill install](https://cli.github.com/manual/gh_skill_install) — 从 GitHub 仓库搜索、预览、安装、更新和发布 Agent Skills。该命令组当前标注为 Preview，必须先核验本机版本及 --help。
- [GitHub CLI 官方 gh skill](https://github.com/cli/cli/blob/trunk/skills/gh/SKILL.md) — 官方给 coding agent 的 JSON 输出、分页、仓库定向、search/list 与 gh api 使用模式。

### Context7 官方 CLI 与技能

- [Context7 CLI 官方文档](https://context7.com/docs/clients/cli) — ctx7 search、library、docs、安装、Node.js 要求、认证、JSON 输出和 setup。
- [Context7 官方源码仓库](https://github.com/upstash/context7) — 核对 CLI 与 MCP 的实现和发布版本。
- [Context7 CLI 官方技能](https://github.com/upstash/context7/blob/master/skills/context7-cli/SKILL.md) — ctx7 文档检索、Skills 管理和 Context7 配置。
- [Context7 官方 find-docs 技能](https://github.com/upstash/context7/blob/master/skills/find-docs/SKILL.md) — resolve library ID → query docs 的标准工作流。
- [Context7 CLI 文档命令参考](https://github.com/upstash/context7/blob/master/skills/context7-cli/references/docs.md) — search、library、docs、版本 ID、query 质量和 JSON 管道行为。

### Agent Skills 通用规范与验证

- [Agent Skills Specification](https://agentskills.io/specification) — SKILL.md frontmatter、目录结构、渐进式披露、引用文件与验证规则。
- [Agent Skills 规范源码](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx) — 规范的可审阅源文件。
- [skills-ref validator](https://github.com/agentskills/agentskills/tree/main/skills-ref) — 官方参考验证工具；用 skills-ref validate <skill-directory> 检查 frontmatter 和目录命名约束。

### 使用边界

Context7 是文档索引，不是官方真相来源；gh skill / ctx7 skills 的检索结果也不是安全审查。先定位官方来源，再读取原始 SKILL.md、引用文档和脚本；检查版本与许可证。gh skill 当前为 Preview，CLI 语法和可用性必须按本机版本确认。

## 10. 最终核验清单

- [ ] 已确认机器/会话实际可见的工具名称和 schema。
- [ ] 已确认 CLI binary/version/path，而不是只依据 PATH alias 名称。
- [ ] 文档版本与已安装工具版本匹配。
- [ ] DSH PTC 使用当前生成 SDK；未硬编码旧工具名、语言或并发上限。
- [ ] dsh-ops preset、Native/PTC 工具发布状态与当前 schema 已核验。
- [ ] FastCtx 仅在 dsh-ops 能力缺失时作为第二选择；版本与 README/release tag 对齐，尤其复核 glob/replace/shell 行为。
- [ ] 所有需要非交互执行的命令都在无 TTY 条件下验证。
- [ ] 对性能/内存敏感路径用 profiler/benchmark 证据，而不是宣传数字或主观感觉。
- [ ] GitHub CLI 认证 host/account、目标仓库和最小权限已核验，且未泄露 token。
- [ ] Context7 的目标 library ID/version 已解析，关键事实已回到官方原文核验。
- [ ] 安装任何 Agent Skill 前已预览来源、脚本、副作用和许可证。


## 11. DSH PTC 生命周期、文件写入与声明式配置

### dsh-ops

- [PTC progressive SDK loading](https://github.com/T-Auto/dsh-ops/blob/main/docs/PTC%E6%8C%89%E9%9C%80%E5%8A%A0%E8%BD%BD.md) — allowedTools、alwaysLoaded、two-step next-turn loading、resident API 和 PTC scope。
- [PTC publication implementation](https://github.com/T-Auto/dsh-ops/blob/main/src/publication/ptc.ts) — pending/selected、step/end commit、attach/detach、presentation revision、policy refusal。
- [PTC capability registry](https://github.com/T-Auto/dsh-ops/blob/main/src/capabilities/registry.ts) · [PTC config](https://github.com/T-Auto/dsh-ops/blob/main/src/ptc/config.ts) — API inventory、resident/loadable classification 与配置校验。
- [File contracts](https://github.com/T-Auto/dsh-ops/blob/main/docs/file-contracts.md) — write/edit expectedRevision、explicit absent creation、CAS、replace 的独立版本核验语义。
- [File batching guide](https://github.com/T-Auto/dsh-ops/blob/main/docs/%E6%96%87%E4%BB%B6%E6%89%B9%E9%87%8F%E6%93%8D%E4%BD%9C.md) — 多文件分页、逐文件 complete/nextOffset/error、读取预算和覆盖状态。
- [Preset generation](https://github.com/T-Auto/dsh-ops/blob/main/docs/presets.md) · [PROVENANCE.md](https://github.com/T-Auto/dsh-ops/blob/main/docs/PROVENANCE.md) · [sync generator](https://github.com/T-Auto/dsh-ops/blob/main/scripts/sync-preset-ops-ptc.mjs) — generated fragment 的 source、允许差异、hash 和 --check。

### DeepSeek Harness

- [Filesystem observation policy (Chinese)](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/fs/fs-observation-policy/README.zh.md) — tools.write/edit 的 read-before-mutation 与 stale-version 规则；确认目标 composition 是否实际挂载该插件。
- [Filesystem subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/filesystem.zh.md) — 文件系统 capability、provider、工具与策略边界。
- [Profiles and bundles](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) — profile bundle、profile/home/CLI patches 与 preset plugins 的 overlay 顺序和整行 config 替换。
- [Tool registration scopes](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/tools.zh.md) — agent scope tool shadowing、registry schema 与执行器注册边界。
- [Deprecated executor selector source](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-tool-presentation/src/index.ts) · [package metadata](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-tool-presentation/package.json) · [migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md) — 根据旧 selector 的真实 apply 行为迁移到直接挂载 Native/PTC executor。

Context7 library resolution 能帮助定位 Harness 的官方文档；当前检索未返回可直接索引的 dsh-ops library，因此 dsh-ops 的行为结论以其 GitHub 源码和 docs 为准。Context7 不是运行时 schema，也不替代目标安装版本核验。

## dsh-ops v0.5.8 / DSH 0.3.0-rc.2 snapshot (verified 2026-12-15)

- [dsh-ops v0.5.8 GitHub Release](https://github.com/T-Auto/dsh-ops/releases/tag/v0.5.8) — published 2026-12-14; compatibility is limited to DSH 0.3.0-alpha.1 / 0.3.0-rc.1 / 0.3.0-rc.2 and Node ^24.22.3 || >=26.13.1. Do not assume a 0.2.x installation can take this release.
- Distribution caveat: as of 2026-12-15 the GitHub Release/tarball exists but npm dsh-ops latest remains 0.5.7; verify actual package source and version rather than extrapolating from main or release tags.
- [Component reference](https://github.com/T-Auto/dsh-ops/blob/main/docs/component-reference.md) · [configuration reference](https://github.com/T-Auto/dsh-ops/blob/main/docs/configuration-reference.md) — single-row bundle, current preset modes, publication switches, PTC disclosure policy and custom integrations.
- [PTC SDK loading](https://github.com/T-Auto/dsh-ops/blob/main/docs/ptc-sdk-loading.md) · [PTC outcomes](https://github.com/T-Auto/dsh-ops/blob/main/docs/ptc-outcomes.md) — distinguish ordinary PTC loader and OPS-PTC JSON directory; pending/selected activation, Outcome status, scope and next-step visibility.
- [File contracts](https://github.com/T-Auto/dsh-ops/blob/main/docs/file-contracts.md) · [search coverage](https://github.com/T-Auto/dsh-ops/blob/main/docs/search-coverage.md) — exact SHA-256 CAS, absent creation, replace's independent per-file compare, partial effects, scan completeness vs page completeness and continuation validity.
- [Presets and OPS-PTC catalog](https://github.com/T-Auto/dsh-ops/blob/main/docs/presets.md) · [PROVENANCE](https://github.com/T-Auto/dsh-ops/blob/main/docs/PROVENANCE.md) · [generator](https://github.com/T-Auto/dsh-ops/blob/main/scripts/sync-preset-ops-ptc.mjs) — generated patch ownership and catalog behavior.
- [DSH 0.3 ToolRegistry roots migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/docs/upgrade-guide/v0.2.3-alpha.2/tool-registry-roots/guide.zh.md) — replaces older ToolExecutor roots and APIs.
- [FastCtx releases](https://github.com/yc-duan/fastctx/releases) · [FastCtx npm](https://www.npmjs.com/package/fastctx) — npm stable 0.2.6 vs GitHub prerelease 1.0.1-beta.32 (2026-12-07); do not conflate.
 
### Retrieval method

Context7 was queried first for current DeepSeek Harness documentation and returned the official Harness library. The dsh-ops repository itself did not resolve to a dedicated Context7 library in this research; its contracts were therefore checked against the maintained T-Auto/dsh-ops GitHub documentation, source files and release tag. Exa was used for semantic discovery and to fetch known official GitHub release/docs and npm pages. These references remain discovery aids: inspect the installed DSH version, the resolved dsh-ops package, actual registry scope and tool schema before acting.
