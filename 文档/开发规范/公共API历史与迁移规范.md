# 公共 API 历史与迁移规范

已对世界作者或外部调用方发布的类、方法和跨版本调用接口需要公开参考页。内部辅助函数和仅用于预览的设计另行维护。文件格式版本属于工程协议；同时改变 SDK 的调用行为时，再关联对应 API 历史。目前仓库中的公共接口尚处于设计阶段。

## 追溯与格式

从重大变更记录、发布说明、`git blame` 和 `git log -L` 找到实现变更，打开关联 PR 核对实际内容。直接提交时，在后续文档提交中引用已存在的实现提交，避免自引用。没有真实出处的草案标为“待实现”。[Electron 迁移指南](https://www.electronjs.org/zh/docs/latest/development/api-history-migration-guide)

API 标题后留一空行，紧接 HTML 注释，内部围栏标记为 `YAML history`。注释起止标记独占行，结束后留空行。YAML 使用两空格缩进，不添加 YAML 注释。`added` 和 `deprecated` 各最多一条；`changes` 可有多条，每条必填 `description`。描述用双引号包裹，从调用者视角简述已经发生的变化。适用时填写 `breaking-changes-header`，其值是重大变更章节的真实锚点。一个变更涉及多个公共 API 时，在每个受影响条目下登记。移除 API 后仍保留迁移说明。[官方格式](https://www.electronjs.org/docs/latest/development/style-guide#api-history) · [上游 schema](https://github.com/electron/electron/blob/main/docs/api-history.schema.json)

以下是上游样本，节选自 Electron 的历史示例。链接属于 Electron 自己的 API。

~~~~markdown
#### `win.getTrafficLightPosition()`

<!--
```YAML history
added:
  - pr-url: https://github.com/electron/electron/pull/22533
```
-->
~~~~

## Narra 适配

[本项目历史模式](公共API历史模式.json)沿用上游字段和数组约束。来源写真实主 PR 的 `pr-url`；直接提交可用 **Narra 扩展** `commit-url`。每项恰有一种来源；提交链接含完整对象 ID。检查器根据项目规范远程验证来源仓库，解析 `breaking-changes-header` 到本项目的中文重大变更文档。格式检查可离线运行，评审核实记录指向真实行为变化。上游示例和夹具不会成为 Narra 的发布历史。

目标命令 `pnpm lint:api-history` 由 [M1-02](../开发计划/M1独立世界启动.md#m1-02) 实现；当前没有可运行脚本。检查器识别公共参考页的标题及紧随的 HTML 注释，跳过教程代码围栏。解析 YAML 并应用 JSON Schema，另查位置、空行、缩进、描述引号、项目来源与实际锚点。

| 夹具 | 预期 |
|---|---|
| 有效新增 PR、独立的有效提交来源条目 | 均通过，每项只有一个来源 |
| 错拼 `pr_url`、两个来源、空数组、重复 `added`、`changes` 缺描述 | 失败并定位字段；解析阶段拒绝重复 YAML 键 |
| 锚点不存在、正文把历史块与标题隔开 | 失败并定位标题或引用 |
| 设计草案、内部函数、教程里嵌套的样本 | 按所在范围处理，不计为真实 API 历史 |

## 任务卡：弃用检查点 API

适用时机为真实发布的接口需要弃用或改变返回语义，负责者为该包维护者。下面用 `createCheckpoint()` 推演，当前该方法没有实际发布记录。

1. 提取旧签名、成功语义和调用方夹具。若由返回提交 ID 演进为返回包含同步状态的对象，提供兼容入口或具体迁移步骤，并验证离线存档仍能报告本地成功。
2. 在重大变更章节列出旧用法、替代用法、适用版本与锚点。行为变化列在 `changes`，明确弃用的原入口列在 `deprecated`。存在真实来源后补齐历史块。
3. 用旧调用方验兼容入口，新调用方验证远程失败与本地成功。比较返回形状、本地引用及 UI 状态。兼容承诺不成立时恢复旧入口或推迟移除。
4. 交接参考页、迁移说明、测试夹具、lint 结果及版本。Electron 升级只在影响 Narra 公开行为时触发相应条目，其余追踪于桌面升级记录。
