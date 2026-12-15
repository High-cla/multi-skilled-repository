# CLI-First Decision 3.13 — Reference

本参考表以 DSH 环境提供的信息为基准。工具调用前仍需确认当前注册状态和参数 schema；未注册的可选工具不得假设存在。

## 0. 扩展参考

- [DSH dsh-ops 优先、FastCtx 退路与工具边界](DSH-OPS-AND-FASTCTX.md)
- [CLI 工具链、命令模板和 FastCtx Shell 约定](CLI-TOOLS.md)
- [从零开始的架构选择、官方文档调研与 ADR/C4](ARCHITECTURE-DESIGN.md)
- [编程规则、速度与内存优先优化](PROGRAMMING-RULES.md)
- [工程原则、定律与设计取舍](ENGINEERING-PRINCIPLES.md)
- [DSH/FastCtx 上游、CLI 官方手册和工程依据](AUTHORITATIVE-SOURCES.md)

## 1. 任务类型路由

| 任务 | 先读 |
|---|---|
| 从零开始、系统重建、重大架构选择、技术栈调研 | [ARCHITECTURE-DESIGN.md](ARCHITECTURE-DESIGN.md) |
| 具体功能实现、代码优化 | [PROGRAMMING-RULES.md](PROGRAMMING-RULES.md) |

## 2. 工具路由速查

| 场景 | 首选 | 备选/降级 | 不要这样做 |
|---|---|---|---|
| 已知本地文件读取（DSH） | `ops_inspect_local_file` | FastCtx `inspect_local_file`（仅能力缺失） | 忽略当前 preset/schema，或因权限拒绝换工具 |
| 多文件读取（DSH） | `ops_read_files` | FastCtx `inspect_local_file(files=[...])` | 一个文件一次工具调用 |
| 文件名搜索 | `ops_glob` | FastCtx `glob`；CLI `fd` | 多层递归 ls/find |
| 全文搜索 | `ops_grep` | FastCtx `grep`；CLI `rg` | 全文 Read 后肉眼查 |
| 结构搜索/改写 | ast-grep (`sg`) | 语义编辑 | 正则硬改代码 |
| 符号/调用链/依赖 | codebase-memory | grep + sg 交叉验证 | 只靠关键词猜调用链 |
| 跨文件机械替换 | `ops_replace`（字面文本） | FastCtx `replace`；`sd` | 把 regex 传给字面替换 API |
| 语义重写 | 宿主 `edit/write` | `ops_edit_file` | 盲目批量替换 |
| Bash 命令 | `ops_bash` | FastCtx `run` | dsh-ops 受限执行被拒后改用 FastCtx |
| 长命令 | `ops_bash` + 宿主 jobs（可用时） | FastCtx `run_background` | 假设旧 `ops_job_*` 工具仍存在 |
| MCP 退路 | FastCtx MCP | 已安装等价 CLI / 内置工具 | 假设任意 MCP 都已 bake |

GitHub、Context7 插件不是本地 DSH 的必需依赖。它们只有在当前运行时实际注册时才可选择。

## 3. 工具路由约定

DSH 的 preset 可能只发布部分工具：Standard/Cordis 通常有常驻 `ops_inspect_local_file`、`ops_glob`、`ops_grep`；Minimal 使用当前发布的 Native discovery。普通 `ptc` 通过 `run_code` 与 typed SDK，按需加载用 `ops_load_sdk`；`ops-ptc` 通过 `run_code` 与 JSON 目录 `ops_discover_tool` / `ops_tool_info`，不使用普通 loader。详细规则见 [DSH-OPS-AND-FASTCTX.md](DSH-OPS-AND-FASTCTX.md) 与 [PTC-EXECUTION.md](PTC-EXECUTION.md)。

FastCtx 只有在 dsh-ops 缺失所需能力或非 DSH 环境时才作为第二选择。FastCtx 服务器继承自己的宿主进程权限；不得将其用作 dsh-ops 权限拒绝后的旁路。

## 4. CLI 命令模板

### 搜索

```bash
rg -n -C 2 'pattern' src --glob '*.ts'
fd -0 -e ts src | xargs -0 -r rg -n 'pattern'
```

### JSON / YAML

```bash
curl -fsS "$URL" | jq '.items[] | {id, name}'
yq '.services.api.port' config.yaml
```

### 压缩文件

```bash
rg -z 'pattern' archive.tar.gz
zstd -d -c data.jsonl.zst | jq -c 'select(.level == "error")'
```

仅在确认文件格式和工具版本后使用对应参数。不要为了一条命令默认解压所有数据到磁盘。

### 结构搜索

```bash
sg --pattern 'console.log($A)' --lang ts src
```

具体参数以安装版本的 `sg --help` 和项目配置为准。Windows DSH 环境路径使用已约定的 `C:/...` 形式。

### 机械替换

DSH 中优先用 `ops_replace`，其 pattern 是字面文本并应先执行 `dryRun`；只有 dsh-ops 未发布该能力或非 DSH 环境才用 FastCtx `replace`，再考虑 `sd` CLI。使用 `sd` 时先检查本机版本帮助和预览能力；纯文本替换不得用于依赖语法结构的代码改写。

## 5. ast-grep 规则调试

1. 定义正例、反例和边界样例。
2. 将目标表达式拆成最小子模式。
3. 检查目标语言解析器是否支持该语法。
4. 使用最小样例验证 pattern。
5. 逐个组合子规则，定位误匹配来源。
6. 对结构关系使用关系规则，而不是扩大通配符。
7. rewrite 前先输出匹配和预览结果。
8. 检查命中数量、diff、格式和类型检查。

## 6. codebase-memory 交叉验证

适合：符号定义、引用、调用者/被调用者、依赖边、模块架构、影响面。

交叉验证路径：

```text
codebase-memory 定位符号
        |
获取 callers / callees / dependencies
        |
生成待核验的文件和符号清单
        |
DSH `ops_grep` / rg / sg 核查当前源码；非 DSH 或 dsh-ops 能力未发布时再用 FastCtx `grep`
        |
检查测试、配置和动态调用
        |
确定真实影响面
```

若图谱没有结果或与源码冲突，标记索引可能不完整/过期，以当前源码和可复现测试为准。

## 7. 并行与写入冲突

| 情况 | 策略 |
|---|---|
| 独立只读检索 | 同轮并行 |
| 同一个源可批量读取 | 一次批量调用优先 |
| 独立文件写入、接口已稳定 | 可并行 |
| 同一个文件写入 | 串行 |
| 消费另一个任务的接口/输出 | 生产者完成后再消费 |
| 可通过管道合并 | 合成一条 CLI |
| 多维独立审查 | 并行审查、统一归并 |

派发前为每个执行者列出 Read、Write、共享接口。并行数量服从真实工具限制；不要设定未经验证的固定上限。

## 8. 工具不可用时的降级

| 首选不可用 | 降级顺序 |
|---|---|
| dsh-ops 文件读取/多文件读取 | Standard/Cordis/Minimal 检查 Native 工具发布；普通 PTC 检查 `ops_load_sdk` 或 `disclosurePolicy: full`；`ops-ptc` 通过 JSON 目录选择。仍未发布所需能力或非 DSH 环境才用 FastCtx `inspect_local_file` |
| dsh-ops 文件搜索/查找 | 检查当前 preset 是否发布或可动态加载 `ops_grep` / `ops_glob`；缺失时 FastCtx `grep` / `glob`，再考虑 `rg` / `fd` |
| dsh-ops 批量替换 | 缺失该能力时 FastCtx `replace`（先 dry-run），再考虑 `sd`；语义修改用 edit/write |
| FastCtx 工具 | 已安装等价 CLI 或已注册的内置工具；先确认数据语义、权限与输出边界 |
| ast-grep | 仅在确属纯文本时用 rg；结构规则不可用则说明阻塞 |
| codebase-memory | rg + sg + 源码跟踪；结论标记为人工交叉分析 |
| Context7 | 官方文档、官方仓库、锁定版本对应文档 |
| GitHub 插件 | 本地 git clone；公开只读用 Web/curl；远程写入需认证通道 |
| MCP 工具 | 仅对已 bake 工具尝试 mcp2cli；否则使用等价工具或报告阻塞 |

权限、凭据围栏或 sandbox 拒绝不属于“工具不可用”；不得换 FastCtx、shell 或其他 MCP 绕过同一拒绝。

## 9. DSH PTC：run_code 与自动生成的 tools:sdk

PTC 的权威定义来自 DSH 当前安装版本及当前会话注入的 `tools:sdk`；版本依据见 [AUTHORITATIVE-SOURCES.md](AUTHORITATIVE-SOURCES.md)。运行入口、SDK schema、并发调度、结果与上下文处理、错误取消和副作用边界统一维护在 [PTC-EXECUTION.md](PTC-EXECUTION.md)。本文件仅保留工具路由与快速参考，避免重复定义 PTC 运行时语义。

## 10. 声明式配置与生成文件边界

涉及 DSH profile、bundle、preset plugin、isolate scope、generated patch 或弃用 executor 时，加载 [GENERATED-CONFIG-AND-LAYERS.md](GENERATED-CONFIG-AND-LAYERS.md)，先确定 source、覆盖顺序、scope shadowing 与迁移等价性；不要手改生成产物或假设 patch 是 deep merge。

## 11. 验收记录

一次任务至少记录：

- 实际使用的工具和降级路径。
- 读取/修改的文件集合。
- 修改前后范围或 diff。
- 命令退出码及关键输出。
- 测试/检查是否真实运行。
- 未解决的问题和限制。
