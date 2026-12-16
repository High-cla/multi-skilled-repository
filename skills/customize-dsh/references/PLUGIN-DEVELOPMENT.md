# DSH 插件开发与发布参考

> 本文面向 **在 DeepSeek Harness（DSH）中开发、安装、验证和发布扩展的外部作者**。它是工作指南，不替代 DSH 某个具体版本的官方配置目录、类型定义或实现。DSH 仍处于快速演进阶段；每次开发都要先确认目标 DSH 版本，并按本文“权威资料”回查当前版本。

> **上游核验快照（2026-11-08）**：本次核对的 `deepseek-ai/deepseek-harness` `master` HEAD 为 [`fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159`](https://github.com/deepseek-ai/deepseek-harness/commit/fcc0ad462172522aaf5c93a7b2e01f6b9f0b0159)（2026-11-04 08:40 UTC 合入）；该快照的 `apps/cli/package.json` 为 `0.2.2-rc.1`。这是源码快照/预发布版本标识，不等于所有用户已安装版本，也不应直接当作 stable npm 版本；实际开发仍须以用户安装版本的 tag/commit、config catalog 和运行时测试为准。

> **历史运行时快照（0.2.2-rc.1）**：该源码快照的 Node.js 要求为 `>=24.9.0`，root package 使用 pnpm `11.28.5`。这不是当前通用下限；后续 CLI manifest 已变化（0.2.2-rc.5 为 `>=24.9.0`，0.3.0-rc.1/rc.2/rc.3 为 `^24.22.3 || >=26.13.1`）。以实际运行版本的 CLI/package manifest 为准，版本渠道快照见 [`VERSION-COVERAGE.md`](VERSION-COVERAGE.md)。npm/source CLI 和显式 Node runtime SDK 要检查 Node；打包 Desktop 与自带可执行文件的 SDK 使用随包 runtime。参见 [Node 24 upgrade guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.zh.md) 与 [RC3 release notes](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3)。

## 快速决策摘要：先选扩展形态，再走对应路线

### 30 秒形态判断

| 用户真正需要的结果 | 优先选择 | 不要误选 |
|---|---|---|
| 只增加说明、工作流、提示词或静态资源，不执行宿主代码 | DSH Skill | 不要为纯说明内容创建 Cordis 插件 |
| 让 DSH 调用外部服务，且服务已有 MCP 接口 | 配置 `dsh-mcp-client` 接入 MCP server | MCP server 本身不是 DSH 插件，也不需要仅为接入它而创建 bundle |
| 在 DSH Host 内增加服务、工具、命令、hook 或生命周期逻辑 | 纯 Cordis plugin | 单个功能单元不必自动升级成 bundle |
| 同一个包要分发多条 entry、默认 patch 或 disabled rows | Bundle | `dsh.profile.bundles` 是消费方 profile 清单，不是 bundle 自身声明 |
| 还要扩展 DSH Web UI、设置页或工具结果视图 | Node plugin + `dsh.client` browser half | 不要在浏览器代码中引用 Node API、秘密或 Host 私有运行时对象 |
| 要决定某个应用由哪些 bundle 和 patch 组成 | Profile | Profile 是宿主组合，不是插件或 bundle |

以上机制可以组合，但职责不要混淆：plugin 是功能单元，bundle 是分发配置层，profile 是消费方启动组合，skill 是按需加载的说明资源。

### 从需求到阅读路线

| 当前任务 | 本文优先章节 | 官方资料优先级 |
|---|---|---|
| 安装 / 启用现有插件，或判断插件为什么未加载 | §1、§4、§7、§8 | 先看目标版本 CLI reference 和插件包 README，再用 `--dump-config` 检查依赖与 entry |
| 新增 Node 服务、hook、命令或普通工具 | §2、§3、§4 | First plugin tutorial；开发模型可调用工具时再读 Tool tutorial / adding-a-tool cookbook |
| 将多条 entry 和默认配置打成可复用包 | §1、§5、§7、§8 | External plugin packaging and installation；核对 `dsh.bundle.patch` 与目标 profile 的 `dsh.profile.bundles` |
| 增加 Web 设置页、slot 或工具结果视图 | §3、§6、§7、§8、§9 | Client Modules README / subsystem；核对 `exports["./client"]`、`dsh.client` 和真实 client bundle |
| 配置 MCP server，而不是开发 Host 插件 | 不必通读本文；回到 MCP client 专项文档 | `dsh-mcp-client` README + 目标版本 config catalog |
| 排查兼容性、安装构建、发布或更新失败 | §7、§8、§9 | 发布教程、`engines.dsh` / peer 约束、Plugin Manager README、安装日志与实际 tarball |

### 实施前的四个决策门

1. **版本门**：先记录实际 DSH / Node 版本和部署形态。RC 源码快照不是 stable 版本；未在目标版本核实的 API 不写入 manifest 或示例。
2. **执行信任门**：插件在 Host / browser 上下文执行；Git `prepare` 和 pnpm `allowBuilds` 还会在安装期执行代码。先审查源码、依赖和 lockfile，优先固定 commit SHA，不要无差别授权构建脚本。
3. **破坏性操作门**：profile 模板重置会替换整个 profile；Plugin Manager 更新可能需要重启，失败恢复也可能失败。操作前备份，并确认可接受的回滚路径。
4. **完成验证门**：安装成功或 boot 成功都不代表功能正确。至少确认 manifest / 产物、目标 profile 的 `--dump-config`、隔离启动、真实功能 smoke test 和负向测试；对 README 声称支持的每个 DSH 版本分别验证。

### 阅读策略

先读上表对应章节和目标版本官方资料，不需要从头通读全部实现参考。只有当配置字段、生命周期、客户端模块边界、更新恢复或安全行为无法从目标版本文档确认时，才继续深入源码与测试。本文的当前上游快照用于提示迁移风险，不可替代用户实际安装版本的证据。

---
## 1. 先分清五种装配单位

DSH 中几个名字相似的对象不是同一层：

| 名称 | 责任 | 典型位置 / 声明 |
|---|---|---|
| Cordis plugin | 一个功能单元：注册服务、工具、事件监听器、命令、提示词或生命周期副作用 | 一个可被 Loader 加载的模块，导出 `name` / `inject` / `apply`，或受支持的对象/类插件 |
| Bundle（组合包） | 插件的**分发与配置层**：随包提供一组可复用的 Loader patch rows | npm 包 `package.json` 的 `dsh.bundle.patch` |
| Profile | 一套可启动的宿主组合：按顺序安装/组合 bundles，并叠加用户 patch | `$DSH_HOME/profiles/<name>/`；`dsh.profile.bundles` |
| Agent preset | 某个 Agent 会话内可见的工具、人设、指令与技能组合 | 当前 `@deepseek-ai/dsh-agent-preset` Cordis entry；不要与旧目录 preset 混淆 |
| Skill | 按需加载的说明、工作流与辅助资源，不是运行时代码插件 | 文件系统技能根目录中的 `<name>/SKILL.md` 或 `<name>.md` |

**插件（plugin）是功能单位；bundle 是分发配置层；profile 是启动组合。** 不能把安装一个 npm 依赖、把它加入 bundle 层、把一条 Cordis entry 挂载成功当作同一个状态。

**Profile 重置警告**：`dsh --profile <custom> --from-default-profile <template>` 会以随附模板的全新副本替换目标目录，包括删除原 profile 中已安装的依赖和用户 patch；执行前先备份 `$DSH_HOME/profiles/<custom>/`。替换失败/进程中断时，按 CLI 文档检查 `.staging-*/previous` 恢复目录。

### 插件形态选择

| 用户实际需求 | 应采用的 DSH 机制 | 是否需要 bundle |
|---|---|---|
| 只增加一个 Node 服务、工具、命令或事件监听器 | 纯 Cordis 包；安装为 profile 依赖，再在 profile 的 `cordis.patch.yml` 插入一条 entry | 否 |
| 一个包需要随包分发多条 entry、默认配置或 disabled rows | Bundle 包；声明 `dsh.bundle.patch` | 是 |
| 除 Node 逻辑外还要给 DSH Web UI 添加设置页、槽位或工具结果视图 | Node 插件 + 浏览器 client half；声明 `dsh.client` 并导出 `./client`；是否另需 bundle 取决于是否要分发组合层 | 可选 |
| 只提供提示词、操作规范和文件资源 | Skill 文件系统发现机制 | 否 |
| 接入外部 MCP 服务 | 通过上游 `@deepseek-ai/dsh-mcp-client` 在 patch 层配置服务器 | 否；MCP server 本身不是 DSH 插件清单 |
| 提供独立可启动应用/profile | Profile 是消费方组合；通常配合一个或多个 bundle | Profile 不等于 bundle |

不要仅因一个仓库名包含 plugin 就假设它属于官方插件机制。当前核心开发契约以官方 Cordis 插件、bundle 与 client module 文档为准；第三方市场/索引格式、仓库专属清单（例如历史上出现过的 `.dsh-plugin`）不是 DSH 核心 package manifest 的替代品。Claude Code 的 `.claude-plugin/plugin.json` 也不是 DSH 清单。

## 插件展示元数据与 subpath 导出（0.2.2-rc.1+）

Plugin Manager / Settings 可从导出的 locale JSON 读取 `meta.title`、`meta.description`，并读取导出的 icon。package-root 插件建议导出 `./locale/*.json` 与 `./icon`，也可在 package.json 顶层声明相对路径 `icon`（其优先级高于 `./icon`）；应在 `files` 中包含 locale、icon、patch、runtime/client 产物，并对 packed tarball 检查实际文件列表。

**Subpath 插件不是 package-root 插件**：例如 `my-plugins/search` 不会读取 package.json，也不继承包根的 name/description/icon；需导出 `./search/locale/*.json` 与 `./search/icon`。图标仅支持 SVG、PNG、JPEG、WebP，最大 256 KiB，必须留在包内；绝对路径、URL 与逃出包目录的 symlink 会被拒绝。升级到该版本时，不能再依赖 subpath 插件读取 package.json 元数据。完成后在英文与目标语言分别验证标题、描述、每行图标和诊断，不要仅凭安装成功宣称 UI 展示正常。

bundle 还可通过 locale 中的 `meta.detail` 指向包内 Markdown 详情文档；这是可选展示内容，不替代 `meta.description` 中的功能、使用说明和重要限制。文档可含零或一张 feature image，按语言提供或回退至英文；应将文档目录和图片纳入 `files`，检查 packed tarball，并在实际 UI 核验语言回退、图像和浅/深色主题。没有浏览器控制时只能报告路径/产物检查结果，不能声称渲染已验证。纯 Cordis 包是否显示 bundle 详情以目标版本行为为准，不要为拥有详情页而臆造 bundle 清单。

官方规范与例子：[Host plugin reference](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/preset/agent-preset/skills/dsh-doc/references/host-plugin.md)、[Plugin details reference](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/preset/agent-preset/skills/dsh-doc/references/plugin-details.md)、[adding-a-plugin-preview cookbook](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/adding-a-plugin-preview.zh.md)。

## 2. 最小 Cordis 插件模块

官方“第一个插件”教程定义的最小函数式插件形态如下：

~~~ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] loaded')
}
~~~

当插件需要其他服务时，通过 `inject` 声明依赖。Cordis 会在依赖服务就绪后执行 `apply`；不要仅凭一个服务名猜测其 API，须从对应 package README、subsystem 文档或当前版本类型定义确认。

~~~ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'hello-tool'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'hello',
    description: 'Return a greeting for a person.',
    parameters: {
      name: {
        type: 'string',
        required: true,
        description: 'Person to greet',
      },
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args) {
      return `Hello, ${args.name}!`
    },
  }))
}
~~~

### Config schema

如需用户可配置字段，导出 Schemastery schema（不要把普通对象冒充运行时 schema）。TypeScript 类型与运行时 schema 应保持一致：

~~~ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'configurable-greeting'

export interface Config {
  greeting: string
  maxRetries: number
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  maxRetries: Schema.number().default(3),
})

export function apply(ctx: Context, config: Config) {
  // Consume the validated config. Inject only services confirmed by this DSH version.
  void ctx
  console.log(config.greeting, config.maxRetries)
}
~~~

schema 约束在加载时校验，缺少必填项或类型错误可能导致插件激活失败，因此要提供有意义的默认值、边界和错误信息。

### 生命周期与清理

- 通过 Cordis context 注册的监听器、工具等资源，随其所属插件 fiber dispose 自动清理。
- 创建了框架未托管的资源（子进程、socket、文件 watcher、定时器等）时，使用当前版本支持的 `ctx.effect` 注册清理回调；清理必须可重复执行且不会泄漏。
- 对耗时任务传递并监听 `AbortSignal`；停止/卸载时停止新工作、取消在途工作，再释放资源。
- 插件不要在模块 import 时就启动不可撤销的后台工作；将副作用放在 `apply` / 明确的生命周期回调中。
- 不要绕过 DSH 的审批、沙箱、工具注册表或 scope 体系，直接建立一个能力更大的旁路。

## 3. 工具插件的模型可见契约

以官方 [工具编写参考](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/adding-a-tool.zh.md) 为准：

1. `defineTool` 的 parameters 描述参数；框架会在执行前校验可表达的类型、必填项、literal/union 与嵌套结构。无法由 schema 表达的跨字段约束仍需在 execute 中检查。
2. `output.schema` 描述工具返回的规范 JSON 值；`execute` 返回这个值，不要直接返回 MCP 内容块、UI React 节点或要求调用方从自然语言解析的文本协议。
3. `output.render` 再把规范值转换成模型可读的内容块。渲染与执行返回值是两层职责。
4. 处理文件、网络或子进程时，遵循 `exec.signal`；尊重取消，不要吞掉取消或在调用结束后继续后台执行。
5. 运行时异常或无效输出会以工具错误路径处理。成功返回值即使表示业务失败，也应采用稳定的结构化结果，而不是伪装成执行异常。
6. 原始 JSON Schema 注册与 `defineTool` 类型 DSL 不同；直接注册原始定义时，插件作者自己承担对应的输入验证责任。

不要自行假设工具在全局可见。工具注册表有 scope；宿主工具、Agent 子树工具与 MCP 工具的可见范围由当前 composition 决定。

### 工具执行器的历史版本边界（0.2.1-rc.2 至 0.2.2-rc.5）

`@deepseek-ai/dsh-tools` 继续负责工具注册，但新版本已移除其 `mode` 与 `maxParallelSubCalls` Config 字段。原生与 PTC 执行分别由 `@deepseek-ai/dsh-tool-executor-native`、`@deepseek-ai/dsh-tool-executor-ptc` 提供；随附 profile 继承 base 的 native executor，自定义 composition 必须在目标 scope 明确挂载一个 executor，同一 scope 不能同时启用两种 executor。PTC executor 需要已挂载的 `ctx.ptcRuntime`；`maxParallelSubCalls` 迁入 PTC executor 配置，`agent-loop.maxParallelToolCalls` 仍是独立批次并发设置。旧 `@deepseek-ai/dsh-agent-tool-presentation` 选择器暂时兼容但已弃用；`DSH_TOOLS_MODE` 不再控制 web/headless/sdk profile。0.2.2-rc.1 还移除了 native/PTC 之外的 `both` 混合工具呈现模式。仅对 ToolExecutor 版本线使用[对应升级指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)；`0.2.3-alpha.2` 起已改为 ToolRegistry。

### 按步骤条件启用工具（0.2.2-rc.1+）

工具可以通过 `ctx.tools.register(definition, { when })` 按步骤条件注册。条件接收该步骤捕获的 `modelSelection`，并决定该步骤模型声明、工具执行器分区及批次可执行集合。不要再在 `system-prompt/assemble` listener 中自行过滤 `assembly.tools`，否则 prompt 声明与执行准入可能分离。

程序化调用条件工具时，调用 `ctx.tools.resolve({ agent, modelSelection, signal })`，把返回的 `toolSet` 同时传入 `assemble()` 与 `ctx.tools.execute()` 批次，并在批次 settle 后 dispose；自定义、不使用共享 pipeline 的 executor 应调用 `ctx.tools.executable(name, agent, toolSet)`。这属于 RC5 及更早的旧契约；迁移步骤与负向测试见 [RC5 conditional-tools guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/upgrade-guide/v0.2.1-rc.2/conditional-tools/guide.zh.md)，RC1+ 应改用 ToolRegistry/AgentToolRegistry。

## 4. 纯 Cordis 包：安装依赖 + profile 显式插入

纯 Cordis 包适用于一个可加载功能模块，但不需要把多条配置层随包发布的情况。它可以是本地目录、Git 包或 npm 包。安装依赖本身不保证插件 entry 已经加载；还需要 profile 的 patch row：

~~~yaml
- insert:
    - id: hello-plugin
      name: dsh-hello-plugin
~~~

模块路径必须能从 profile 的 Node 解析上下文解析到。用当前 profile 的命令进行安装，不要把全局 npm 安装误当成 profile 安装：

~~~sh
dsh plugin --profile <profile> add ./hello-plugin
dsh --profile <profile> --dump-config
~~~

对纯 Cordis 包，profile 自己维护这条 entry；对 bundle 包，bundle 的 patch 提供这些 rows。不要为相同能力重复挂载两份 entry，也不要改写 DSH 随包提供的安装目录。

## 5. Bundle 包：用 dsh.bundle.patch 发布配置层

官方外部发布教程规定：bundle 是附带配置层的 npm 包，profile 是消费这个 bundle 的可启动组合。最小 bundle 示例：

~~~text
hello-plugin/
├── package.json
├── cordis.patch.yml
└── index.js
~~~

~~~json
{
  "name": "dsh-hello-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "index.js",
  "files": ["index.js", "cordis.patch.yml"],
  "engines": {
    "dsh": ">=0.2.0 <0.3.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
}
~~~

~~~js
export const name = 'hello-plugin'

export function apply() {
  console.log('[hello-plugin] loaded')
}
~~~

~~~yaml
- insert:
    - id: hello
      name: dsh-hello-plugin
~~~

注意：

- `dsh.bundle.patch` 可声明单个相对文件路径，也可声明一个有序文件路径数组；多个 patch 文件按声明顺序应用。
- `cordis.patch.yml` 是 patch 条目数组。bundle 中的 plugin row 用已安装包名引用代码，不是 bundle 根目录下的随意相对路径。
- `dsh.profile.bundles` 属于消费方 profile manifest；不要把它放进 bundle manifest。通过 `dsh plugin --profile <name> add <package>` 安装 bundle，CLI 会按官方流程维护 profile 的依赖与 bundle 列表。
- 未声明 `dsh.bundle` 的包可以作为普通依赖安装，但不会因此自动贡献 bundle layer。
- 发布前使用 `dsh --profile <name> --dump-config` 验证最终层栈；确认出现预期的 bundle 层、插件 entry id 和有效配置，再启动应用。
- bundle patch 仍遵守普通 Cordis patch 方言：按 id 命中时 config 是整体替换，不是深度合并；需要覆盖 entry 时保留所有必需配置字段。

## 6. Web 双端插件：Node half + dsh.client

只有在确实要扩展 DSH Web UI 时才增加 client half。官方 Client Modules 契约的要点：

- Node half 是普通 Cordis plugin，由 Host Loader 加载。
- 浏览器 half 通过 `package.json` 的 `exports["./client"]` 暴露构建产物，并声明 `dsh.client.platform` 为 `web`。
- `dsh.client.inject` 声明它依赖的 client module package edges；需要非 baseline 外部模块时，再按当前 client module manifest schema 使用 `dsh.client.external`。
- Web host 扫描已启用的 Loader entries，按声明把构建好的 client bundle 暴露给模块加载器；缺少 bundle、错误的 exports 或无效 manifest 可能在激活时失败。
- 浏览器代码不要导入 Node-only API、秘密凭据或 Host 内部实现。Host 与 client 的跨边界数据应使用稳定、可验证的 wire schema / Remote API，而不是直接共享运行时对象。
- Client 插件应遵循 slots、stores、inject 与 renderer 的官方扩展点，不要篡改宿主页面内部 DOM 或假设某个组件层级永久稳定。

manifest 示意（`exports` 中的根入口按包实际情况保留；下面只展示 client 必需的声明）：

~~~json
{
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    }
  },
  "dsh": {
    "client": {
      "platform": "web",
      "inject": ["@deepseek-ai/dsh-client-ui-settings"]
    }
  }
}
~~~

`dsh.client.inject` 的包名和 `external` 条目必须来自当前版本真实存在的模块/manifest；不要照抄一个项目的 client 依赖名到另一个版本。Client entrypoint 是公开浏览器 API 边界；官方 monorepo 的 `packages/client/AGENTS.md` 还有更严格的内部导出纪律，这些仓库内约束不应被误称为所有外部包的通用清单。

## 7. 依赖、兼容性与发布纪律

### 版本兼容

- 给外部 bundle 声明适当的 `engines.dsh` SemVer 范围；官方启动/安装流程会检查兼容性。范围应覆盖你实际验证的版本，不要写一个未经测试的宽泛范围。
- 复用 DSH 宿主中的 Cordis / DSH 运行时包时，按官方外部发布指南把需要共享单例的包声明为 `peerDependencies`，并为本地类型检查/测试按需配置 `devDependencies`。不要把需要和宿主共享身份的 Cordis 包打进自己的 bundle，否则可能出现重复 Context / service 实例。
- 独立的第三方库放在 `dependencies`。不要把 DSH monorepo 的内部包清单、内部版本号与 workspace 设置原样复制到社区插件；官方 `adding-a-package` 指南是上游仓库内部新建 package 的要求，不是外部作者模板。
- 确保 npm `files` 包含运行时入口、声明的 patch、client bundle、需要提供的资源和许可证；用 `pnpm pack` 检查实际 tarball，而不是只看本地目录。
- README 要明确功能、所需 DSH/Node 版本、安装命令、配置字段、权限影响、已知限制、卸载/回滚方式和测试证据。
- 插件自己的 OAuth/token 等秘密通过当前版本的 credentials service 存取（按需注入 `credentials`，使用 `ctx.credentials.modifyRecord()`），普通偏好放 Config；不要把秘密放在可打包的 `cordis.patch.yml` / `package.json` 或普通配置字段中。记录 key / provider contract 按 `@deepseek-ai/dsh-credentials` README 与目标版本 Config 核验。
- HMR profile 中再次安装已安装的 bundle spec 可能以 `already-installed` 失败且不改动 profile；要换版本时使用目标版本 Plugin Manager 的 update API，或按对应迁移契约先 remove 再 install。不要把重复 install 当作更新命令，也不要直接改 profile `node_modules`。

### Plugin Manager 的更新与恢复

0.2.2-rc.1 为符合条件的第三方 profile bundle 增加 `listVersions()` 与 `updateBundle(name, version)`。该路径先查询精确目标版本，再检查 bundle manifest、`engines.dsh` 与 DSH peer 兼容性；只允许更新到较新的版本。HMR 可用时先卸载旧版本再安装目标，若目标安装/激活失败会尝试移除目标并重新安装旧版本；若恢复也失败，包可能处于未安装状态。无 HMR 时可能直接覆盖磁盘版本并返回 `restart-required`。不能把 Plugin Market 的 `update-available` 状态等同于这套 API，也不能承诺所有安装包均可更新。另需注意，HMR 下把已安装 spec 再交给 `installBundle()` 会返回 `already-installed`，不是更新方法。详见 [Plugin Manager README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/boot/plugin-manager/README.zh.md) 和历史 [already-installed migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/docs/upgrade-guide/v0.2.1-alpha.2/plugin-install-over-installed/guide.zh.md)；市场索引本身仍是第三方未签名来源。

### Git 安装与 prepare 风险

官方发布指南明确：Git 安装得到的是源码；不会自动替作者执行任意 `build` 脚本。TypeScript 插件需要可用的构建产物时，应提供自包含的 `prepare` 构建步骤，或直接分发预构建 npm/tarball。

当前上游根 package 固定 pnpm `11.28.5`。pnpm 11 对 Git 依赖的构建脚本需要显式授权（通常通过 profile 内 pnpm 配置的 `allowBuilds` 项）。这不是无害开关：它允许依赖在安装阶段以当前用户权限执行代码，通常不处于 Agent 的沙箱内。处理原则：

1. 先审查仓库脚本、依赖和 lockfile，确认来源可信。
2. 优先锁定 Git commit SHA，而不是长期追踪会变化的 branch。
3. 只对确实需要且已审查的包授权 prepare/build；不要一次性开放未知依赖的构建脚本。
4. 能提供构建完成的 npm 包或 tarball 时，优先选择不需要安装时执行构建脚本的发布路径。

## 8. 开发验证：安装成功不等于功能正确

按这个顺序验证，并记录 DSH 版本、Node 版本、profile 与提交 SHA：

1. **版本与路径**：确认当前 `dsh` 可执行文件、`dsh --version`、Node 版本、目标 profile；不要在一台机器上混用多个 DSH 安装。
2. **依赖和 manifest**：干净安装依赖，验证 peer 解析；检查 `package.json` 的 exports、`dsh.bundle` / `dsh.client`、`engines.dsh` 与 `files`。
3. **静态检查**：按项目实际脚本运行 typecheck、lint、unit tests、build；不要把测试命令名当作统一的 DSH 标准。
4. **产物检查**：执行 `pnpm pack` 并检查 tarball 确实包含入口、patch、client bundle、locale/assets 和 license。
5. **隔离启动**：使用专用临时 `DSH_HOME` 和独立端口启动测试 profile，不要拿日常 `~/.dsh` 或生产会话验证不稳定代码。保留一个可重复使用的私有测试 home，避免并行测试写同一 session store。
6. **真实组合验证**：运行 `dsh --profile <name> --dump-config`；需要 schema 时可运行 `--dump-config-schema`。该命令不会挂载组合或执行插件 `apply`，但会导入 profile 中的可信模块并可能调用 Config getter/lazy builder；它不运行 transform callback，也不求值 `!!js`，因此仍不要对不可信 profile 使用。Schema dump 不能替代真实启动和 smoke test。
7. **功能 Smoke test**：至少真实调用一次工具/命令/设置面板；观察真实输出、取消、错误、卸载清理和重启边界。只验证 boot 成功无法证明惰性服务、工具回调或 client bundle 正常。
8. **负向测试**：用无效 config、缺失依赖、重复 id、错误 client export、不可达 MCP endpoint 等用例确认系统会明确失败，而不是静默报告成功。
9. **兼容矩阵**：对 README 宣称支持的每个 DSH 版本做安装与 smoke test；API 发生 breaking change 时提高 peer/engines 下限并在 CHANGELOG 说明。

## 9. 安全基线

插件的代码在宿主进程内或浏览器上下文执行，Git prepare 还会在安装阶段执行；不能假设 DSH 沙箱自动覆盖插件作者代码。

### 文件修改策略默认值

0.2.2 版本线的随附 base 组合禁用 `@deepseek-ai/dsh-fs-observation-policy`（`disabled: true`）；read-before-write 与 stale-file 检查不再是默认修改门禁。沙箱与 Review 仍保留，但不等于写前校验。恢复策略需在有效组合中启用对应 entry。`tool-fs.applyPatch` schema 默认 false，实际工具是否存在取决于 profile/preset 覆盖。注意同一官方 HEAD 的 base patch YAML 将 `applyPatch: false`，而生成 tool catalog 和已实现说明称 base/standard 组合启用；遇到差异时以目标 profile 的 `dsh --dump-config` 和运行时工具清单为准，并在发布报告里记录不确定性。

- 只请求实现功能所需的最少服务、文件和网络能力；不要为方便引入 unrestricted shell、任意目录读取或全局网络访问。
- 任何 shell、文件、网络或外部服务输入都必须按威胁模型校验；拒绝路径穿越、命令注入、SSRF 和不可信 URL 跳转。
- 密钥只经 DSH credential/环境注入路径传递；不写入 patch、技能示例、截图、测试快照、错误日志或 README。
- 远程 URL、headers、stdout/stderr 与工具错误都视为可能含秘密；日志、模型可见输出和 UI 展示前做脱敏。
- UI 预览不可信 HTML 时，采用隔离 iframe / CSP；不要给不可信内容同时授予 scripts 与 same-origin 权限。
- 对删除、覆盖、发帖、付款、执行外部命令等有副作用的动作，要求清楚的用户授权、可审计结果、备份或回滚路径。
- 测试未知插件时使用专用用户、临时 profile、隔离目录或容器；不要只凭 README 或下载数判断可信度。

## 10. 值得研究的项目

### 新增的官方项目入口（2026-11 核验）

- [Native tool registry](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.2/packages/core/tool-registry-native) 与 [PTC tool registry](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.2/packages/core/tool-registry-ptc) — `0.2.3-alpha.2` 起的根注册表选择、Native/PTC 调度、绑定与取消语义；`0.2.2-rc.5` 仍须按旧 ToolExecutor 契约处理。
- [Agent Team service](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/team/agent-team) 与 [Team task tools](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/team/tool-agent-team) — 共享任务板、CAS 修订、Session 持久化和标准 subagent 树集成；不是工作目录隔离方案。
- [Plugin Market](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/boot/plugin-market) 与 [market-index validator](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/util/plugin-market-index) — 官方市场读取器和索引格式实现；索引本身未签名，不能把市场条目理解为官方安全审核。

### 官方上游源码（第一方实现样例）

先看官方教程，再按需求深入实际 package。源码展示的是当前 master 的实现方式，不保证每个内部 API 都是外部稳定接口。

- [§packages/shell/tool-bash§](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/shell/tool-bash) — 官方工具编写参考点名的生产级工具插件案例；适合研究工具 schema、executor/provider 分层、后台 job 与 sandbox 语义。不要只复制 tool entry 而忽略它依赖的 shell/env/job services。
- [§packages/bundle/web-app§](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/bundle/web-app) — 官方 Web bundle；§cordis.patch.yml§ 是 profile bundle 层叠、entry 覆盖、完整 config 重述和 client roster 的一手例子。
- [§packages/client/ui-settings§](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/client/ui-settings) — 官方 client-side settings domain；可研究 Web settings slot、schema/remote service 分离和 feature plugin 接入方式。它是宿主内部扩展包，不是拿来直接作为外部依赖的通用脚手架。
- [§packages/acp/acp§](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/acp/acp) — 官方 ACP protocol driver；适合研究独立协议进程、session 生命周期、语义事件和取消路径。其 [README（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/acp/acp/README.zh.md) 是行为契约入口。

### 社区实现样例（非官方）

下面样例用于学习工程实现，不取代上游文档。版本号、依赖和 API 随项目变化，开始复用前先看当前分支、release 与 DSH 兼容范围。

| 项目 | 可研究的设计 | 不应照搬的内容 |
|---|---|---|
| [brzvsk/dsh-plugins — Visualize](https://github.com/brzvsk/dsh-plugins/tree/main/visualize) | 小型 bundle + `dsh.client` 双端插件；`visualize_html` 工具、slash command、工具结果 keyed view；沙箱 iframe 将可执行预览与宿主 origin 隔离 | 它的 toolview、slot、构建链与 profile 命令需按目标 DSH 版本核对 |
| [PerryLink/dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) | 规模较大的 Host + Web client 双端实现；状态快照与配置写入分离、审批门、备份/验证、敏感信息脱敏、真实 Context/Session 测试和兼容性门禁 | README 报告的验证版本是项目自身时间点记录；不能推断为所有 DSH 版本均兼容 |
| [vlln/dsh-skills — make-dsh-plugin](https://github.com/vlln/dsh-skills/tree/main/skills/make-dsh-plugin) | 社区维护的插件形态选择、开发路线、验证/发布清单与生态目录；适合作为任务分解参考 | 它是 MIT 社区技能，不是 DeepSeek 官方政策；所有字段/API 必须回核官方当前版本 |
| [vlln/plugin-registry](https://github.com/vlln/plugin-registry) | 社区插件索引结构、npm/Git 版本信息和定期索引生成思路 | 社区目录不是官方审核或安全背书 |

发现项目可参考社区 Awesome 列表或 GitHub `dsh-plugin` topic，但要自行验证：仓库是否活跃、是否有源代码、许可证、维护状态、发布包内容、`engines.dsh` / peer range、CI 与真实启动测试。社区市场排名、徽章和下载数不是安全证明。

## 11. 权威资料入口

- [官方第一个插件教程（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/index.zh.md)：Cordis entry、inject、apply、插件清理和本地加载。
- [官方插件配置教程（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/config.zh.md)：Config interface 与 Schemastery schema。
- [官方工具开发教程（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/tool.zh.md)：第一个模型可调用工具。
- [官方外部插件打包与安装教程（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.zh.md)：bundle/profile manifest、安装、patch 叠加、Git prepare 与发布路径。
- [官方工具编写参考（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/adding-a-tool.zh.md)：工具 schema、执行、规范化结果与错误语义。
- [官方扩展插件形态 Cookbook（中文）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/extension-cookbook.zh.md)：tool、hook、UI、protocol driver 的扩展点。
- [官方 Client Modules README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/modules/README.zh.md) 与 [Client Modules subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/client-modules.md)：`dsh.client`、client bundle 与浏览器模块加载。
- [官方 client stack 维护约束](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/AGENTS.md)：上游 monorepo 内部 client 代码导出、slots、store 与 inject 纪律；属于仓库内开发规则。
- [官方添加 workspace package checklist](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cookbook/adding-a-package.zh.md)：**只用于给 DSH 上游 monorepo 本身添加新 package**，不可将其 private/version/workspace 约束套用为外部插件模板。
- [官方配置目录（生成文件）](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/config-catalog.zh.md)：目标版本实际包配置、字段、默认值与 schema 的核验入口。
- [工具执行器迁移指南（中文，旧契约）](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)：`dsh-tools` 旧执行模式向 native/PTC executor 迁移。
- [Agent Teams 子系统](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/agent-team.zh.md) 与 [Team tools README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/team/tool-agent-team/README.zh.md)：持久任务板服务、工具与 Session 模式语义。
- [Plugin Market README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/boot/plugin-market/README.zh.md)：Discover / `plugin_market` 工具、可配置索引与市场限制。
- [DeepSeek Harness 使用条款](https://www.deepseek.com/en/harness/terms-of-use/)：插件安装、权限、隔离与安全使用边界。

通用 Agent Skills 的 `SKILL.md` 目录结构/frontmatter 规范与 DSH 代码插件不是一份规范；编写本仓库技能时另按 [Agent Skills specification](https://agentskills.io/specification) 核对。Claude Code 的 plugin manifest 也不适用于 DSH。

---

**维护规则：** 上游 master 可帮助发现新资料，但不能代表所有已发布版本。每次对本参考做实质更新，都应写入核验日期/DSH commit 或 tag，并将新发现的版本边界加入 evals；对不上目标安装版本时，应先停在诊断而不是生成猜测配置。

## 12. 当前上游来源与版本边界补充

- [DSH 0.2.2-rc.2 release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.2) — Pre-release；包含具名/多层 SubAgent、Git Worktree/GitHub review 与分支同步等更新。不要当作 stable。
- [Agent Team → subagent migration](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.1-rc.2/agent-team-subagents/guide.zh.md) — Team 专属创建/消息/中断/等待 API 和配置键的移除及迁移。
- [Session Team mode migration](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.1-rc.2/session-team-mode/guide.zh.md) — 新 Session 默认关闭、根 Session 保存模式、历史 Session 行为与旧命令迁移。
- [Agent Teams subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/agent-team.zh.md) — 当前 ctx.agentTeams API 与持久 agentTeam projection。
- [Subagent subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/subagent.zh.md) — 命名/嵌套子代理树、Activation、身份和通信生命周期。
- [Agent Team service package](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/team/agent-team/README.zh.md) — defaultEnabled / maxTasks 配置和任务板约束。
- [Subagent control tools](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/subagent/tool-subagent-control/README.zh.md) — 当前 send_message、list_agents、interrupt_agent、wait_agent 语义。
- [Node 24 migration](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/upgrade-guide/v0.2.1-rc.2/node-24/guide.zh.md) — >=24.9.0。
- [Conditional tools migration（旧契约）](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/upgrade-guide/v0.2.1-rc.2/conditional-tools/guide.zh.md) — 旧版本步骤级工具准入与 toolSet。
- [Plugin Manager update API](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/boot/plugin-manager/README.zh.md) — 更新/恢复/重启边界。
- [Host plugin metadata](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/preset/agent-preset/skills/dsh-doc/references/host-plugin.md) — 当前 package-root/subpath 的 locale/icon/Config 导出契约。

## 13. 0.3.0-rc.1：RC-to-RC 外部插件迁移契约（2026-12-12）

本节针对 GitHub tag `dsh-v0.3.0-rc.1`（commit `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`）核验；该 GitHub Release 于 2026-12-12 发布且为 Pre-release。官方 release notes 说明它汇总自 `v0.2.2-rc.5` 以来的主要变化。截至 2026-12-13，npm 主入口 `@deepseek-ai/dsh` 的 dist-tag 为 `next=0.3.0-rc.1`、`latest=0.2.2-rc.5`、`alpha=0.3.0-alpha.1`。因此新装/显式选择 `next` 将解析至 RC1，但已存在的安装仍可能运行 RC5 或更早版本；先以实际 `dsh --version`、可执行文件路径和包来源为准，目标低于 RC1 时不得机械套用。Agent / Session 指南目录仍位于 `v0.2.3-alpha.4`，这是该 API 变更引入时的升级资料路径，不是 RC1 的发行版本号。

### Agent 创建与恢复

从 0.3.0 版本线开始，不再调用 `ctx.agentLoop.createAgent(ownerCtx, options)`、`ctx.agentLoop.resume(ownerCtx, options)` 或 `ctx.agentLoop.createFromData(ownerCtx, data, options)`：这些实现方法已私有化。改为在原 owner context 上调用 `ownerCtx.agents.create(options)`、`ownerCtx.agents.resume(options)`、`ownerCtx.agents.createFromData(data, options)`。调用者上下文决定资源归属；需要主动 teardown 时处理返回的 `AgentHandle.dispose()`。`ctx.agentLoop.create(id, options?, meta?)` 仍保留为便捷入口，不应删除或与私有工厂方法混淆。

同时删除 `CONFIGURED_AGENT_IDENTITIES_KEY`、`LauncherAgentIdentity`、`ConfiguredAgentIdentities` 及 `ctx.configuredAgentIdentities`。`dsh-agent-loop` 的声明式 `agents` Config 已移除，传入会导致 schema 校验失败。按 [官方升级指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/agent-creation-registry/guide.zh.md)清除旧引用，并查阅同目录声明式配置迁移资料。

### Session 状态迁移到 SessionData

0.3.0 版本线把通用注册状态的所有权放在 `ctx.sessionData`，而不是 `ctx.sessionProjections`。领域插件注册 `ctx.sessionData.register({ key, init, apply, stateVersion?, stateSchema? })`，保留返回 handle，并通过 `handle.stateOf(session)` 读取；数据对象可用 `getState(key)` / `getStates(keys?)`。不要继续调用已删除的 `evaluateState` 或 projection checkpoint/restore/hydrate/cache facade。`dsh-session-projection` 仍然存在，职责是把已注册状态投影为 client view、snapshot 与变更推送；组合必须先提供 `sessionData` provider，再挂载 projection。

迁移清单：

1. **按插件/库区分接线**：
   - `@deepseek-ai/dsh-session-data` 是 `package-library`，定义 `SessionDataService` 与数据类型，本身没有 Cordis plugin row；把它作为代码导入/依赖，不要把它写进组合。
   - 生产持久化 provider 是 `@deepseek-ai/dsh-session-data-persisted`，插件根入口导出 `PersistedSessionDataService`。将它与 `@deepseek-ai/dsh-session-store` 和实际 `sessionPersistence` 后端一起挂载，例如：
     ```yaml
     - name: '@deepseek-ai/dsh-session-store'
     - name: '@deepseek-ai/dsh-session-persistence-jsonl'
       config:
         root: /absolute/path/to/session-logs
     - name: '@deepseek-ai/dsh-session-data-persisted'
     ```
     `dsh-session-data-persisted` 不注入持久化后端；它在 `create/open` 时解析 `ctx.sessionPersistence`。没有后端时新数据仅留在内存，`open` 已存储 Session 会失败。
   - 纯内存测试可挂载 `MemorySessionDataService`（来自 `@deepseek-ai/dsh-agent-loop-testkit`）；它不能读取持久化 Session。`mountAgentLoopTestDependencies()` 则会挂载持久化 SessionData 服务作为标准测试依赖。
   - `sessionData` provider 必须在 `@deepseek-ai/dsh-session-projection` 之前可用；`@deepseek-ai/dsh-session-store` 是独立插件，提供 `ctx.sessions`。
2. 将 `evaluateState(definition)` 改为一次 `await ctx.sessionData.register(definition)`，保存 handle 并按 owner fiber 生命周期释放。
3. 将 projection checkpoint 写入逻辑迁移到 `ReadonlySessionData.getStates()` 与当前 state metadata 编码；不要把旧 cache facade 的名字简单替换成另一个 projection 方法。
4. 将缓存读取改为 `ctx.sessionProjections.getProjectionsFromCache(header, keys, options)`，将实时读取改为 `getProjections(subject, keys?)`；冷读需按官方指南使用 `ctx.sessionData.open(..., { mode: 'read' })`。
5. 依据目标版本升级指南更新测试替身、状态版本/Schema 与持久化恢复测试；运行 typecheck、插件测试和隔离启动验证。

权威资料：[Session state map 升级指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/session-state-map/guide.zh.md)、[dsh-agent README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/core/agent/README.zh.md)、[dsh-session-projection README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/session/session-projection/README.zh.md)。

**SessionData provider 与 package role 补充**：

- `@deepseek-ai/dsh-session-data` 的 README 标注 `kind: package-library` 且明确说明“没有插件行”；它定义抽象 `ctx.sessionData` 服务与数据类型，不是需要写入 Loader composition 的 provider。
- 生产持久化插件是 `@deepseek-ai/dsh-session-data-persisted`，根入口导出 `PersistedSessionDataService`。它不注入 `sessionPersistence`；在 `create/open` 调用时解析当前 Context 的持久化后端。没有后端时创建的数据没有持久句柄、仅留在内存；尝试 `open` 已存储 Session 会以 `SessionPersistenceNotFoundError` 拒绝。
- `@deepseek-ai/dsh-session-store` 是提供 `ctx.sessions` 的独立 Cordis 插件；`@deepseek-ai/dsh-session` 仅保留事件/header/接口，不可作为 Loader plugin row。调用由 `dsh-session-data` 模块增强的 `Session.fromData()` 或 `Session.readonlyView()` 时，代码包还需声明 `@deepseek-ai/dsh-session-data` 依赖。
- 测试可挂载 `@deepseek-ai/dsh-agent-loop-testkit` 的 `MemorySessionDataService`；它只支持数组内存日志，`open()` 不会读取任何持久化 Session。`mountAgentLoopTestDependencies()` 则按标准服务拓扑挂载持久化 SessionData provider。

### Session 日志与 Projection 迁移细节

- 无 fork lineage 的显式空 `seed: []` 现在与省略 seed 一样，不追加 seq 0 的 `session/end-seed`；依赖 seq 值或把空 seed 当作历史的代码需调整。带 fork lineage 的子会话仍按继承规则写入标记。
- Projection unit 的 `apply` 抛错后，只停止该 key 在当前 Session 上的推进；其他 key 继续。`getProjections()` 返回的 `ProjectionSnapshot` 通过 `meta[key].error` 与顶层 `error` 报告；需要 fail-fast 的调用方必须显式 `throw snapshot.error`。`handle.stateOf()` / `readerFor()` 仍会抛错，header-only cache read 不报告停止状态。
- Projection publication 的 `seq` 是 view 值反映到的 watermark；一个 `session.append([...])` 批次只发布末事件 seq 对应的一帧最终值。Client-visible unit 第一次被事件驱动时，即使 state 未变化也发布初始视图。
- `ctx.sessionProjectionCache.cachedPredecessorTitle(header)` 已删除，改用 `ctx.sessionProjections.getProjectionsFromCache(header, ['title'], { acceptLowerFormatVersion: true })`。默认只接受当前 Session format 版本的行；true 允许读取更低格式，但永不接受更高格式。
- 参考：[empty seed](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/session-empty-seed/guide.zh.md)、[projection stopped units](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/session-projection-stopped-units/guide.zh.md)、[projection publication](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/session-projection-publication/guide.zh.md)、[projection cache options](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/projection-cache-cached-snapshot-options/guide.zh.md)。

### Node.js CLI 最低版本的 RC-to-RC 变化

- `dsh-v0.2.2-rc.5` 的 `apps/cli/package.json` 声明 `engines.node: >=24.9.0`。
- `dsh-v0.3.0-rc.1` 的同一 manifest 改为 `^24.22.3 || >=26.13.1`。这会拒绝不满足该 engine range 的 Node runtime；按 manifest 的完整 SemVer 范围判断，不要简写为“所有 Node 24+”。
- 截至 2026-12-13，npm 主入口 `@deepseek-ai/dsh@next` 已指向 RC1；但本机可能仍运行固定版本 RC5。RC1 的 Node engine 仅适用于实际运行 RC1 的 CLI，不能仅凭用户过去安装过 `@next` 就推断运行时已改变。来源：[RC5 manifest](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/apps/cli/package.json)、[RC1 manifest](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/apps/cli/package.json)。

### ToolRegistry：从 RC5 的 ToolExecutor 迁移到 RC1

`dsh-v0.3.0-rc.1` 对应的升级路径从 `v0.2.2-rc.5` 开始，不能把旧 RC5 的接口当作仍然有效的最新契约。

- 包/插件/Loader row：`@deepseek-ai/dsh-tool-executor-native` / `@deepseek-ai/dsh-tool-executor-ptc` → `@deepseek-ai/dsh-tool-registry-native` / `@deepseek-ai/dsh-tool-registry-ptc`；row id 分别变为 `tool-registry-native` / `tool-registry-ptc`。
- `setExecutor()` 与 `ToolExecutor` 类型移除，改为 `ctx.tools.setRoot(registry)`；`ToolRegistry` 只负责 `register/include/get/getAll`，不提供批次 `execute()`。模型直接调用仍由 `ctx.tools.execute()` 执行，因此不要错误迁移成 `registry.execute()`。
- 旧 `register(tool,{when})`、`resolve()`、`executable()`、`schemas()`、`definitions()`、`ResolvedToolSet`、`ToolActivationContext`、`ToolActivationError` 与 `createRunCodeTool()` 等移除。按 Agent 状态启停工具改用 `AgentToolRegistry.set(agent,names)`；把仅在工具可用时显示的指引放到 `ToolDefinition.guidance`。旧 `TOOL_EXECUTOR_UNAVAILABLE` 改为 `TOOL_REGISTRY_UNAVAILABLE`。
- PTC 的根 registry 对模型只暴露程序入口（默认 `run_code`），`ctx.tools.getAll()` 不能枚举 PTC 绑定；需要单独的程序工具集时构造 `PtcToolRegistry`，并通过 `ctx.tools.include()` 或 `mountRoot()` 接入。每个 scope 只允许一个 root，root 不得读回 `ctx.tools`。
- 官方来源：[upgrade guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/docs/upgrade-guide/v0.2.3-alpha.2/tool-registry-roots/guide.zh.md)、[tools README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/core/tools/README.zh.md)、[native registry README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/core/tool-registry-native/README.zh.md)、[PTC registry README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/core/tool-registry-ptc/README.zh.md)。

### Cordis Event 与 ToolExecution 语义变化

- `ctx.emit()` 运行全部监听器，最后聚合同步异常为 `AggregateError`，从 `error.errors` 读取原始错误；监听器返回 Promise 的 rejection 由该 listener logger 记录。不要继续依赖第一个 listener throw 后后续 listener 不执行，也不要把 Promise rejection 交给 `unhandledRejection`。
- 同一次 dispatch 中，listener 在轮到之前被 disposer 移除，就会被跳过；该规则也影响 `waterfall`、`events.dispatch()` 等分发模式。
- `ToolExecution.parent` 从 token 变成 `{ token, environment }`。读取身份时改为 `exec.parent?.token`，向嵌套调用传递 `parent: { token: exec.token, environment: exec.environment }`。无效工具参数现在报 `INVALID_TOOL_ARGUMENTS` 而非 `MALFORMED_RESPONSE`；默认 normal policy 会重试该码，但显式 `retryableCodes` 不会自动加项。
- 来源：[ctx.emit migration](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cordis-emit-error-isolation/guide.zh.md)、[listener disposer migration](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cordis-listener-removal-snapshot/guide.zh.md)、[ToolCallParent](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/tool-call-parent/guide.zh.md)、[INVALID_TOOL_ARGUMENTS](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/invalid-tool-arguments-code/guide.zh.md)。

### SessionData 与 Session 构造边界

`@deepseek-ai/dsh-session` 在 RC1 是接口/事件库，不再是提供 `ctx.sessions` 的插件；通过 `@deepseek-ai/dsh-session-store` 挂载 Session Store，`@deepseek-ai/dsh-session-data` 定义数据层 API，`@deepseek-ai/dsh-session-data-persisted` 提供持久化 SessionData service。

`Session.create`、`Session.fromRestore`、`SessionStore.create/prepare/fork` 已移除；先 `ctx.sessionData.create/open`，再用 `ctx.sessions.prepare(data, options)` 或 `Session.fromData(data, options)` 构造；fork 通过 `data.fork(childId,{at,meta})`，必须显式 boundary。service-bound data 不会由重新加载的 provider 接管；service 过期后对旧数据 create/open/fork 报 `SESSION_DATA_SERVICE_UNAVAILABLE`。projection 子系统仍负责客户端视图/推送/快照，不要把它整体删除。

来源：[session data package](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/session-data-package/guide.zh.md)、[session construction](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/session-construction-data/guide.zh.md)、[session store split](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/session-store-package/guide.zh.md)、[service binding](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/session-data-service-binding/guide.zh.md)。

### Config、bundle row 与动态 client modules

- `tool-fs.applyPatch` 未设置时从 `edit` 推导；启用 `edit` 会默认提供 `apply_patch`。这是从 `0.2.3-alpha.2` 起的新默认；要关闭必须显式 `applyPatch: false`。`--dump-config` 不展示推导值。
- Bundle 插入的同名 row 按声明关系选择包：bundle 的 `dependencies`/`optionalDependencies` 优先其自己解析出的包；`peerDependencies`/`devDependencies` 不触发私有 bundle copy。profile 顶层副本不再覆盖 bundle row。替换 row 时先 disable 原 row，再 insert 明确路径。
- `dsh-client-ui-slots`、`dsh-client-ui-primitives`、`dsh-client-ui-dockkit` 改为 `immediately: true` dynamic plugins，前端模块从 `/client` 导出，Node package root 是空 Host entry。自定义完整 Web composition 需要在 `ui-renderer` 之前加入三个 row；`dsh-client-store` 不随之改变。
- 来源：[applyPatch](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/apply-patch-default-on/guide.zh.md)、[bundle row](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/bundle-row-package-selection/guide.zh.md)、[client dynamic plugins](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/client-packages-dynamic-plugins/guide.zh.md)。

### Web / Client 插件契约补充

- **React 19**：Web/Desktop 浏览器模块表提供 React 19.3；客户端插件不能再携带 React 18 副本。插件依赖目标为 `react` / `react-dom` `^19.3.1`、`@types/react` / `@types/react-dom` `~19.3`；替换 `ReactDOM.render`、`findDOMNode`、旧 `test-utils`、字符串 ref、函数组件 `defaultProps/propTypes` 等已移除 API。
- **Slot 标准 props**：手工构造完整 `GlobalStandardProps` 时需包括 `useTheme`、`useMediaQuery`、`useMobile` 以及 renderer 的 `useDocumentPortal` / `useDocumentViewport`。响应式 hooks 由 `@deepseek-ai/dsh-client-ui-responsive` 的 `uiResponsive` 服务提供；使用这些 hooks 的自定义 Web composition 必须挂载相应 Client row。主题改用标准 `props.useTheme`，不要继续注入私有 theme source。
- **Slot DOM 结构**：Factory、局部 Factory children、HOC children outlet 与 list item 现在分别可能有 `data-slot-factory`、`data-slot-factory-children`、`data-slot-children`、`data-slot-item` 包裹节点。检查 CSS/DOM 查询中的 `>`、兄弟选择器、`firstElementChild`、`parentElement` 与 `:empty`；新根元素通常 `display: contents`，本身没有布局盒。
- **Conversation View**：`ConversationViewRequest.focus` 从字符串改成按 `kind` 区分的 `ConversationFocus`（例如 `{ kind: 'tool-call', callId }`）；View Definition 用 `accepts` 声明支持的 kind，不再用 `toolCallFocus()` 生成字符串。
- **Session panel activity**：客户端活动 API 从 `ctx.sessionActivities.registerSource()` 改为 `ctx.sessionPanelActivities.register()`；`SessionActivitySource/Status` 改为 `SessionPanelActivity` / `SessionPanelActivityItemStatus` 等类型。RC1 同时移除若干 panel 内部组件类型的重导出，外部插件应只依赖公开活动/section/slot-owner props。
- **Settings 行 slot**：部分 General Settings 内置行已从 `settings.general.item` 移到所属分组 slot；替换 permission、action-cards、shortcuts 等行的插件必须按官方映射更新 `settings.general.group.*.item` 和对应 `PropsRuntime`，不能只保留旧 slot 与同名 ID。
- 参考：[React 19](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/react-19-client-runtime/guide.zh.md)、[responsive standard props](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/responsive-standard-props/guide.zh.md)、[theme standard prop](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/theme-standard-prop/guide.zh.md)、[factory roots](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/factory-content-roots/guide.zh.md)、[HOC children outlet](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/hoc-slot-children-outlet/guide.zh.md)、[list item roots](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/list-item-roots/guide.zh.md)、[Conversation focus](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/conversation-focus-kinds/guide.zh.md)、[session panel activities](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/session-panel-activities-api/guide.zh.md)、[general settings group slots](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/general-settings-group-slots/guide.zh.md)。

### 外部部署工具、Office 与 PTC Runtime

- Office package/row/tools 改为 `@deepseek-ai/dsh-tool-document`、`tool-document`、`document_render/convert/recalculate`；更新 profile/config/allowlist/guard/hooks。旧 Session 可读。
- Environment/Tool Environment 命名空间迁为 Exec Host：服务 `ctx.execHosts` / `ctx.toolExecHosts`，字段 `ToolDefinition.host` / `exec.host`，接口 `setHosts()`。旧 package、row id 和 `ENVIRONMENT_*` 错误码需一并更名为 `EXEC_HOST_*` / `HOST_*`。SSH ripgrep 设置移入 `bootstrap.*`；默认准备受管理 Node，显式 `node: node` 可继续用远端 PATH。
- 自定义 PTC bootstrap 需要协议 6；`launch.bootstrapPath` 和独立 SSH helper 必须重部署匹配 RC 的 bootstrap，否则 host 会拒绝协议 5。
- **自定义持久 PTC runtime 的 state-loss 通知**：`PtcToolRegistry.reset(agent)` 不再仅因 provider `release(agent)` 成功就向模型排入 state-loss 提醒；现在依赖 `ptc-runtime/state-lost`。自定义 `PtcRuntime` 若声明 `retainsState`，且环境永久失效，必须用同一个 `stateOwner` 调用一次 `this.reportStateLoss(owner)`；同一 owner 不应重复通知。来源：[PTC state-loss migration](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/ptc-state-loss/guide.zh.md)。
- 来源：[Office rename](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/office-tools-renamed-document/guide.zh.md)、[Exec Host](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.zh.md)、[SSH bootstrap settings](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-bootstrap-settings/guide.zh.md)、[SSH Node](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/guide.zh.md)、[PTC protocol 6](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/ptc-bootstrap-protocol/guide.zh.md)。

### Plugin Market Git sources 与 MCP connectors

- Plugin Market 可把 Git repo 作为 index source，包括 private repos；支持 `path` 与 branch/full commit `ref`。读取私有 repo 使用运行 DSH Host 用户的 Git credential helper 或 SSH config/key。来源应 pin full commit 和 package path；SSH 默认 batch mode，并按 Host known_hosts 认证。市场 index 是用户配置的第三方数据，不是审核/签名目录；安装前审查源码、manifest、`engines.dsh` 与 prepare/build scripts。
- 第一方 connector 示例 `@deepseek-ai/dsh-linear` 使用 `ctx.mcpManager.register()` 注册托管 MCP 服务、`ctx.mcpAccounts.register()` 暴露连接账号 UI，并让共享 MCP Manager 负责 OAuth grant 与 token 刷新。MCP Manager 并非所有组合都有（如 headless profile 可能不挂载）；外部插件须对缺少 service 做可预期处理。
- 来源：[plugin market](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/boot/plugin-market/README.zh.md)、[index validation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/util/plugin-market-index/README.zh.md)、[connector map](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/connector/README.zh.md)、[Linear connector sample](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/packages/connector/linear/README.zh.md)。

### 其他已移除入口

- **自定义 headless profile**：如果 profile 不基于内置 `dsh-headless`，但通过 `--session-id` 恢复保存了 Agent preset 的 Session，需要启用 `agent-preset-registry` row，或添加 `@deepseek-ai/dsh-agent-preset-registry` 依赖与对应 entry；读取已保存 preset 不要求另配默认 preset。
- **Working directory 提示**：`@deepseek-ai/dsh-working-directory` 不再注入 system prompt 的 `Current working directory` 行，也不再每次请求前检查目录；这部分职责移到 `@deepseek-ai/dsh-working-directory-context`。内置 base 与 sdk-minimal 已挂载该插件，自定义 composition 如依赖该提示/检查须按需增加它。
- **无 preset 记录的历史 Session**：由 SDK/ACP/headless 创建且日志没有 `agent-preset/selected` 的会话，在 Web/Desktop profile 中开始第一轮前会记录 preset；一次性 headless runner 会拒绝已记录 preset 的 Session。依赖 `agent-preset/locked` 判断可选性的客户端需改用 `agentPresetSelectable`。

- `@deepseek-ai/dsh-tool-cordis/host` 移除；`@deepseek-ai/dsh-cordis-host-runner` 直接注册 Host inspect providers。保持 `@deepseek-ai/dsh-tool-cordis` 行以注册 `cordis_inspect`。
- 实验性 `@deepseek-ai/dsh-client-ui-rewind`、`ctx.rewind` 与 `rewind` Remote 后续已移除；旧 profile 需移除 bundle/row；`origin: 'rewind'` 的旧 Session 仍可读。
- 来源：[Cordis host providers](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/cordis-inspect-providers-host-runner/guide.zh.md)、[rewind removal](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/guide.zh.md)。

### Remote namespace、Forge provider 与 subagent 扩展契约

- **Models Remote**：`remote.session.modelCatalog()` / `initializeDefaultModel()` 改为 `remote.models.catalog()` / `initializeDefaultModel()`；授权操作和错误码 namespace 也从 `session/*` 改为 `models/*`。自定义 Host profile 若以前只挂载 Session controller，要补 `@deepseek-ai/dsh-api-settings-controller`，并提供 LLM registry 和 Agent default model 服务。
- **Desktop Files Remote**：`session/canOpenWorkspacePath`、`openWorkspacePath`、`workspacePathApplications` 分别改为 `desktopFiles/canOpen`、`open`、`applications`；访问策略同步更名。Host 代码从 `ctx.sessionController.workspaceDesktop()` 改用 `ctx.desktopFiles.hostDesktop()`。`nativeOpen` 从 `session-controller` config 迁到 `workspace-files`；旧行残留该字段会导致 profile 加载失败。
- **Forge provider API**：`ForgeReviewRepository` 新增必填 `host`，`ForgeReviewHost` 新增必填 `signIn`；`ForgeProvider.listForViewer` 的 `ForgeViewerQuery` 新增 `state/order/author`，`ChangeRequestSummary` 新增 `state/createdAt` 并移除 `closingIssues/closingIssuesTruncated`。`forgePanel.reviewLists` 入参改成 `{ repository, states, order, author }`。`ForgeFailure.code` 与 `ForgeReadiness.state` 新增 `tool-missing`，穷尽 switch / Record 映射必须补分支。
- **本地 Subagent provider**：`SubagentProvider.prepareContinuable()`、`ContinuableCreateRequest/Spec` 被移除；用 `continuable = true` 声明可继续，并用 `inheritsParentContext` 决定由管理器是否继承父级已完成轮次。提供方不再返回 seed；`childSessionMeta()` 不再接收 `isSeeded`，手动 `ctx.agents.create({ seed })` 时需在 `meta.isSeeded: true` 标明 lineage。
- **Chat node renderer**：`conversation.chat.node` renderer 从 slot props 读取 `usePresentation`；删除 `PresentationInjected` 和自行注入 `hooks: { presentation }` 的注册方式。手工构造 `ChatNodeHookContext` / `ChatPresentationPolicy` 的测试和 adapter 还需补 `usePresentation` 与 `programCallsOpen`。
- **Session Panel indicator**：`conversation.session.panel.indicator` 已从 slot map 删除，旧 `ctx.slots.inject` 会静默等待永远不出现的声明，直接 `ctx.slots.register` 则会在加载时失败；`SessionPanelIndicatorOwnerProps` 也不再导出。它是单独移除的视觉角标 slot，不要误认为新的 `sessionPanelActivities` 注册 API 能一对一替代它。
- **Directory picker composition**：web-app bundle 常驻提供 browse/native Component Factory，`directory-picker` Host row 自适应选择后端。自定义 patch 不应再 disable auto row、同时插入具体 backend row 与旧 `ui-directory-picker-*` surface row；若直接消费 auto picker package，依赖闭包变化后需显式声明所需 Host backend package。
- **SQLite Session persistence（仅使用该可选 provider 的 profile）**：`frameEvents` 配置移除，event schema 从 v1 在首次打开时事务升级到 v3；新版本数据库不能由旧 DSH 打开。默认 `recovery: replace` 在检测到损坏时会将文件改名为 `.unreadable-*` 并建立空库，若要保留人工修复流程需设置 `recovery: report`。升级前应备份数据库并规划旧版回滚边界。
- **PI AI 请求与模型目录**：pi-ai 从 1.3 → 1.8 → 1.9 的请求默认值和模型目录均变化。显式 compat 覆盖仍优先；RC1 的模型目录移除了旧 model ID，旧 `modelOverrides` 会出现缺项诊断，新增覆盖也会拒绝。更新 profile/preset/Session 中的旧模型 ID，并按最新目录复核 `contextWindow`、`maxTokens`、图像与 reasoning 能力。
- **其他 Host 消费者**：解析 time-context 注入消息应按 `source.kind === 'time-context'` 与 `source.sections[0].text` 判断，不要再匹配 message text 前缀；自定义工作区时间/文件工具 adapter 要按精确升级指南核对变更后的 timeout、Remote 和授权规则。

官方迁移指南（均按 RC1 tag 读取）：[Models Remote](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/models-remote/guide.zh.md)、[Desktop Files Remote](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/desktop-files-remote/guide.zh.md)、[Forge host scope](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/forge-review-lists-host-scope/guide.zh.md)、[Forge viewer rows](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/forge-viewer-list-rows/guide.zh.md)、[Forge viewer queries](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/forge-viewer-list-queries/guide.zh.md)、[Forge tool-missing](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/forge-tool-missing-failure/guide.zh.md)、[continuable subagent provider](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/subagent-continuable-provider/guide.zh.md)、[Chat node presentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/chat-node-presentation-hook/guide.zh.md)、[session panel indicator removal](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/session-panel-indicator-removed/guide.zh.md)、[directory picker composition](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/directory-picker-composition/guide.zh.md)、[SQLite event rows](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)、[time-context reminder](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/time-context-reminder/guide.zh.md)、[pi-ai request defaults](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/pi-ai-request-defaults/guide.zh.md)、[pi-ai 1.9 model catalog](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/pi-ai-1-9-model-catalog/guide.zh.md)。

### 其余自定义客户端、Host 与协作扩展边界

- **Forge local-change Remote**：`forgePanel.diffBases(session, head, query)` 与 `localCommits(session, head, base)` 新增 `head`；`null` 表示 Session 当前 checkout，非空值是 `refs/heads/` 或 `refs/remotes/` 下完整 branch ref。`ForgeLocalScope` 的四种 kind 也新增可选 `head`；`ForgeBaseBranch` / `ForgeLocalDiff` 增加可选 `worktree`，并新增 `forgePanel/head-missing` 与 `forgePanel/no-working-tree` 错误。
- **Message Feedback Remote**：`messageFeedback/put/delete/list` 都先解析活跃 Session；不再支持冷反馈直接写已存储日志、`feedback/committed` 事件或冷遥测上传。Host profile 需挂载 Session controller、持久化栈与 `sessionProjections`；调用解析失败会 reject，应处理 `session/not-found`、`session/agent-busy`、`session/writer-held` 和恢复时的 `gateway/internal`。
- **LiveShare plugin methods**：插件开关 `all/custom` 的分享必须等 Plugin Manager 返回 bundle 列表后才开放插件 Remote methods，并且永不向读者开放核心 profile bundle 的组件方法。没有 Plugin Manager 或 bundle 列表读取失败时，分享默认不开放任何插件方法；保存的插件选择应按功能 bundle 重新核对。
- **SDK cordis_inspect**：RC1 的 `sdk` profile 默认加载 `cordis-host-runner` 与 `tool-cordis`，因此模型可能新增看到 `cordis_inspect`。需要维持旧 SDK 工具集合时可禁用 `tool-cordis`；若同时要去掉进程里的检查注册表与 Host providers，还需禁用 `cordis-host-runner`。`sdk-minimal` 不随之改变。
- **SSH environment wire protocol**：0.2.3-alpha.3 的 daemon handshake 从整数协议 `3` 改为 `{ major: 1, minor: 0 }` 并带 capability list；默认守护进程路径改为 `~/.cache/dsh/environment/daemon-1.js`。旧 `daemon.js` 不会被静默覆盖，目标机若报告 `ENVIRONMENT_DAEMON_UPGRADE_REQUIRED`，先协调所有共享该 `daemonPath` 的 Harness 升级或分离路径，再删除旧 daemon。
- **Slot Factory props**：`renderFactorySlot('contextMenu.button', { className })` 与 `conversation.hero.brand.mark` 的 `className` 已移除；context menu button 改用 `size: 'sm' | 'row'`，brand mark 自行管理样式。包样式隔离启用时，调用方容器 CSS 不再能穿透到 Factory 内部按钮。
- **Workspace changes 默认超时**：`@deepseek-ai/dsh-workspace-changes` 的 `timeoutMs` 默认从 30000ms 降至 3000ms；超时的轮次不记录 change snapshot，也不显示变更文件卡片。显式配置值保持不变；大型/慢速 workspace 要按场景评估是否设置更长时间。
- **PI AI model catalog 1.8**：此前 pi-ai 1.8.0 已移除 310 个模型 ID、新增 362 个；旧 `modelOverrides` 会报目录缺项，显式 `models` 条目失去目录默认值。RC1 又升级到 1.9.0，必须分别查两份 tag guide；不要把 catalog 的 ID 或 `contextWindow/maxTokens` 变化视为透明兼容。
- 参考：[Forge local changes head](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/forge-local-changes-head/guide.zh.md)、[message feedback live sessions](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/message-feedback-live-sessions/guide.zh.md)、[LiveShare bundles](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/liveshare-plugin-offer-waits-for-bundles/guide.zh.md)、[SDK cordis inspect](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/sdk-cordis-inspect/guide.zh.md)、[environment protocol 1](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/environment-protocol-1/guide.zh.md)、[slot className removal](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/slot-class-name-props/guide.zh.md)、[workspace changes timeout](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/workspace-changes-timeout/guide.zh.md)、[pi-ai 1.8 catalog](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/pi-ai-model-catalog/guide.zh.md)。

### CUA、内置 Computer Use 与 Desktop 专项迁移（按启用功能查阅）

- **Computer Use 安全默认值**：在 macOS/Windows，省略 `blockSystemInput` 的 profile 现在默认禁止显式系统鼠标/键盘输入；模型不暴露 `useSystemInput`，程序调用也会在请求用户授权前拒绝。`requireSystemInputApproval: false` 不绕过该默认拒绝。若要允许系统输入，必须按 RC1 CUA policy 配置并走用户授权。
- **应用身份与授权**：Windows CUA 会以 AUMID 和可执行文件路径的共享属性归并授权；已保存选择新增可选 `attributes`，共同属性会合并成一条权限记录，撤销时会移除所有关联应用的访问权。macOS/Windows helper 的 `getApp` 可能省略 `authorization.persistable`，自定义客户端不能假设该布尔字段一定存在；配置 `helperPath` 时 Host 和 helper 需成对升级。
- **CUA 观察结果与平台行为**：Windows `getState` 原始结果新增 `hasUnreadableElements`；未读元素会以没有 ID 的 sentinel 标记，且应与数量/深度上限产生的 `truncated` 分开处理。macOS 的 `show()`、跨 Space/遮挡窗口、前台用户输入，以及 Windows `USER_ACTIVE` / `DESKTOP_QUEUE_TIMEOUT` / `INPUT_GAP_TIMEOUT` 均有单独语义；`recentActivityWindowMs` 默认由 60s 变为 30s。自定义 CUA provider/helper 应按平台 guide 验证，不要将错误码和可用性推断成通用 click 失败。
- **DeepSeek Chat Import bundle 退役**：bundle 角色和插件管理页入口被移除；`dsh-web-app` 会在 Web/Desktop profile 中挂载该行，不包含该 bundle 的组合若仍需导入功能须自行插入 `deepseek-chat-import` row。导入请求从 `archive` 字节改用 `archiveFd` 文件描述符，并新增 `stagingDirectory`；旧 patch `config` 是整份替换，覆盖时须保留 stagingDirectory。压缩包临时目录还需预留空间。
- **语音输入识别默认值**：启用实验性语音输入 bundle 且未显式选择 provider 时，默认 `auto` 顺序为 DeepSeek 云端 ASR 优先、本地 SenseVoice 兜底；有 DeepSeek 账号/API key 时录音会发送到云端并由相应凭据付费。若部署要求本地处理，显式设置 `defaultProvider: sensevoice-local`，不要只依赖“无配置即本地”的旧假设。
- **Desktop 与投屏默认值**：Desktop 后续将 `stable` 和 `develop` 作为公开更新渠道，`nightly` 是隐藏的每日构建选项；开发版标签由旧 nightly 调整为 develop。未版本化旧 settings 中的 nightly 偏好会在迁移时重置为 stable，未解锁前旧 nightly 偏好不保留；有效的 version-1 解锁资格继续有效。无已保存渠道时，develop 构建默认检查 develop，其他构建检查 stable。`app-cast.frameRate` 默认由 30 降到 15。它们是 Desktop/可选投屏功能的部署默认变化，不代表 Host 插件 API 的统一变更。
- **Session Panel indicator 历史项**：`session-panel-indicators` 曾新增角标注册方式，但随后 `session-panel-indicator-removed` 在 RC1 删除了 `conversation.session.panel.indicator` slot。按当前目标版本应遵从后续“已移除”指南，不要从较早 alpha guide 复制已失效的注册方法。
- 参考：[CUA system input default](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cua-system-input-default/guide.zh.md)、[Windows CUA identities](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/windows-cua-identities/guide.zh.md)、[Windows partial observations](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/cua-windows-partial-observations/guide.zh.md)、[CUA app authorization](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cua-application-authorization/guide.zh.md)、[macOS CUA spaces](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cua-macos-other-spaces/guide.zh.md)、[macOS obscured window](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/cua-macos-window-obscured/guide.zh.md)、[macOS foreground input](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/macos-cua-foreground-input/guide.zh.md)、[macOS window watches](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/cua-macos-window-watches/guide.zh.md)、[Windows user active](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/cua-windows-user-active/guide.zh.md)、[DeepSeek chat import bundle retirement](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/deepseek-chat-import-bundle-retired/guide.zh.md)、[voice input cloud default](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/voice-input-cloud-default/guide.zh.md)、[Desktop channel convergence](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.2/desktop-channel-convergence/guide.zh.md)、[three Desktop channels](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.3/desktop-three-channels/guide.zh.md)、[app cast frame rate](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/docs/upgrade-guide/v0.2.3-alpha.4/app-cast-frame-rate/guide.zh.md)。
**版本边界**：上述迁移细节均在 GitHub `dsh-v0.3.0-rc.1` tag 的官方资料中核验；该 tag 是历史快照。截至 2026-12-17，npm 根 CLI 的 `next` 与 `latest` 均指向 RC3（Pre-release）。RC2 曾将 Computer Use 暴露在 macOS/Windows 插件页「内置插件配置」中，并提供独立随附的 `cua-mcp` profile；RC3 又将原生 CUA 改为默认开启，见下节。RC2 的旧 `agents` 配置兼容行为仍只适用于 RC2。若本机实际运行 RC5 或更早版本，仍须遵从实际版本资料。外部可发布 bundle 与 DSH monorepo 内部 package 的区别继续适用。

**外部插件与 monorepo 内部 package 的边界仍然有效**：上述 API 是外部插件消费宿主公开契约时的迁移信息；不要因此把上游 `packages/*` 的私有工厂、workspace 约束或内部 package 贡献流程复制成外部插件发布规范。

## 14. 历史版本：0.3.0-rc.2 的 Computer Use 与旧配置兼容

本节仅记录 GitHub tag [`dsh-v0.3.0-rc.2`](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.2) 的历史行为；该版本于 2026-12-14 发布为 **Pre-release**。截至 2026-12-17，npm 根包 `@deepseek-ai/dsh` 的 `next` 和 `latest` 已解析到 RC3。RC2 的细节只应用于实际运行 RC2 的安装，不得覆盖 RC3 或更早版本的行为。

- **Computer Use 进入内置插件设置**：官方 Computer Use 支持 macOS、Windows，可在「插件」页的「内置插件配置」中开启。它不再依赖旧的实验性可选 CUA bundle；用户已有 profile 应检查当前有效配置及目标版本文档，不要照搬旧 bundle 安装步骤。CUA 的 app 授权、系统输入授权和 helper 要求仍按平台及实际 profile 核对，启用入口本身不等于已授予桌面权限。
- **`cua-mcp` 随附 profile**：`dsh --profile cua-mcp` 可直接启动 stdio MCP 服务并提供 `cua_get_api_reference`、`cua_run_code`、`cua_reset`，无需手工创建 profile 或安装 bundle。它是独立的 MCP 组合，不运行模型回合；不要把 `@deepseek-ai/dsh-cua-mcp` 加到已含 `dsh-base` 的 profile。首次启动会按模板初始化；home 中已存在的 `cua-mcp` profile 则按原样加载，不会被新模板覆盖。MCP 客户端配置应使用实际 `dsh` 可执行文件绝对路径；授权模式、`DSH_HOME` 与工作目录按官方 README 配置。
- **旧 `dsh-agent-loop` `agents` Config**：RC1 中该键校验失败；RC2 为旧 profile 保留兼容读取，启动时忽略其值而不创建 Agent。缺省、假值和空数组不产生日志；其他值每次插件加载记录一条弃用警告。新代码通过 `ctx.agents` API 创建/恢复 Agent，不应继续把 `agents` 当声明式启动列表。
- Release notes 另确认 npm 分发的 CUA helper 已签名、修复旧 `agents` 配置导致的启动失败，并提供上述官方 `cua-mcp` 模板。会话面板展开修复不改变插件配置契约。

官方资料：[RC2 Release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2)、[Computer Use subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/docs/subsystems/computer-use.zh.md)、[CUA package README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/computer-use/cua/README.zh.md)、[cua-mcp bundle README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/computer-use/cua-mcp/README.zh.md)、[CLI profile reference](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/apps/cli/reference/README.zh.md)、[agent-loop README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/packages/core/agent-loop/README.zh.md)、[RC2 CLI manifest](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/apps/cli/package.json)。


## 15. 0.3.0-rc.3：默认值与升级边界

本节按 [RC3 tag](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.3) 核验。RC3 于 2026-12-16 发布为 **Pre-release**；截至 2026-12-17，npm 根包 `@deepseek-ai/dsh` 的 `next` 和 `latest` 均指向 RC3，Node engine 为 `^24.22.3 || >=26.13.1`。发布渠道不代表用户现有安装已经更新。

### 插件 / Profile 影响

- **CUA 默认开启**：`ui-cua.enabled` 默认从 false 变为 true，macOS/Windows 会挂载原生提供方、窗口预览和相关工具。需要关闭的 profile 必须显式设置 `enabled: false`，或在内置插件设置中关闭后重启。应用授权、屏幕录制权限和系统输入授权仍独立生效。
- **内置 computer-use skill 默认提供**：原生提供方 `offerSkill` 默认 true。内置 skill 覆盖相同 registry layer 的用户/自定义同名技能，但项目目录技能仍优先。若不希望自动提供，设置 `offerSkill: false`。
- **Chat preset 工具范围收敛**：内置 `chat` preset 在 Web/Desktop/`sdk-preset` 只提供可用的 `web_search` 与 `web_fetch`；依赖 CUA、工具或工作目录上下文的任务应使用 standard preset，或审查自定义 chat preset 对应的根注册表/上下文行。
- **Session fork**：`session.fork` 不再接受 `origin`。创建侧边对话须通过 `sidechat.fork`；不使用 Client 插件的 Host 集成可按指南用 `ctx.sessionController.forkSession`。此外，fork 截点只接受父 Session 已持久化的事件，不继承仅读取时合成的 interrupted 结束事件。
- **自定义 Session persistence**：`SessionPersistence.create` 的 `parentSource` 从完整子日志 `events` 改为仅包含自有事件的 `continuation`；存储层须等父 writer 已接受的事件落盘、确认父会话存在且前缀长度充分。注意 `ctx.agents.create` 自身的 `parentSource: { sessionId, endSeq }` 请求形状并未因此改名。
- **Agent 测试**：测试/benchmark 注册已构造 Agent 改用 devDependency `@deepseek-ai/dsh-agent-loop-testkit` 的 `registerTestAgent(ctx, agent)`；生产逻辑仍用 `ctx.agents.create/resume/createFromData`，不可把 testkit 用作生产创建 API。
- **pi-ai 1.10 与图片尺寸**：检查 `modelOverrides` 和路由模型 ID 是否引用已移除目录项，并复核 OpenRouter `maxTokens`、`contextWindow` 与 reasoning 档位；模型目录缺少图片维度限制时现在默认为 2000px，自定义 provider 可能需显式配置。
- **仅源码维护者注意**：`cua-native-cleanup` 只处理曾从旧实验目录源码构建 CUA 的残留 native artifacts；新 clone 与一般 npm/桌面用户跳过，不要把删除目录步骤作为常规升级操作。

### RC2 → RC3 官方升级指南

按插件实际触及的 API/数据面选择，而不是机械执行全部条目：

- [agent-testing-register](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/agent-testing-register/guide.zh.md) · [chat-session-stats](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/chat-session-stats/guide.zh.md) · [chat-tools](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/chat-tools/guide.zh.md)
- [computer-use-skill](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/computer-use-skill/guide.zh.md) · [cua-default-enabled](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/cua-default-enabled/guide.zh.md) · [cua-native-cleanup](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/cua-native-cleanup/guide.zh.md)
- [pi-ai-1-10-model-catalog](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/pi-ai-1-10-model-catalog/guide.zh.md) · [pi-image-dimensions](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/pi-image-dimensions/guide.zh.md)
- [session-fork-origin-removed](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-fork-origin-removed/guide.zh.md) · [session-fork-stored-cut](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-fork-stored-cut/guide.zh.md) · [session-persistence-fork-continuation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-persistence-fork-continuation/guide.zh.md)

RC3 release notes also describe CUA virtual pointer / operation trail improvements and macOS/Windows fixes. For native helpers, CUA permissions and actual screen-cast behavior, use the RC3-tagged [Computer Use subsystem](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/subsystems/computer-use.zh.md) and per-platform package README rather than inferring details from release notes.
