# DSH dsh-ops 优先、FastCtx 退路与安全边界

本文件定义本地文件、搜索、替换与 Bash 的三层执行路由：**dsh-ops → FastCtx → CLI**。先使用当前会话实际发布的 dsh-ops 能力；仅能力未安装/未发布、动态发现或 SDK 加载不可用、或非 DSH 环境时才进入 FastCtx；FastCtx 不可用或不适配时才进入 CLI。权限、凭据围栏、审批或沙箱拒绝不是能力缺失，不得换工具绕过。

## 1. 决策顺序

1. 确认当前是否为 DSH 会话，并读取实际工具列表、preset、作用域、参数 schema 与权限。
2. 当前会话已发布所需 dsh-ops 工具时直接使用；不要只根据仓库 README 或“工具总表”假设工具可用。
3. 某项能力未发布时，按 preset 检查动态发现或 PTC SDK 按需加载；只有仍然不可用时才评估 FastCtx。
4. 非 DSH 环境，或 dsh-ops 未安装/未发布所需能力且动态发现/SDK 加载不可用时，FastCtx 是第二选择。
5. FastCtx 对该操作不可用或语义不适配时，才使用已安装、参数已核验且获准的 CLI；优先 stdin/stdout 管道和结构化参数。
6. 如果 dsh-ops 因 read-only、credential fence、workspace policy、approval 或 OS sandbox 拒绝操作，停止该操作或调整为获准范围；**不得用 FastCtx、CLI、裸 shell 或其他 MCP 对同一受保护目标重试以规避拒绝。**

## 2. 按 preset 路由

| DSH preset | 默认可见面 | 路由 |
|---|---|---|
| Standard / Cordis | 常驻 `ops_inspect_local_file`、`ops_glob`、`ops_grep`；`ops_read_files`、`ops_result` 等可按需发现 | 先用常驻工具；需要高级能力时查当前发现入口与 schema |
| Minimal | 没有常驻文件工具基线 | 使用当前会话提供的动态 discovery 入口激活所需工具，不假设 Standard/Cordis 工具已注册 |
| PTC / OPS-PTC | 模型侧入口为 `run_code` 与当前注入的类型化 SDK | 读取 `tools:sdk` 和 `ctx.ptcRuntime.language`；高级 API 通过 `ops_load_sdk` 按需加载 |
| 非 DSH / dsh-ops 缺少目标能力 | 不适用 | 先检查 FastCtx；其不可用/不适配时才考虑已安装 CLI/内置工具 |

工具目录里的能力不等于当前会话已获得能力；注册、allowedTools、作用域、权限和 schema 都必须核验。

## 3. Native 工具矩阵与参数语义

| 任务 | dsh-ops 工具 | 关键边界 |
|---|---|---|
| 单文件读取 | `ops_inspect_local_file` | 有界 UTF-8 文本行；二进制查看使用 schema 支持的 hex；目录交给 glob/grep |
| 多文件读取 | `ops_read_files` | 一次提交 1–32 个文件范围；逐文件有独立错误、完成状态和续读位置 |
| 文件发现 | `ops_glob` | `pattern` 是 glob 字符串数组；`!pattern` 表示排除；至少一个正向 pattern；需遍历点前缀目录时传 `includeHidden: true` |
| 内容搜索 | `ops_grep` | `pattern` 是单个 Rust regex 字符串；使用 `glob` 数组缩小范围；需搜索点前缀目录时传 `includeHidden: true` |
| 机械式批量替换 | `ops_replace` | `pattern` 是字面文本而非 regex；先 `dryRun`，写入使用 revision/CAS 与原子替换 |
| 单文件精确编辑 | `ops_edit_file` | 1–100 段编辑；必须提供读取/stat 得到的准确 `expectedRevision`；不是跨文件事务 |
| Bash | `ops_bash` | 短命令用 `command`，长脚本用 `script_path`；受 DSH OS sandbox |
| 文件批操作 | `ops_batch` | 用于其支持的 copy/move/remove plan、run、审计和恢复；不是通用脚本执行器 |
| 结果引用 | `ops_result` | 有界写入、分页、释放；引用是结果读取机制，不是权限来源 |

特别注意以下差别，不可互换：
- `ops_glob.pattern`：字符串数组。
- `ops_grep.pattern`：单个正则字符串。
- `ops_replace.pattern`：字面文本字符串。

Native `ops_glob` / `ops_grep` 默认跳过点前缀目录；需要 `.github`、`.vscode` 等隐藏目录时设置 `includeHidden: true`。该开关只解除隐藏目录剪枝，`node_modules`、`target`、`.venv`、`.git` 仍被排除，symlink、junction、reparse point 不跟随，`.dsh-ops` 内务文件始终隐藏。启用后使用实时遍历而非索引；分页过程中切换开关会使旧 continuation 返回 `SEARCH_STALE`。不要把默认排除的路径说成“全仓库无匹配”。两个工具的 `includeHidden` 参数默认值均为 `false`。

### 完整性证据与零命中

搜索结果按三态汇报：
- **完整**：scan/page 均完成，且没有 skip/error/gap；可使用准确总数。
- **部分**：`RESULT_PARTIAL`、`status: partial`、`scanComplete: false`、`pageComplete: false`、`truncatedBy`、skip reason 或错误均表示覆盖不完整，不能以零条返回表示零匹配。
- **完整无命中**：只有扫描/分页完成、`matchedTotal: 0` 且无跳过/错误候选，才可断言没有结果。只有 `matchedObserved` 是下界，不是总数。

核对 `scanComplete`、`pageComplete`、`matchedTotal`、`matchedObserved`、`truncatedBy` 和 `skipReasons`；读取还需逐文件核对 `complete`、`nextOffset` 与 `error`。Windows 会话路径基于当前 cwd：不要把 `C:/` 盘符根直接当成 `ops_glob` 的工作区搜索根，先检查 cwd 并使用窄的相对路径。

`ops_read_files` 的部分结果必须按两层检查：顶层 `complete` / `pending`，以及每个文件自己的 `complete` / `nextOffset` / `error`。顶层 `pending: 0` 不保证所有文件范围均读完；按回执续读，保留错误与覆盖信息。

## 4. PTC / OPS-PTC：SDK 按需加载

- 模型可见入口是 `run_code`；不要把全部 `ops_*` API 当作可直接顶层调用的模型工具。
- 先读取本轮实际注入的 `tools:sdk`、`ctx.ptcRuntime.language` 和 schema；不能凭记忆假设运行语言或类型声明。
- 缺少高级 API 时，在 `run_code` 中调用准确名称，例如 `tools.ops_load_sdk({ tools: ['grep', 'read_files'] })`。每次请求 1–5 个 API 名称；只传真实、允许且已实现的名称。
- 检查 Outcome 的 `status` 与 `data`。成功时 `data.nextTurn: true` 表示请求的 API 会在当前步骤提交后、下一轮模型请求发布；当前冻结的 SDK 快照不能立即使用新加载的 API。
- `ops_load_sdk` 只影响下一轮工具可见性，不执行文件操作，不授予路径或写入权限。即使加载成功，每次实际调用仍受当前权限检查。
- `result` 存在特定隐式加载例外；不要把它推广成其它 API 可绕过 `allowedTools`。

## 5. Bash、后台任务与失败处理

`ops_bash` 默认超时为 120 秒；当前源码声明的参数名为 `timeoutMs`（毫秒）。只有当前会话 schema 声明该字段时才显式设置，且上限以已安装版本的实际 schema/源码为准。组件参考与当前 `src/shells/constants.ts` 对最大值的描述存在差异，不能跨版本硬编码 600 秒。当前源码的 Bash 参数表不含 `run_in_background`；仅在实际运行时 schema 声明它且宿主 jobs 服务可用时才使用后台模式，否则运行有界前台命令。

读取返回的 `foreground`、`background` 或 `promoted` 状态、stdout/stderr、退出码和 `failure`。Bash 参数错误与执行器不可用也可能以失败值返回，不应只依赖异常捕获。文件工具、`ops_batch` 与 `ops_result` 的 PTC 结果也可能以 Outcome 值返回：区分 `completed`、`partial`、`rejected`、`conflict`、`error`、`unknown`，并检查错误码、覆盖信息、`effectState` 与重试策略。

非幂等命令启动后若副作用未知，先查询任务和目标状态再决定是否恢复；不得自动重放。Bash/`run_code` 沙箱失败时不得降级为裸 shell 或 FastCtx。

## 6. FastCtx：仅作为第二选择

只有 dsh-ops 没有安装、当前 preset/作用域未发布目标工具、动态发现/SDK 加载不可用，或任务运行在非 DSH 环境时，才使用 FastCtx。先检查实际注册工具、`fastctx --version`、二进制来源和 input schema；不要混用稳定版与预览版文档。

截至 2026-11-30，FastCtx 最新稳定 MCP 发布版为 `v0.2.6`（2026-08-23）；最新预览版为 `v1.0.1-beta.30`（2026-11-29，pre-release）。两代工具契约不同，必须按安装版本读取对应 release/tag。

稳定版 v0.2.6 的九个 MCP 工具为：
- 文件：`inspect_local_file`（1–32 文件批量文本读取/分页）、`grep`、`glob`、`replace`。
- Bash/jobs：`run`、`run_background`、`job_output`、`job_list`、`job_kill`。后五项是否可见还取决于 FastCtx Bash terminal 设置及宿主配置。

v0.2.6 的版本敏感语义：
- `grep` 默认遵守 `.gitignore` 与 `.ignore`，搜索隐藏文件，但排除 `.git` 和二进制。
- `glob` 默认的 `filter_mode: "ignore"` 只遵守普通 `.ignore`；隐藏文件与 `.git` 可见，不读取 `.gitignore`、`.git/info/exclude` 或 global Git ignore；需显式负 pattern 排除。
- `replace` 先 dry-run；冻结候选集并计数，写入前再次核对文件版本，采用原子替换并保留编码、BOM、行尾等属性。默认文件/结果大小上限 256 MiB、候选文件最多 10,000；不要无依据提高上限。
- `run` 无 TTY，默认 timeout 120 秒、上限 240 秒；`run_background` 无 timeout，由独立监督进程管理。后台输出写入持久日志，`job_output` 只是窗口化查看，不等于滚动环形日志。
- FastCtx MCP server 继承其自身宿主进程权限，不等于受 DSH OS sandbox 约束的子进程。工具可见或本机可访问不构成授权，也不能替代 DSH 的权限决定。

## 7. CLI 第三层：CLI 与 CLI 运维命令的区分

普通文件/搜索/替换/shell 操作只有在 dsh-ops 与 FastCtx 两层都不可用或不适配时才进入 CLI 层。不要将 CLI 当成绕过任一层权限拒绝的通道。进入 CLI 前检查 binary/version/help、实际 cwd、输入输出和权限；优先结构化 argv 与 NUL-safe 管道，避免 shell 字符串拼接。


dsh-ops 同时包含模型会话中的 Native/PTC 工具与独立运维 CLI `dsh-ops`。两者不是同一组 API：
- Native/PTC API 在会话里按当前 preset、schema 和权限调用。
- 运维 CLI 可用 `dsh-ops help` 查看当前命令；例如 `install --profile`、`status --profile`、`build-ptc`、`ladder`、`disk`、`panel` 等。先核对本机 package 版本与 help，不要把 CLI 子命令误写成模型工具名。
- 当前上游已移除旧 FastCtx 后台组件的 `ops_run`、`ops_run_background`、`ops_job_output`、`ops_job_list`、`ops_job_kill`；旧 profile 中对应组件可能只作空操作警告。不要在新路由中调用这些旧名称。

## 8. 权威资料

- [dsh-ops 使用指南](https://github.com/T-Auto/dsh-ops/blob/main/docs/使用指南.md)
- [dsh-ops 组件参考](https://github.com/T-Auto/dsh-ops/blob/main/docs/组件参考.md)
- [PTC SDK 按需加载](https://github.com/T-Auto/dsh-ops/blob/main/docs/PTC按需加载.md)
- [文件批量操作](https://github.com/T-Auto/dsh-ops/blob/main/docs/文件批量操作.md)
- [FastCtx v0.2.6 README](https://github.com/yc-duan/fastctx/blob/v0.2.6/README.zh-CN.md)
- [FastCtx Releases](https://github.com/yc-duan/fastctx/releases)
- [Context7 FastCtx index](/yc-duan/fastctx)

