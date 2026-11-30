# 文件写入、完整性验证与覆盖证据

本参考把写保护、整篇重建、搜索覆盖和文档格式断言落实为可重复的检查步骤。任何写路径都必须服从当前工具 schema、权限与用户授权；备份、CLI 和 fallback 都不是提权手段。

## 1. 两套写路径不可混用

### Harness 文件工具：read-before-write policy

当当前 composition 挂载了 fs-observation-policy 时：
- tools.write 覆盖已有文件前，当前 Session 必须读取目标并持有未过期的 observation；版本变化会以 FS_STALE_VERSION 拒绝。
- tools.edit 必须先读取目标，且写入时仍匹配所观察版本。
- tools.write 的新建与覆写不同：新建走 create-if-absent；读取缺失目标会记录 absence，后续受保护创建仍需防止并发创建者。
- observation 不跨 Session resume 持久化；恢复会话后，受保护的覆盖/编辑必须重新读取。
- 没有挂载该 policy 的 composition 不应被误认为自动具有这道 read-before-write 门禁；检查有效 composition 和 provider。

### dsh-ops 文件 API：expectedRevision CAS

- ops_write_file 覆盖已有目标时，expectedRevision 必须是 ops_stat 或读取回执中的精确 SHA-256 revision。
- 创建新文件时必须传 literal "absent"；不得用 null、空字符串或省略字段替代。
- ops_edit_file 必须传读取/stat 得到的 expectedRevision；revision 过期时拒绝发布，重新读取并重新计算编辑。
- ops_replace 不接受调用方 expectedRevision；它内部冻结候选集、复核文件版本并原子发布。不要把它写成 caller-supplied CAS。
- CAS 不授予路径权限；read-only、credential fence、workspace policy 和 sandbox 仍然有效。

**不要混淆两者**：Harness observation 回答“这个 Session 是否观察过目标及版本是否仍新鲜”；dsh-ops CAS 回答“调用者传入的 revision 是否仍匹配”。按实际使用的 API 遵循对应契约，不要认为“读过就不用 revision”，也不要认为“带 revision 就自动满足另一套读前策略”。

## 2. 整篇覆盖式改写端到端流程

1. **检查与备份**：检查 git status、现有 diff 和目标文件；确认备份路径在允许范围内。先做保留权限/时间戳等元数据的备份（例如获准环境中的 cp -p 或等价受控复制）。若无法创建并验证备份，不覆盖原文件。
2. **取得原 revision**：备份后执行 stat/读取，记录精确 revision；备份动作本身不是 CAS，也不代表源文件未被并发修改。
3. **分页重建全文**：使用有界读取重建所有页面。逐页检查结果状态、顶层 complete/pending、每文件 complete/nextOffset/error、物理行号和截断标记；在任何一项不完整时停止写入。
4. **变换前置断言**：在内存中执行文本变换；先检查锚点唯一、应存在的标题/表格/代码围栏存在、目标计数符合预期，再构造新内容。
5. **CAS 提交**：使用对应路径的 expectedRevision 写入。单次请求大小、跨文件事务能力和原子发布范围以当前 schema 为准；超过单次 payload 上限时先设计安全暂存/分块流程，不能把多次写入描述成一个事务。
6. **双向核算**：回读新文件并计算行/块的多重集差异：removed = before − after，added = after − before。必须按多重集计数而不是普通 set，以保留重复行/重复块。将每项归类为“预期变化”或“意外变化”；意外新增和意外丢失都必须为 0。
7. **回读和恢复校验**：检查新 revision、工作区 diff、关键锚点和备份可恢复性。发生 revision conflict 时重新读取并重新计算变换；对旧 revision 盲目重试可能覆盖并发修改。

## 3. 搜索与读取结果的三态覆盖判读

| 状态 | 证据 | 可以得出的结论 |
|---|---|---|
| 完整成功 | 调用完成，扫描/分页完整；逐文件读取无 error 且完整 | 可按准确总数报告匹配 |
| 部分覆盖 | RESULT_PARTIAL、status=partial、scanComplete=false、pageComplete=false、truncatedBy、gap/skip reason、未完成分页或逐文件 error | 只能报告已观察下界与缺口；不可宣称无命中 |
| 完整无命中 | scanComplete=true、pageComplete=true、matchedTotal=0，且无 skip/error 候选 | 才能断言当前查询范围内没有匹配 |

搜索响应核对 scanComplete、pageComplete、matchedTotal、matchedObserved、truncatedBy 和 skipReasons。matchedObserved 是观察到的下界，不等同于准确总数；matchedTotal 缺失时不能推断总数为零。读取响应还需逐文件检查 complete、nextOffset、error，而不是只看顶层 pending。

分页期间保持 pattern、glob、includeHidden、cwd 和其它范围参数一致；修改查询定义后从头开始。Windows DSH 环境使用会话 cwd 下的窄相对路径；不要把盘符根路径（例如 C:/）当成 ops_glob 工作区搜索根。includeHidden 等分页绑定参数变化时，应按工具提示从头搜索。

## 4. Markdown/GFM：格式就是内容

把文档结构验证写成实际可计数断言，而不是仅做肉眼检查：

- 标题：统计标题总数；逐级检查 H1/H2/H3 是否连续、是否符合原有层级约定。
- 代码围栏：统计开/闭 fence，计数必须为偶数；确认语言标签与围栏配对。
- 表格：表头、分隔行和每个数据行列数一致；例如四列表格的每个数据行必须恰好 4 列。
- 单元格内字面管道符必须转义，例如 (mjs\|cjs\|js)，否则会被解析为额外列。
- 嵌套代码示例必须使用不同 fence 长度（例如外层 ~~~~，内层为较短 fence）；避免相同围栏提前结束外层块。
- 检查空行、列表续行、链接闭合与文件尾换行；运行仓库已有 Markdown lint/skill validator（若存在）。

常见断言表达式（将 expected 替换为本文件的目标计数）：

~~~~js
assert.equal(headingCount, expectedHeadings);
assert.equal(fenceCount % 2, 0);
assert(tableRows.every(row => countGfmColumns(row) === expectedColumns));
assert.equal(unexpectedRemoved.length, 0);
assert.equal(unexpectedAdded.length, 0);
~~~~

## 5. 报告时的证据边界

- “工具成功”只说明工具调用完成；业务完整性还需检查覆盖状态、影响状态与后置条件。
- “没搜到”必须带有完整扫描/分页证据；部分扫描的空数组不是零匹配证明。
- 验证失败或证据缺失时，报告实际完成范围和缺口，不能把推测写成通过。
- 权限拒绝、凭据围栏或 sandbox 拒绝时停止；不得用 FastCtx、CLI、裸 shell 或另一个 provider 重做相同受保护写入。
