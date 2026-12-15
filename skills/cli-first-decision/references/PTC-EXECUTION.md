# DSH PTC 执行与运行时 SDK 参考

本文承载 CLI-First Decision 中 DSH PTC 的详细执行契约。具体运行时能力必须以当前会话注入的 tools:sdk、工具 schema、安装版本和官方源码为准。


## 1 默认使用方式

当当前 DSH 会话启用 PTC，且提示上下文提供 `run_code` 与 `tools:sdk` 时，多步骤工具任务可优先用 PTC 编排。**程序语言必须服从当前加载的 `ctx.ptcRuntime.language` 及注入的 SDK 指令**：TypeScript runtime 使用 TypeScript；Python runtime 使用 Python；不要把以下 TypeScript 示例复制到 Python runtime。

- `run_code` 是 PTC 程序的模型调用入口；以当前 schema 要求传入 `code`、`description` 等字段，不猜测可选参数。程序体语法由当前 runtime 的 instructions 决定。
- `tools:sdk` 是运行时根据当前 agent 可见工具注册表、策略与 `ctx.ptcRuntime.language` 生成的程序内 SDK。
- 在程序中通过 `tools.<工具名>(args)` 调用 SDK 中实际提供的绑定。
- 工具名、参数和返回类型必须以当前会话注入的 SDK 定义为准；不得从其他项目、旧版本或记忆中猜测。
- PTC-only 模式下，不要绕过 `run_code` 直接调用具名工具；应通过 SDK 绑定进入工具执行流水线。
- `tools:sdk` 不是外部安装的 GitHub/Context7 插件，也不是进程外驱动 Harness 的 `packages/sdk`；它是 PTC 工具呈现层生成的调用 SDK。

如果当前会话不是 PTC preset，或没有注入 `tools:sdk`，就使用当前真实可用的原生工具调用路径。不要假装 SDK 存在，也不要仅为简单单步操作强行切换模式。

## 2 何时使用 PTC

适合：
- 读多个文件后在程序内筛选、提取、归纳。
- 多个工具按依赖顺序串联，且中间结果只供程序判断。
- 根据中间结果执行条件分支、循环或批量处理。
- 扇出多个独立调用，再在程序内聚合结果。
- 希望仅把最终摘要或必要结果送回模型上下文。

不必使用：
- 单个简单工具调用。
- 必须由模型观察中间结果后再作高层判断的阶段。
- 用户要求逐步确认或每一步都有外部副作用审批的任务。
- PTC SDK 未提供所需工具或权限的任务。

## 3 编排模式

先读取当前会话的 `tools:sdk`，确认每个绑定的真实名称、参数、返回类型和可见性，再写程序。

以下只是 **TypeScript runtime** 的结构示例；只有当前 `tools:sdk` 明确生成 TypeScript 声明时才使用。`read_file` 不是 DSH 固定工具名，必须换成当前 SDK 实际生成的绑定。Python runtime 应按注入的 Python instructions 写程序，不得直接照抄本例：

~~~~ts
const paths = [
  "/project/src/auth.ts",
  "/project/src/router.ts",
  "/project/package.json",
];

const outcomes = await Promise.allSettled(
  paths.map((path) => tools.read_file({ path }))
);

// 按路径保留每个成功/失败分支；按当前 SDK 的真实返回类型调整。
return outcomes.map((outcome, index) =>
  outcome.status === "fulfilled"
    ? { path: paths[index], ok: true, preview: String(outcome.value).slice(0, 1200) }
    : { path: paths[index], ok: false, error: String(outcome.reason) }
);
~~~~

若当前 SDK 中没有 `read_file` 或参数不同，必须按注入的签名替换示例；不得把示例名称当成 DSH 固定内置工具。

## 4 并发语义

`Promise.all` 表示程序发起并发意图，不代表所有子调用都会并行执行；其中一个调用 reject 会使整个聚合 Promise reject，外层程序失败后 DSH 会取消并 drain 尚未完成的绑定。若必须保留成功分支结果，使用 `Promise.allSettled` 或对每项绑定调用单独 `try/catch`，再分别处理成功/失败结果：

- 只有工具对当前参数明确被标记为 concurrency-safe，才允许实际重叠执行。
- `isConcurrencySafe(args)` 必须明确返回 `true` 才能进入 parallel；未声明、未知、非法或判断异常均按 exclusive 处理。
- exclusive 子调用形成串行屏障；不要把有顺序依赖的写操作放进并行批次。
- 实际并发上限由 `maxParallelSubCalls` 运行时配置控制；参考实现默认值为 10，执行时以当前环境配置为准。
- 即使多个调用在程序中并发发起，工具执行策略、权限检查和最终结果顺序仍由 DSH 工具流水线管理。

## 5 结果与上下文

- 子调用的中间值保留在 PTC 程序内。
- 通常只有程序外层 logs 和 return value 进入模型上下文。**例外**：成功的图像子调用及工具返回的 `additionalContexts` 可由 dispatcher 独立转发为延迟附加上下文，不一定包含在外层 return/log 中；它们仍消耗模型上下文预算，应把大型图像/附加内容纳入总上下文成本评估。
- 程序内完成筛选、映射、聚合，只返回决策所需字段。
- 不要把大文件、完整搜索结果或重复原始输出全部 return。
- 需要审计的工具操作仍经过完整工具流水线；不要把“中间结果不进上下文”误解为“没有执行记录”。

## 6 错误和副作用

- SDK 绑定调用失败会在程序内表现为 `ToolCallError`；可捕获并读取 `toolName` 定位具体失败工具。
- PTC 程序自身运行失败会作为结构化 `CODE_RUN_FAILED` 结果返回，检查具体错误后再调整程序。
- `Promise.all` 任一 binding reject 时，聚合结果整体 reject；未捕获时 DSH 会取消并 drain 尚未完成的绑定。需要保存已成功分支时，在可能失败的扇出中使用 `Promise.allSettled` 或逐项捕获，先整理每项成功/失败，再决定是否让程序整体失败。
- 一个绑定调用失败不代表此前的普通副作用已回滚；不要假设 PTC 提供事务。
- 程序结束/失败时，运行时会取消并 drain 未完成的绑定调用，但已经产生的外部副作用仍需按工具语义处理。
- 对写入、提交、发布、删除等非幂等操作，先完成只读预检；将可并行的只读部分与写入阶段分开；失败后先检查实际状态，不盲目重跑。
- 对多个文件写入，使用明确文件边界并串行处理共享文件；按工具契约验证每个写入结果。

## 7 运行时安全边界

Node PTC provider 按所选模式执行 TypeScript；sandbox 能力由实际 provider/宿主策略决定。Python experimental provider 的执行与隔离边界也不能直接套用 Node 结论。不能仅凭 runtime 语言、VM/REPL context 或 worker 线程推断已具备 OS 级文件、网络或进程沙箱能力。通过当前 SDK 绑定调用工具，并遵守工具权限、审批和 sandbox 策略；不要通过程序直接访问 Node API 或子进程来绕过宿主工具边界。


## 8. PTC 运行时契约：加载、提交与撤回

PTC SDK 是带生命周期的工具呈现面，不是静态 import 表。下述 ops_load_sdk 两阶段流程只适用于普通 ptc 的 on-demand 发布面；ops-ptc 使用独立 JSON 工具目录，不得将其套用为相同 loader。dsh-ops v0.5.8 还支持显式 disclosurePolicy: full；执行时仍以当前 agent scope 的工具呈现、配置、安装包版本和源码为最终依据。

### 两阶段加载

1. 当前 run_code 调用 tools.ops_load_sdk({ tools: ['grep', 'read_files'] })，loader 只校验允许池/权限并把请求名写入该 Entry 的 pending，返回成功且通常带 nextTurn: true。
2. 当前 step 提交（dsh-ops 生命周期观察 step/end）时，才把仍获准的 pending 名称合并进该 Entry 的 selected，再刷新注册与呈现。
3. 当前 run_code 的 SDK/工具集在调用开始时已冻结；同一程序即使 await loader 成功，也不能立刻调用刚加载的 binding。必须结束本次程序，等下一次模型请求，再读取新注入 SDK 并调用。

不要把“loader 返回 completed”理解成“当前 program 已可调用”。普通 PTC 的 YAML-only disclosurePolicy: full 会在首轮直接发布整个 allowedTools 池加 result，不发布 loader；它仅在 global.dynamicTools 开启时生效，关闭期间保留旧 resident/alwaysLoaded 面和保存的选择。ptc.dynamicTools 管 loader，而不是 full 档；不要臆造 loader 能恢复未发布能力。该档位是显式 opt-in，不会由升级或设置页自动写入。

### scope 状态与许可撤回

- pending、selected 都属于某个 agent 的 publication Entry，不是全局缓存。新 agent、preset 切换导致的 detach/attach、executor/scope 所有权变化或重建 Entry 后，新的 selected 从空集合开始。
- detach 会清空 pending/selected、取消在途调用、撤销工具注册并释放文件 lease。不要跨 agent、子 agent、会话或 preset 复用旧选择。
- 当前实现对 system-prompt/change 增加 presentation revision；旧 step 捕获的 admission 若遇到 revision 变化，会以 POLICY_DENIED 撤回而不执行。重新组装后按新 scope、新 schema 和当前权限再决策，不要对旧调用盲目重试。
- sandbox/mode 变化会清空尚未提交的 pending 并取消活动调用；已显示的 schema 也不代表调用时权限仍在。每次调用仍受当前权限检查。

### 错误语义必须分开

| 信号 | 含义 | 正确动作 |
|---|---|---|
| tools.ops_name is not a function / binding 不存在 | 当前冻结 SDK snapshot 没有该 binding；可能是未加载或此 scope 根本没发布 | 重新检查当前 SDK 和 allowed pool；若确实可加载，单独调用 loader 并等下一轮；不要立刻换 shell |
| SDK_NOT_LOADED | 名称在当前 scope 的 allowed/loadable pool 中，且权限允许，但本 step 尚未 selected | 使用 ops_load_sdk 请求准确原始名称，下一模型 step 再调用 |
| POLICY_DENIED | 当前权限/sandbox 不允许，或本 step 捕获的 presentation admission 已撤回；二者均为拒绝，不可通过加载修复 | 停止该操作；查看当前 scope 与拒绝原因，重建当前呈现后再评估，不得重放旧调用或换 FastCtx/CLI 绕过 |
| EXECUTOR_UNAVAILABLE / worker unavailable | 当前 provider/runtime/executor 不可执行 | 检查宿主注册与 runtime 状态；不要把它误报为普通“未加载” |

### resident、allowed 与 alwaysLoaded

- dsh-ops 当前默认 PTC on-demand 首轮常驻 API 是 ops_inspect_local_file；ops_load_sdk 是 loader 入口，不是文件 API。其它高级文件 API 默认按需加载。
- result 有用于读取结果引用的特殊选择/加载例外；不要据此推断其它 API 也有例外。
- allowedTools 是 loader/full disclosure 的配置池，不等于当前 selected 或当前权限。**内置 ptc 行**的 alwaysLoaded 表示该行每个 PTC Agent 首轮发布的高级 API，按当前 dsh-ops 契约独立于 allowedTools；**自定义 dsh-ops/integration({ profile: 'ptc' })** 则要求 alwaysLoaded 是 allowedTools 子集，否则配置报错。Native discovery 的 alwaysLoaded 仍须属于其 allowedTools。
- residentTools: false 会移除内置 PTC resident 面（包括该行的 alwaysLoaded 发布）；不要把 alwaysLoaded 误解成不可关闭的 host 工具。disclosurePolicy: full 的全量披露另受 global.dynamicTools 门控。
- read-only policy 会从实际可调用面剔除 mutating API；把写工具写进 allowedTools/alwaysLoaded 不能改变 sandbox authority。

## 9. PTC 程序写法与可恢复输出

### 程序入口与源码形状

- 当当前 dsh-ops batching guidance/运行时检查要求时，每个根 run_code 程序的**第一物理行**写 // plan: ...，不要在其前面放空行、注释或说明。每个独立 dispatch 在 plan 中有对应条目；依赖关系按执行顺序写清楚。
- 目标环境曾出现模板字面量导致解析错误（Expected a semicolon）。在这个 runtime 未确认支持前，PTC 程序默认避免反引号模板字面量；工具参数/返回文本用普通引号与字符串拼接。此项是保守兼容写法，不代表 ECMAScript/TypeScript 标准禁止模板字面量。
- 返回对象必须可无损编码为 JSON：不要返回 undefined 字段、函数、Symbol、BigInt、循环引用或不可序列化实例。可选字段用条件展开或显式 null，先在程序内归一化。
- 问用户的问题、审批理由或方案确认放在普通 assistant 回合；不要在 run_code 程序中等待交互回答。某些运行环境的交互等待会占满程序执行预算并超时。
- 不要把文档、日志或 YAML 全文一次性 return。约 8 KiB 字符只是曾观察到的输出折叠/保存阈值，不是协议上限；优先返回摘要/定位信息。只有当前环境实际注册了 save_token_expand 或等价能力时才调用它，不能假定每个 PTC runtime 都有。

### 分页与摘要模板

对大文件优先按行分页（例如每页约 100 行，按当前 schema 限制调整），保留绝对行号并使用回执中的 nextOffset 续读；在 complete: true 前不宣称读完。将当前页结果裁剪成必要字段，失败/截断时保留 error 和覆盖信息。

~~~~ts
// plan: read one bounded page; decide whether another page is required
const page = await tools.ops_read_files({
  files: [{ path: "config.yml", offset: 1, limit: 100 }]
});
const item = page.data?.items?.[0];
if (page.status !== "completed" || !item || item.error) {
  return { status: page.status, error: ("error" in page ? page.error : item?.error) ?? null };
}
return {
  status: page.status,
  complete: item.complete,
  nextOffset: item.nextOffset ?? null,
  lines: (item.items ?? []).map(row => ({ line: row.line, text: row.text }))
};
~~~~

多页程序必须设置合理页数/总字节预算；遇到页不完整、返回被折叠或单个超长行时，缩小窗口后续读，不得跳过行或自行猜测 nextOffset。分页时不要改变查询过滤/隐藏目录开关；改变查询定义后应从头开始。

Promise.all 适合纯独立且已被当前参数策略标记为 concurrency-safe 的调用；要保留部分成功时使用 Promise.allSettled 或逐项 try/catch。计划行、DAG、批量和并行策略的共同规则见主技能 §9；工具并发限制以当前 runtime 设置为准。

## 10. dsh-ops 0.5.8：普通 PTC、OPS-PTC 与 Outcome

### 两种 PTC 发布面不能混用

| preset | 首轮程序绑定 | 获取高级能力 | 重要边界 |
|---|---|---|---|
| 普通 ptc | run_code；通常有 ops_inspect_local_file 与 ops_load_sdk | ops_load_sdk({ tools: ['grep', 'read_files'] }) 或显式 disclosurePolicy: full | on-demand 模式每次请求 1–5 个真实 raw API 名称；加载只在下一模型步骤生效 |
| ops-ptc | run_code 内的 ops_discover_tool、ops_tool_info JSON 目录 | ops_discover_tool({ query: 'workspace search' }) 先找目录条目，再用其 ID 选择 | 不发布普通 PTC 的 ops_load_sdk，不发布 resident file API；选中工具在下一模型步骤出现 |

ops_tool_info({ id }) 是只读描述查询，不执行或挂载工具。目录选择不是执行授权：真实调用仍由当前 agent scope、registry admission、sandbox 和工具本身权限检查。ops-ptc 的用户目录通过 toolIndexFile 配置在 DSH home 下；catalog v1 是 OPS executor，v2 可指向当前 scope 已注册的 host tool（kind: "host" + target），不能改 schema、参数、权限或运行时。用户文件无效会被忽略并回退 bundled catalog；已知限制是没有 custom catalog 时第三方 host tool 可能不可见，不能凭目录缺项断言宿主未注册。

### 首轮披露与 scope 状态

- 普通 PTC disclosurePolicy 只有 on-demand（默认）和 full；full 首轮发布整个 allowedTools 池加 result，没有 loader。它不授予路径权限，也不扩大池外工具。
- 内置 PTC 与 custom integration 的 alwaysLoaded 验证不同（见 §8）；不要套用单一子集规则。
- loader selection 属于精确 live agent；兄弟/子 Agent 不继承。detach/unload 会撤销其注册和回调；sandbox mode change 清除 pending 并取消在途调用。已可见 schema 不等于调用时仍有权限。
- 把不可用状态细分为：当前 frozen SDK 没有 binding；已注册但未选择的允许 API（SDK_NOT_LOADED，可按提示加载）；权限拒绝；presentation revision/scope 变化导致的撤回（常以 POLICY_DENIED 呈现）。最后两类不是加载问题。

### Outcome 与结果引用

dsh-ops PTC binding 返回结构化 Outcome<T>，先窄化 status 再读取字段：

| status | 结构 | 处理 |
|---|---|---|
| completed | 有 data | 操作完成；仍检查业务回执 |
| partial | 有 data、不完整 coverage、continuation，可选 nextAction | 只按明确续读指引继续；不要访问 error |
| rejected / conflict / error / unknown | 有 error，可保留部分 data | 检查 code、effectState、retry、nextAction；unknown 必须只读核实，失败 mutation 不自动重放 |

搜索的原始 scan coverage、存储 snapshot 的 capture completeness、当前 page completeness 是三件事。即使 ops_result.page 已读完，也不能把一开始 scanComplete: false 的检索说成完整。需要分页或释放引用时，按实际已加载的 result 绑定调用 ops_result；它只读存储结果，不是 mutation retry API。

版本核对：dsh-ops GitHub v0.5.8 发布于 2026-12-14，声明支持 DSH 0.3.0-alpha.1、0.3.0-rc.1、0.3.0-rc.2 和 Node ^24.22.3 || >=26.13.1。 2026-12-15 时 GitHub Release 已发布，但 npm latest 仍为 0.5.7；不可仅因上游 README/main 已更新就假定运行环境已获得 v0.5.8。先核对 dsh --version、实际解析的插件路径、package version 和分发源。

上游：[v0.5.8 Release](https://github.com/T-Auto/dsh-ops/releases/tag/v0.5.8) · [PTC SDK loading](https://github.com/T-Auto/dsh-ops/blob/main/docs/ptc-sdk-loading.md) · [PTC outcomes](https://github.com/T-Auto/dsh-ops/blob/main/docs/ptc-outcomes.md) · [configuration reference](https://github.com/T-Auto/dsh-ops/blob/main/docs/configuration-reference.md)。
