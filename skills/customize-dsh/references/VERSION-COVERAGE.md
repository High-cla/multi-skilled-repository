# DSH 版本与升级资料覆盖索引

> 核验日期：**2026-12-17**。本文件是版本导航和资料覆盖账本，不是完整 API 手册、兼容性矩阵，也不证明某个版本的全部行为都已被记录。

## 结论摘要

- 上游仓库：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)，默认分支 master。
- 当前 master HEAD：[d87fa15ef2c744cab21b4684eb7bd3d882c36a39](https://github.com/deepseek-ai/deepseek-harness/commit/d87fa15ef2c744cab21b4684eb7bd3d882c36a39)，于 2026-12-16 合入 RC3 release sync；最新候选 tag `dsh-v0.3.0-rc.3` 指向 [181d6850adc0aee018af2e4d66def7f42f23e3be](https://github.com/deepseek-ai/deepseek-harness/commit/181d6850adc0aee018af2e4d66def7f42f23e3be)。
- 最新 GitHub Release：[dsh-v0.3.0-rc.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3)，发布于 2026-12-16，标记为 **Pre-release**，不是 stable。
- GitHub Releases API 本次返回 **49 条 Release 记录**，全部为 alpha/rc 预发布版本；这不等于仅有 49 个 Git tag。
- 当前 GitHub tag API 返回 **50 个 DSH tag**，其中另有 **1 个无对应 Release 页面记录的 tag**：dsh-v0.1.5-rc.3。本次未找到可确认的 Release 发布时间或单独发布说明，不能自行补造。
- 历史 persistence archive 另保留 **10 个早期 archive-only 版本标识**，不在当前 Release/tag API 返回清单中。合计可识别 **60 个不同版本标识**（49 Release + 1 tag-only + 10 archive-only），不是 60 个已发布 Release。
- 官方当前 docs/upgrade-guide 有 **24 个版本目录**、**289 个英文 guide.md**。这是迁移文件库存，不表示每篇都适用于插件，也不表示每个 Release 都有完整版本手册。
- **覆盖结论**：上游资料丰富但分散；没有证据能认证所有 Release 都有完整、版本化的产品手册。Release notes、升级指南和 persistence schema 是互补证据，不能相互替代。

## 1. 当前 GitHub Release 清单

下表逐条列出本次 Release API 返回的 49 条记录。日期为 GitHub published_at（UTC），不是 commit author date。所有记录的 prerelease=true。

| Release tag | 发布日期（UTC） | 状态 |
|---|---:|---|
| [dsh-v0.3.0-rc.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3) | 2026-12-16 | Pre-release |
| [dsh-v0.3.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2) | 2026-12-14 | Pre-release |
| [dsh-v0.3.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1) | 2026-12-12 | Pre-release |
| [dsh-v0.3.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-alpha.1) | 2026-12-11 | Pre-release |
| [dsh-v0.2.3-alpha.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4) | 2026-12-05 | Pre-release |
| [dsh-v0.2.3-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3) | 2026-11-28 | Pre-release |
| [dsh-v0.2.3-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.2) | 2026-11-22 | Pre-release |
| [dsh-v0.2.3-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.1) | 2026-11-22 | Pre-release |
| [dsh-v0.2.2-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.5) | 2026-11-18 | Pre-release |
| [dsh-v0.2.2-rc.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.4) | 2026-11-17 | Pre-release |
| [dsh-v0.2.2-rc.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.3) | 2026-11-13 | Pre-release |
| [dsh-v0.2.2-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.2) | 2026-11-11 | Pre-release |
| [dsh-v0.2.2-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.1) | 2026-11-04 | Pre-release |
| [dsh-v0.2.2-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-alpha.3) | 2026-11-03 | Pre-release |
| [dsh-v0.2.1-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.5) | 2026-10-30 | Pre-release |
| [dsh-v0.2.2-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-alpha.2) | 2026-10-28 | Pre-release |
| [dsh-v0.2.1-rc.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.4) | 2026-10-28 | Pre-release |
| [dsh-v0.2.1-rc.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.3) | 2026-10-23 | Pre-release |
| [dsh-v0.2.1-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.2) | 2026-10-17 | Pre-release |
| [dsh-v0.2.1-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.1) | 2026-10-17 | Pre-release |
| [dsh-v0.2.1-alpha.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.5) | 2026-10-16 | Pre-release |
| [dsh-v0.2.1-alpha.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.4) | 2026-10-15 | Pre-release |
| [dsh-v0.2.1-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.3) | 2026-10-14 | Pre-release |
| [dsh-v0.2.1-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.2) | 2026-10-09 | Pre-release |
| [dsh-v0.2.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.1) | 2026-10-03 | Pre-release |
| [dsh-v0.2.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.0-rc.2) | 2026-09-29 | Pre-release |
| [dsh-v0.2.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.0-rc.1) | 2026-09-28 | Pre-release |
| [dsh-v0.1.7-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.7-rc.2) | 2026-09-24 | Pre-release |
| [dsh-v0.1.7-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.7-rc.1) | 2026-09-23 | Pre-release |
| [dsh-v0.1.7-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.7-alpha.2) | 2026-09-22 | Pre-release |
| [dsh-v0.1.7-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.7-alpha.1) | 2026-09-22 | Pre-release |
| [dsh-v0.1.6-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.6-alpha.2) | 2026-09-17 | Pre-release |
| [dsh-v0.1.6-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.6-alpha.1) | 2026-09-15 | Pre-release |
| [dsh-v0.1.5-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.5-rc.2) | 2026-09-10 | Pre-release |
| [dsh-v0.1.5-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.5-rc.1) | 2026-09-10 | Pre-release |
| [dsh-v0.1.5-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.5-alpha.2) | 2026-09-09 | Pre-release |
| [dsh-v0.1.5-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.5-alpha.1) | 2026-09-08 | Pre-release |
| [dsh-v0.1.3-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.3-alpha.2) | 2026-09-07 | Pre-release |
| [dsh-v0.1.3-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.3-alpha.1) | 2026-09-04 | Pre-release |
| [dsh-v0.1.2-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-rc.1) | 2026-09-03 | Pre-release |
| [dsh-v0.1.2-alpha.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-alpha.5) | 2026-09-02 | Pre-release |
| [dsh-v0.1.2-alpha.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-alpha.4) | 2026-09-01 | Pre-release |
| [dsh-v0.1.2-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-alpha.3) | 2026-08-31 | Pre-release |
| [dsh-v0.1.2-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-alpha.2) | 2026-08-30 | Pre-release |
| [dsh-v0.1.2-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.2-alpha.1) | 2026-08-27 | Pre-release |
| [dsh-v0.1.1-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.1-rc.2) | 2026-08-21 | Pre-release |
| [dsh-v0.1.1-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.1-rc.1) | 2026-08-21 | Pre-release |
| [dsh-v0.1.0-rc.8](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.0-rc.8) | 2026-08-19 | Pre-release |
| [dsh-v0.1.0-rc.7](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.1.0-rc.7) | 2026-08-17 | Pre-release |

来源：[GitHub Releases](https://github.com/deepseek-ai/deepseek-harness/releases) · [Releases API](https://api.github.com/repos/deepseek-ai/deepseek-harness/releases?per_page=100)

### Release 之外的版本记录

**当前 tag API 有、Release API 没有的记录**

- dsh-v0.1.5-rc.3 — commit a4c74a91e06b00fe0b0937bde982170c526cc842。本次能确认 tag 存在，但未确立发布时间、独立 Release notes 或完整迁移资料。来源：[GitHub tags API](https://api.github.com/repos/deepseek-ai/deepseek-harness/tags?per_page=100)。

**历史 persistence archive 保存、当前 Release/tag API 清单未返回的 10 个版本标识**

- dsh-v0.0.1-rc.1、dsh-v0.0.1-rc.2、dsh-v0.0.1-rc.3、dsh-v0.0.1-rc.4、dsh-v0.0.1-rc.5
- dsh-v0.1.0-rc.1、dsh-v0.1.0-rc.2、dsh-v0.1.0-rc.3、dsh-v0.1.0-rc.5、dsh-v0.1.0-rc.6

这些历史条目来自 [persistence release archive](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/persistence-changes/releases/README.md)。archive 记录 Session writer version、schema roots/types 及相邻变化，明确属于历史重建材料，不能由此推断完整产品变化、一般插件 API 兼容性或发布渠道状态。空 persistence diff 也不代表产品整体没有变化。

## 2. 官方升级指南目录

本次读取的上游 docs/upgrade-guide 目录包含以下 24 个版本目录：

- [v0.1.7-rc.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.1.7-rc.2)
- [v0.2.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.0-rc.2)
- [v0.2.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-alpha.1)
- [v0.2.1-alpha.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-alpha.2)
- [v0.2.1-alpha.3](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-alpha.3)
- [v0.2.1-alpha.4](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-alpha.4)
- [v0.2.1-rc.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-rc.1)
- [v0.2.1-rc.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-rc.2)
- [v0.2.1-rc.3](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-rc.3)
- [v0.2.1-rc.4](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.1-rc.4)
- [v0.2.2-alpha.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-alpha.2)
- [v0.2.2-alpha.3](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-alpha.3)
- [v0.2.2-rc.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-rc.1)
- [v0.2.2-rc.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-rc.2)
- [v0.2.2-rc.3](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-rc.3)
- [v0.2.2-rc.4](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-rc.4)
- [v0.2.2-rc.5](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.2-rc.5)
- [v0.2.3-alpha.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.3-alpha.1)
- [v0.2.3-alpha.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.3-alpha.2)
- [v0.2.3-alpha.3](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.3-alpha.3)
- [v0.2.3-alpha.4](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.2.3-alpha.4)
- [v0.3.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.3.0-alpha.1)
- [v0.3.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.3.0-rc.1)
- [v0.3.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide/v0.3.0-rc.2)

官方递归树本次包含 289 个英文 guide.md。中文配对文件和 pairing metadata 是不同文件，不计入上述英文 guide 数量。目录的版本名代表该变更被记录的版本边界，不能据此将目录名直接当成目标版本。

### RC2 → RC3（`v0.3.0-rc.2/`）迁移指南清单

该目录的 11 组指南记录从 RC2 继续升级时发生的变更。按插件实际触及的 API/数据面筛选，不要求每个插件逐篇执行：

| Guide | 影响面 |
|---|---|
| [agent-testing-register](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/agent-testing-register/guide.zh.md) | 测试中用 `registerTestAgent(ctx, agent)` 替代已移除的 `ctx.agents.register()`；生产仍走 Agent Registry。 |
| [chat-session-stats](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/chat-session-stats/guide.zh.md) | 自定义 Chat UI 的旧 snapshot/计时 API 与 `sessionStats` projection。 |
| [chat-tools](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/chat-tools/guide.zh.md) | Web/Desktop/`sdk-preset` 内置 Chat preset 工具收敛为 web_search/web_fetch。 |
| [computer-use-skill](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/computer-use-skill/guide.zh.md) | 原生 CUA `offerSkill` 默认开启；检查同名 skill 优先级和本地覆盖。 |
| [cua-default-enabled](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/cua-default-enabled/guide.zh.md) | `ui-cua.enabled` 默认 true；需要 opt-out 的 profile 必须显式关闭。 |
| [cua-native-cleanup](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/cua-native-cleanup/guide.zh.md) | 仅旧实验性 CUA 源码构建目录的残留产物清理；新 clone/普通用户跳过。 |
| [pi-ai-1-10-model-catalog](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/pi-ai-1-10-model-catalog/guide.zh.md) | pi-ai 1.10 模型 ID、OpenRouter token 上限及 reasoning 档位变更。 |
| [pi-image-dimensions](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/pi-image-dimensions/guide.zh.md) | 缺失图片维度上限时默认 2000px；自定义 provider 可能需显式值。 |
| [session-fork-origin-removed](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-fork-origin-removed/guide.zh.md) | `session.fork` 删除 `origin`；侧边对话走 `sidechat.fork`。 |
| [session-fork-stored-cut](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-fork-stored-cut/guide.zh.md) | fork 截点限于已持久化事件；不再继承读取时补出的中断轮次结束事件。 |
| [session-persistence-fork-continuation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/docs/upgrade-guide/v0.3.0-rc.2/session-persistence-fork-continuation/guide.zh.md) | 自定义 `SessionPersistence.create` 改用 `parentSource.continuation`，并校验父前缀已持久化。 |


### 逐版本迁移选择规则（必须遵守）

以下规则来自官方 [dsh-doc/references/upgrading.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/preset/agent-preset/skills/dsh-doc/references/upgrading.md)：

1. **目标版本**：读取正在运行的安装版本；用户明确指定目标版本时才改用指定值。不要用 master HEAD 或 registry dist-tag 替代本机版本。
2. **起始版本**：必须优先拿到精确版本（旧安装、lockfile、用户提供、插件历史等）。engines.dsh 或依赖范围只能约束候选版本，不能当作精确起点。起点不精确时先按候选 guide 与插件实际引用的 API 比对；只有迁移顺序或数据安全取决于它时才需要补问。
3. **影响面**：先看插件 imports、patch 中包名与 row、Config 字段、Service、Event、Client Slot、命令、存储数据；只读涉及这些 surface 的指南。
4. **相邻迁移**：upgrade-guide/v<T>/ 描述从 vT（被离开的版本）升级到后继版本的变化。从 vA 升至已发布 vB，应按发布顺序读取 vA 起、直到但不包括 vB 的目录；逐段迁移，不跳过中间版本。
5. **未发布 checkout**：目标若为版本 vB 的 checkout / 未发布构建，还要检查 vB/ 目录，因为其中可能记录 vB 之后、但已进入当前 checkout 的 breaking change。起始若是 vA checkout，同理检查 vA/ 目录。
6. **读取策略**：已安装 DSH 使用安装目录中的 docs/upgrade-guide/README.md（该索引按版本列出 guides）；source checkout 没有同一索引时，读取所选版本目录下每个 guide.md 顶部的 description。中文任务读 guide.zh.md。报告实际读取的 guides 和跳过的 guides 及原因；缺少必要 guide/docs 时明确写明，不可拿另一版本资料代替。

官方 upgrading reference 是当前工作流规范；本技能不把 280 篇 guide 全量复制到正文，而应先按真实影响面筛选。

**全技能审查补充**：仅统计 guide 数量并不能表示覆盖完整。审查 RC3 tag 的 guide tree 和官方 `dsh-doc` 导航后，发现早期插件管理/CLI/凭据和展示元数据迁移此前没有专题索引，且主参考中的 ToolExecutor/conditional-tools 资料容易被误读为当前 API。已在 [`AUTHORITATIVE-SOURCES.md` 的早期迁移与呈现资料索引](AUTHORITATIVE-SOURCES.md)补入代表性 guide、目标版本边界和遗漏的官方作者参考；这仍是按主题导航，不等同于逐篇复述 289 篇指南。

## 3. 当前 npm 主入口包 dist-tags

核验对象是 **npm 根包 @deepseek-ai/dsh**，不是任意 @deepseek-ai/dsh-* 子包。

| dist-tag | 解析版本 | 解释 |
|---|---|---|
| next | 0.3.0-rc.3 | 当前 RC 渠道；预发布版本 |
| latest | 0.3.0-rc.3 | 当前 latest dist-tag 也指向预发布版本，不代表 stable |
| alpha | 0.3.0-alpha.1 | alpha 渠道；预发布版本 |

来源：[npm registry metadata](https://registry.npmjs.org/@deepseek-ai/dsh)（本次于 2026-12-17 实时读取）· [npm package versions](https://www.npmjs.com/package/@deepseek-ai/dsh?activeTab=versions)。

**不要把发布渠道等同于本机运行时。** 已存在的全局安装、项目本地安装、Desktop 自带 runtime 或 lockfile 固定依赖可能仍停留在其他版本。实际判断应核对当前命令命中的 dsh 可执行文件绝对路径、该可执行文件输出的 dsh --version、对应 CLI 包 manifest / engines.node、包来源和 lockfile 中根包的精确版本。

例如 RC5 CLI 的 Node engine 为 >=24.9.0，RC1、RC2 与 RC3 为 ^24.22.3 || >=26.13.1；只有实际运行相应 CLI 才能把对应范围作为要求。对应官方 manifest：[RC5](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/apps/cli/package.json) · [RC1](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.1/apps/cli/package.json) · [RC2](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.2/apps/cli/package.json)。

## 4. 版本覆盖风险与本技能处理方式

| 风险 | 本次发现 | 应对 |
|---|---|---|
| Release / tag 不等价 | Release API 有 49 条；另有 tag-only 和 archive-only 版本 | 分别记录，不合并成同一种 Release |
| GitHub 最新版不等于 npm latest | GitHub 最新 Release 与 npm `next`/`latest` 当前指向 RC3，但三者仍不是 stable 通道证明 | 同时查 Release、Git tag、root npm dist-tag |
| npm tag 不等于现有安装 | `next`/`latest` 已指向 RC3，但旧全局安装/lockfile 可仍为 RC5 或更早 | 读取实际 CLI 路径与版本 |
| 升级目录命名易误读 | vT 是起始/离开版本 | 逐段按官方 upgrading.md 路径选 guide |
| Release notes 覆盖面不完整 | 发行说明不是 API 手册 | 涉及 API 时还需目标 tag 的 README/config catalog/source/test |
| persistence archive 不是产品历史 | 仅描述持久化结构快照 | 不推断 UI/插件/CLI/runtime 兼容性 |
| 官方文档跨目录分散 | Skills、package README、CLI reference、config/tool catalog、subsystem、upgrade-guide 分散 | 先读取上游 dsh-doc navigation，再按任务主题跟进 |

### 每次同步 DSH 版本时的核对清单

- [ ] 读取 Release API（分页）并记录状态、发布时间、目标 tag/commit。
- [ ] 读取 tag API（分页），单列没有 Release 对应项的 tag。
- [ ] 读取 root npm @deepseek-ai/dsh 的 latest/next/alpha 等 dist-tag；不要用子包代替根包。
- [ ] 在当前 tag 读取 CLI/package manifest、Node engine、config catalog、tool catalog 和受影响包 README。
- [ ] 检索相邻版本目录，只读取实际影响 surface 的 guide.zh.md / guide.md，保留引用及 skipped 依据。
- [ ] 对 Session 持久化变化另查 persistence archive 和 schema，但不把 archive 当作通用 changelog。
- [ ] 为已确认的 breaking change 添加测试 / eval；明确哪些只在 Release notes 声明、哪些有源码/测试进一步证实。
- [ ] 标注未核实的 API、权限、runtime 和恢复行为，不从版本号或相似接口猜测。
- [ ] 写清核验日期和 commit；新候选出现时重做渠道和版本核对，不只修改标题日期。

## 5. 核验来源入口

- [GitHub Releases](https://github.com/deepseek-ai/deepseek-harness/releases)
- [GitHub tags API](https://api.github.com/repos/deepseek-ai/deepseek-harness/tags?per_page=100)
- [GitHub Releases API](https://api.github.com/repos/deepseek-ai/deepseek-harness/releases?per_page=100)
- [Official upgrade-guide tree](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/upgrade-guide)
- [Official dsh-doc skill](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/preset/agent-preset/skills/dsh-doc)
- [Official dsh-upgrade-plugin skill](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/preset/agent-preset/skills/dsh-upgrade-plugin)
- [Persistence changes archive](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs/persistence-changes/releases)
- [npm root package registry metadata](https://registry.npmjs.org/@deepseek-ai/dsh)
