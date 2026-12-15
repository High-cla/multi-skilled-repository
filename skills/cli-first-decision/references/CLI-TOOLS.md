# CLI 工具链参考

权威来源与版本策略见 [AUTHORITATIVE-SOURCES.md](AUTHORITATIVE-SOURCES.md)。第三方库/框架文档在 Context7 可用时先 resolve library ID，再 query_docs，并以官方手册和当前版本进行二次核验。

本文件记录 DSH + dsh-ops + FastCtx + CLI 的三级命令路由：**dsh-ops → FastCtx → CLI**。当前 scope 已发布 dsh-ops 能力时优先使用；只有能力缺失/未发布或非 DSH 时进入 FastCtx；FastCtx 也不可用或不适配时才进入 CLI。普通 PTC 的 typed SDK 与 OPS-PTC JSON 目录是两种不同发布面，不得混用。CLI 用于组合、过滤、转换和批处理；任何权限、凭据围栏、审批或沙箱拒绝都不允许通过后续层重试。工具清单不代表所有机器均安装了全部二进制：先核验实际版本和 schema。

## 1. 工具链路由总表

| 场景 | 第一选择 | 具体命令/入口 | 备注 |
|---|---|---|---|
| 本地文件读写、搜索、替换 | DSH dsh-ops Native/PTC | `ops_inspect_local_file`、`ops_glob`、`ops_grep`、按需 `ops_read_files` / `ops_replace` | 先核对当前 preset 与 schema；普通 PTC 与 OPS-PTC 分别用 SDK loader / JSON 目录 |
| Bash 命令 | DSH dsh-ops | `ops_bash` | 短命令用 `command`，长脚本用 `script_path`；服从 DSH sandbox |
| 后台命令 | DSH `ops_bash` + 宿主 jobs | `run_in_background`、`job_output`、`job_kill`（按当前 schema） | 只有 jobs 服务可用时才后台化 |
| FastCtx 第二选择 | FastCtx MCP | `inspect_local_file`、`grep`、`glob`、`replace`、`run`、job 工具 | 仅 dsh-ops 能力缺失/未发布或非 DSH 时使用；不是权限拒绝的退路 |
| CLI 第三层 | fd / rg / sd / jq / yq / curl / shell | 组合、过滤、转换与专用命令 | 仅 FastCtx 不可用/不适配，且 binary/schema/权限已核验时使用 |
| 符号、调用链、架构、影响面 | codebase-memory MCP | `mcp__codebase_memory__*` | 先图谱定位，再检查源码 |
| 结构搜索和结构改写 | ast-grep CLI | `sg` | 路径按 DSH 约定使用 `C:/...` |
| 全文搜索 | ripgrep | `rg` / `rg-search` | 纯文本检索 |
| 文件查找 | fd | `fd` / `fd-find` | 文件名、扩展名、目录 |
| 文本替换 | DSH dsh-ops Native/PTC | `ops_replace`（字面文本） | 非 DSH 或未发布该能力时才用 FastCtx `replace` 或 `sd`；先 dry-run/预览 |
| JSON | jq | `jq` / `jq-query` | 结构化查询和变换 |
| YAML/XML | yq | `yq` | 确认 yq 版本和输入格式 |
| HTTP | curl | `curl` / `git-curl` | 检查状态码、headers、错误体 |
| 模糊过滤 | fzf | `fzf` / `fzf-filter` | 非交互脚本用 `--filter` |
| 代码统计 | tokei | `tokei` | 统计需服务于实际决策 |
| 文件查看 | bat | `bat` | 大文件优先按范围读取 |
| 打包/归档 | tar | `git-tar` | 优先一次性归档，不手工循环打包 |
| 行尾转换 | dos2unix | `git-dos2unix` | 先识别目标文件行尾和编码 |
| 命令定位 | which / command -v | `git-which` | 检查实际 PATH 命令 |
| 压缩数据搜索 | ripgrep / zstd | `rg -z`、`zstd -d -c` | 确认压缩格式和版本 |
| JSONL 聚合 | DuckDB | `duckdb` | 大数据优先流式输入/聚合 |
| 结构化 diff | difftastic | `difft` | 适合代码重构审查 |
| Git diff 展示 | delta | `delta` | 仅改善展示，不改变 diff 内容 |
| 任务编排/项目体检 | just | `just` | 先查看项目 `justfile` 和可用任务 |
| 已 bake MCP 的 CLI 退路 | mcp2cli | `mcp2cli @<name>` | 当前环境已 bake 的 12 个服务；使用前检查映射/help |

## 2. DSH dsh-ops 优先级和文件边界

| 操作 | 优先工具 | 避免 |
|---|---|---|
| 读文件 | DSH `ops_inspect_local_file` | 能力缺失时 FastCtx `inspect_local_file` |
| 多文件读取 | DSH `ops_read_files` | FastCtx `inspect_local_file(files=[...])` |
| 搜内容 | DSH `ops_grep` | FastCtx `grep` |
| 找文件 | DSH `ops_glob` | FastCtx `glob` / `fd` |
| 批量替换 | DSH `ops_replace`（字面文本） | FastCtx `replace` |
| 执行命令 | DSH `ops_bash` | FastCtx `run` |

多文件读取必须尽可能一次传入 `files=[{"path":...}, ...]`。结果尾行是 `Partial` 时，只按返回的原样续读参数继续；尾行是 `Complete` 时停止读取。

批量替换在 DSH 中优先使用 `ops_replace`（字面文本而非 regex），先 dry-run，再检查逐文件 receipt、effectState 和结果 revision。`ops_replace` 自己重扫/比较并原子发布，不接收 caller expectedRevision；单文件精确 CAS 使用 `ops_edit_file` / `ops_write_file`。仅能力缺失或非 DSH 环境才用 FastCtx `replace` 或 `sd`。语义改写用 edit/write。

## 3. DSH 终端规则

DSH 中优先使用 `ops_bash`；无该能力或非 DSH 环境才使用 FastCtx `run`。Bash 使用 POSIX/Git Bash 兼容语法，Windows 原生 PowerShell 操作用宿主 `pwsh`。

- 不写 PowerShell 专属语法。
- 必须非交互、无 TTY；关闭 pager/editor。
- 使用 `--yes`、`--no-edit` 等自动化选项。
- 按当前执行器 schema 判断超时，不使用统一的“四分钟”假设：DSH `ops_bash` 默认 120 秒；当前字段名为 `timeoutMs`（毫秒），只有实际 schema 声明时才显式设置，上限以安装版本的 schema/源码为准。dsh-ops v0.5.8 的 ops_bash schema 不含 run_in_background；只有宿主当前确实发布 jobs 工具时才后台化。FastCtx npm stable v0.2.6 的 run 默认 120 秒、上限 240 秒；GitHub 1.0.1-beta.32 是未发布到 npm 的预览线，不能把其 API/默认值套到 stable。
- 非零退出码也要读取 stdout/stderr 和状态后判断，不可直接吞错。
- 多段管道中任一阶段失败都应影响最终状态时，显式启用 `set -o pipefail`；Bash 默认只返回 pipeline 最后一个命令的退出码。
- 所有路径正确引用；含空格/特殊字符的批处理优先 NUL 分隔。
- 避免在命令中拼接不可信输入，避免不必要的 `eval`。

建议：

```bash
# 查找 TS 文件并搜索，使用 NUL 分隔路径
fd -0 -e ts src | xargs -0 -r rg -n 'AuthService'

# 搜索时限定文件类型和上下文
rg -n -C 2 'featureFlag' src --glob '*.ts'

# JSON 处理使用管道，不落临时文件
curl -fsS "$URL" | jq '.items[] | {id, name}'

# 先看项目已有任务，再执行
just --list
```

## 4. PATH 和别名约定

当前 DSH Windows 环境的常见 CLI 来源目录：

- `~/AppData/Local/Microsoft/WinGet/Links/`
- `~/.cargo/bin/`

常见别名/包装：

| 常见命令 | 实际工具 |
|---|---|
| `find` | `fd` |
| `grep` | `rg` |
| `cat` | `bat` |
| `sed` | `sd` |
| `man` | `tldr` |
| `cd` | `z` |

别名只保证在配置对应 shell 中生效。脚本中优先使用明确二进制名，不依赖交互式 shell alias。检查命令是否存在用 `command -v <name>` 或 `git-which`，不要猜测安装路径。

## 5. 组合命令和管道

| 目标 | 组合思路 | 注意 |
|---|---|---|
| 找文件再搜索 | `fd -0 ... | xargs -0 rg ...` | 空格和换行文件名安全 |
| 过滤大结果集 | `rg ... | fzf --filter=...` | 非交互模式，不等待键盘输入 |
| HTTP 取数并解析 | `curl -fsS ... | jq ...` | 先检查 HTTP 错误 |
| 压缩数据过滤 | `zstd -d -c ... | jq/duckdb ...` | 不落盘解压整个文件 |
| 结构审查 | `sg` + `difft` | AST 搜索与结构 diff 分工 |
| 代码修改验证 | edit/replace 后 `git diff --check` | 继续运行针对性测试 |

管道不是目的。如果中间结果需要模型判断、用户确认或工具调用之间存在强依赖，应拆成可验证阶段。

## 6. 命令选择边界

- `rg`：文本、日志、文档、配置中的字符串。
- `sg`：代码 AST 形状、语法节点、结构规则与代码重写。
- `fd`：文件路径集合。
- `sd`：不依赖语法结构的文本替换。
- `jq/yq`：JSON/YAML/XML 数据结构；避免无必要的 `jq --slurp` 全量聚合。处理 JSONL/多个顶层 JSON 值时用 `jq -n 'inputs | …'`（`-n` 防止首个输入先被隐式消费）；单个超大 JSON 文档评估 `--stream` 或分块处理。
- `curl`：HTTP API；优先检查状态码和响应体。
- `zstd -d -c`：流式解压，不需要保留解压文件时优先。
- `duckdb`：需要 SQL 聚合 JSONL/Parquet/CSV 等数据时。
- `difft`：按语法结构比较代码变化。
- `delta`：提高 Git diff 可读性。
- `just`：复用项目任务，不重复发明脚本入口。

遇到工具缺失时：先核对 DSH dsh-ops 当前 preset 是否可动态发现/SDK 加载；仍缺失或非 DSH 环境再用 FastCtx；随后才考虑已安装等价 CLI/内置工具。权限或沙箱拒绝不是能力缺失，不得借 FastCtx 绕过。不要未经用户授权静默安装依赖。


### jq 大输入的正确逐实体处理

```bash
# JSONL / 多个顶层 JSON 值：-n 使 inputs 从第一个实体开始读取
jq -n 'inputs | select(.level == "error")' events.jsonl

# 单个超大 JSON 文档：使用 stream 模式，并按事件结构编写 filter
jq --stream '…' very-large.json
```

不要写成 `jq 'inputs | …'` 来处理完整 JSONL：jq 默认先把第一个输入作为 filter 的隐式输入，`inputs` 随后只读取剩余输入；`-n` 才能让 `inputs` 从头读取。`--stream` 的输出结构不同，filter 需要按路径/值事件处理，不能简单替换为同一个 filter。

## 7. 官方文档与版本来源速查

- **DSH/dsh-ops/FastCtx 自身契约**：查看 [AUTHORITATIVE-SOURCES.md](AUTHORITATIVE-SOURCES.md) 对应章节；不要把别的 MCP 宿主或其他版本行为套过来。
- **Context7**：第三方库/框架检索先 resolve 再 query_docs；项目型专有工具仍以 DSH/FastCtx 上游仓库为准。文档页面的网络检索与抓取可用 Exa：先 search 再 fetch 官方 URL，并注明版本与发布日期。
- **Shell/Windows**：GNU Bash Manual、POSIX.1-2024、Git for Windows Technical Overview、MSYS2 Filesystem Paths。
- **结构与文本搜索**：ast-grep CLI Reference、ripgrep User Guide、fd 与 sd 上游 README/man page。
- **数据与网络**：jq Manual、Mike Farah yq docs、curl docs/Everything curl、zstd CLI manual、DuckDB CLI docs。
- **查看与比较**：Difftastic Manual、delta manual、bat、tokei、fzf、just 的上游手册。
- **MCP 命令适配**：mcp2cli 官方 Usage Guide；动态工具列表需从目标 server 实时发现。

调用前版本检查建议：

```bash
for tool in sg rg fd sd jq yq curl zstd duckdb difft delta just fzf bat tokei mcp2cli; do
  if command -v "$tool" >/dev/null 2>&1; then
    printf '%-12s %s\n' "$tool" "$(command -v "$tool")"
    "$tool" --version 2>/dev/null | head -n 1 || true
  fi
done
```

此脚本是轻量环境盘点，不替代工具自己的帮助文档；有些工具不支持 `--version`，需要按上游手册使用 `--help` 或 `version` 子命令。版本/参数输出异常时，不要继续猜参数。


## 8. GitHub、Context7 与技能发现

- GitHub connector 可用时先按当前 schema 使用；本机 gh 可用时，先 gh --version / gh auth status，再执行仓库操作。
- gh 用 --json / --jq 获取结构化输出；列表命令显式 --limit；原始 API 用 gh api --paginate。仓库上下文不明确时显式 --repo OWNER/REPO。
- Context7 connector 可用时先 resolve library ID 再 query；ctx7 CLI 可用时可用 ctx7 search 单步检索，或 ctx7 library → ctx7 docs 两步检索。版本敏感时选择精确 version ID。
- Agent Skill 检索使用 gh skill search/preview 或 ctx7 skills search/list；执行前检查 CLI 版本和 help。gh skill 当前是 Preview，语法可能变化。
- 官方技能来源优先：cli/cli/skills/gh、upstash/context7/skills/context7-cli、upstash/context7/skills/find-docs；通用目录规范见 agentskills.io/specification。
- 安装前检查 owner、license、更新时间、SKILL.md、references、scripts、网络访问和写入副作用；未获授权不安装、不执行脚本。
- 写入遭权限、审批或安全校验拒绝后停止，不尝试绕过；给用户完整 patch 和人工编辑路径。
- 细化步骤和官方源地址见 [ONLINE-RESEARCH-AND-SKILLS.md](ONLINE-RESEARCH-AND-SKILLS.md) 与 [AUTHORITATIVE-SOURCES.md](AUTHORITATIVE-SOURCES.md)。
