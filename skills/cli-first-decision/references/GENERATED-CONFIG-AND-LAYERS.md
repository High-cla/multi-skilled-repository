# DSH 声明式配置、生成文件与作用域边界

本参考处理的不是“使用哪个命令”，而是 DSH 配置面自身的来源、覆盖顺序、scope 和生命周期。**先确认有效配置与实际 agent scope，再修改配置；不要把一个层里的可见项推断成另一个层也可见。**

## 1. 先画配置与工具呈现层

按一个实用的检查模型区分：

1. **Profile bundle layer**：profile 的 dsh.profile.bundles 有序组合，决定哪些 bundle/plugin rows 被载入。
2. **Profile/home/CLI patch layer**：profile 的 cordis.patch.yml、home patch 和 --patch overlay 按 precedence 顺序应用。对已有 row id 的 patch 会替换该 row 的整个 config，不是递归 deep-merge；新增 row 则插入。对 preset 的 patch 在该声明的 config.plugins 内执行同一类操作。
3. **Preset plugin layer**：agent preset 的 config.plugins 决定该 preset 组装的工具、executor 和服务。检查 preset 内实际行，不要只看 profile 根部。
4. **Agent/isolate scope layer**：agent-scoped 工具注册可以遮蔽 global 同名注册。更近的 scope 有自己的 executor/provider 与可见工具集；它不是全局平面的简单别名。

这是检查有效配置的分层图，不代表每个 profile 都启用全部层。具体实例必须用该 profile 的 dsh --profile <name> --dump-config、当前 agent 的 ctx.get('tools').schemas()/实际工具清单，以及 preset 声明交叉确认。

### isolate.shell / Bash scope 注意

- 像 isolate.shell 这样的隔离键应视为一个实际的子 scope/覆盖面，不要假设宿主 global 的同名工具会透传到该 scope。
- 同名 agent-scoped 注册优先于 global 注册；scope 内启用的 executor 也决定该 scope 的运行方式。
- 对 bash-shell group / isolated shell preset，若子 scope 需要执行器，必须在该 scope 的插件组合中显式声明相应 Native 或 PTC executor；“宿主已经在 profile 根加载 executor”不证明 isolate 实例可以调用。
- 不要在同一 scope 同时挂载两个互斥 executor；executor 选择按 scope，而不是按工具名称猜测。

## 2. Patch 不是 deep merge

对 id-targeted patch 修改一行配置前，先读取原 row 全部 config，再将必须保留的 sibling keys 一并写回。否则只写 shell: false 可能意外删除该 row 原有的 cwd、timeoutMs、权限或插件项。修改 preset config.plugins 时也要确认 patch 的目标层级和该行的完整内容。

写入前后比较 effective dump config；不要只检查 patch 文件语法。还要核验：
- 目标 row 是否存在（profile 未加载对应 bundle 时 patch 可能被跳过）；
- row id 与 plugin package name 是否对应；
- 变更应用于 profile、preset 还是 isolate scope；
- 最近层是否以同名 row/tool shadow 更远层；
- executor 在目标 agent scope 是否唯一且已注册。

## 3. Generated 文件：源与产物分离

识别生成文件的证据顺序：

1. 文件头是否包含 Generated file、do not edit by hand、生成器命令或 source hash。
2. package.json scripts、CI workflow 和同步脚本是否声明该文件为输出目标。
3. PROVENANCE.md 是否写明版权/来源、允许差异与不可手改边界。
4. 运行生成器的 --check 或等价模式，确认是否存在 drift。

例：dsh-ops 当前 presets/ops-ptc.patch.yml 是从已安装 @deepseek-ai/dsh-web-app/presets/ptc.patch.yml 生成的；scripts/sync-preset-ops-ptc.mjs 只修改 preset identity（row id、preset id/name/description/order），保持上游 plugin list 和 !!js 表达式，再以 parser/self-check 验证。应修改上游源或生成脚本，再运行生成器；不能把生成产物当作唯一 source of truth。

### 三种处理路径

| 路径 | 做法 | 适用性/代价 |
|---|---|---|
| A. 直改生成产物 | 仅作临时本地试验；把 patch 独立保存，并预期下次生成/升级会覆盖 | 快，但不可持续；不能作为正式上游改动 |
| B. 改源 + overlay（推荐） | 修改可维护的 source/config，或通过 profile/home/CLI overlay 覆盖目标 row；生成文件仍由 generator 产生 | 可复现、升级审查清楚；必须理解 whole-config replacement 与层级 precedence |
| C. 独立本地 bundle | 建立自己的 bundle/preset row，明确版本、依赖和 executor，不改安装包生成目录 | 适合无法修改上游源又需长期独立配置；维护成本更高，避免与原 row 重复挂载 |

如果生成器只允许 identity 差异，不能通过手改生成片段扩展上游插件行为；应改真正拥有该行为的源，或新增独立 overlay/bundle。

## 4. 弃用插件迁移与等价性举证

发现疑似弃用组件时按四步执行：

1. **识别**：查看 package.json description、README 的 deprecation 段和导出 API 注释；搜索 changelog/release note。
2. **找迁移说明**：读取官方 upgrade guide，核对弃用版本、移除时间、配置字段变化和兼容窗口；不要仅靠 package 名称推断。
3. **源码证明等价**：从旧插件 apply() 追到它实际挂载的 provider/executor（例如旧 selector 根据 mode 调用 ctx.plugin(PtcToolRegistry)）；确认新插件在目标 scope 提供相同的执行面、运行时依赖、权限、schema 和呈现结果。名称相似不构成等价证据。
4. **替换并删旧配置**：在相同的 profile/preset/agent scope 中挂载新 executor，满足 ctx.ptcRuntime 等依赖，移除旧 row 和失效 config.mode；dump effective config 和目标 scope tool schemas，验证没有重复 executor、旧 selector 或空配置残留。

当前 Harness 例子：@deepseek-ai/dsh-agent-tool-presentation 的 package description 和源码注释标为 deprecated；其 apply() 按 mode 将 NativeToolRegistry 或 PtcToolRegistry 通过 ctx.plugin() 挂载。新组合应在同一 scope 直接挂载 @deepseek-ai/dsh-tool-registry-native 或 @deepseek-ai/dsh-tool-registry-ptc；PTC executor 还必须有兼容的 ctx.ptcRuntime。不要把旧 dsh-tools.mode / maxParallelSubCalls 配置复制到新版本，迁移后删除旧 selector row 与 mode 字段。

## 5. 验收清单

- [ ] source、generated output、generator 和 provenance 均已定位。
- [ ] profile bundles 顺序、profile/home/CLI overlay 和 preset plugin 行均已核验。
- [ ] id-targeted patch 的 whole-config replacement 已处理，未丢失 sibling keys。
- [ ] isolate/agent scope 的同名 shadowing 与 executor 均已核验。
- [ ] 弃用组件的官方迁移说明与源码等价性均有证据。
- [ ] 目标 scope 的实际 tools schema、PTC runtime 和权限均已验证。
- [ ] generator --check、配置 dump、相关验证与回滚路径均已执行。

## 6. 上游来源

- [DSH profiles/bundles and patch layering](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)
- [DSH tools scopes and registration](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/tools.zh.md)
- [Deprecated presentation selector source](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-tool-presentation/src/index.ts)
- [Presentation selector package metadata](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent-tool-presentation/package.json)
- [Executor migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)
- [dsh-ops preset fragment documentation](https://github.com/T-Auto/dsh-ops/blob/main/docs/presets.md)
- [dsh-ops provenance](https://github.com/T-Auto/dsh-ops/blob/main/docs/PROVENANCE.md)
- [dsh-ops preset sync generator](https://github.com/T-Auto/dsh-ops/blob/main/scripts/sync-preset-ops-ptc.mjs)

## 6. DSH 0.3 ToolRegistry roots and current scope migration

For DSH 0.3.0-alpha.2 and the 0.3.0-rc line, do not apply the older ToolExecutor migration text as if it were still the current API:

- Package and row names changed from dsh-tool-executor-native / dsh-tool-executor-ptc to dsh-tool-registry-native / dsh-tool-registry-ptc; Loader rows are tool-registry-native / tool-registry-ptc.
- The old setExecutor + ToolExecutor interface is replaced by ctx.tools.setRoot(registry) and ToolRegistry registration/composition APIs (register/include/get/getAll). The registry no longer executes batches; ctx.tools.execute() owns dispatch, cancellation, logging and the shared execution pipeline.
- A scope selects one root registry. A root registry must not read/include ctx.tools from itself; doing so fails with INVALID_TOOL_COMPOSITION. AgentToolRegistry provides per-agent registrations; the old register(tool, { when }), resolve(), schemas(), ResolvedToolSet and ToolActivation* contracts are removed. Use the target version's AgentToolRegistry and set(agent, names) migration.
- PTC root exposes the model-facing run_code entry, not the entire program SDK binding inventory through ctx.tools.getAll(). The PTC renderer injects the SDK into the runtime; inspect the actual tools:sdk and ctx.ptcRuntime.language for program bindings.
- Verify the same scope's effective root, registrations and restrictions after migration; global tool visibility does not imply visibility in a nearer agent/isolate scope.

Source: [DSH 0.3 ToolRegistry roots upgrade guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/docs/upgrade-guide/v0.2.3-alpha.2/tool-registry-roots/guide.zh.md) · [tool registry scope docs](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/tools.zh.md).
