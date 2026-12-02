# Electron 开发规范

适用范围为 Electron 桌面代码及直接调用 Electron API 的适配器。下表区分官方规则和 Narra 的实现选择；独立世界可采用自己的框架。开发时对照项目锁定版本的文档与类型，`latest` 用于发现新规则。

| 主题 | 官方依据 | Narra 落地与验证 |
|---|---|---|
| JS 编码风格 | 类用 PascalCase、API 集合用 camelCase；JS 文件名用连字符；文件末尾换行，使用跨平台路径和临时目录 API。[编码风格](https://www.electronjs.org/zh/docs/latest/development/coding-style) | JS 风格交给 lint。普通 TS 模块的连字符命名、React 组件的 PascalCase 和 TS strict 属于项目约定。平台测试用 `path.join`、`os.tmpdir()` 创建中文路径 |
| 进程模型 | 主进程管理应用和窗口，renderer 展示页面，preload 在受控边界暴露功能。[进程模型](https://www.electronjs.org/zh/docs/latest/tutorial/process-model) | 主进程持有窗口注册表和启动会话，Git、构建和模型流异步执行。验收时在持续构建期间操作桌面管理窗口 |
| IPC | 双向请求使用 `ipcRenderer.invoke` 与 `ipcMain.handle`，preload 通过 `contextBridge` 封装允许的方法。[IPC 指南](https://www.electronjs.org/zh/docs/latest/tutorial/ipc) | 管理页按用途暴露方法，避免转发通用 channel、event 或任意文件操作。分别测试管理页、子帧和游戏窗口发出的同一请求 |
| 安全 | 隔离上下文、启用沙箱、限制页面的 Node 权限，核对 IPC 发送方并限制导航和窗口创建。[安全指南](https://www.electronjs.org/zh/docs/latest/tutorial/security) | 游戏页使用 `nodeIntegration: false`、`contextIsolation: true`、`sandbox: true`，独立于管理 preload。按来源检查导航和弹窗。本机游戏后端仍按其 OS 权限执行 |
| API 变更 | 从重大变更、发布记录及实际 PR 追溯，按 Style Guide 写历史块。[迁移指南](https://www.electronjs.org/zh/docs/latest/development/api-history-migration-guide) · [历史块格式](https://www.electronjs.org/docs/latest/development/style-guide#api-history) | 逐项查找受影响的应用调用点。Narra 可观察的公共行为变化按[项目历史规范](公共API历史与迁移规范.md)登记 |

## 管理页创建存档的调用路径

以下为待实现的接口示意：

```ts
// 管理窗口的 preload
contextBridge.exposeInMainWorld('narra', {
  createCheckpoint: (worldId: string, name: string) =>
    ipcRenderer.invoke('world:create-checkpoint', { worldId, name })
})
```

在主进程按顺序检查：`event.sender` 是否对应已注册管理窗口，`senderFrame` 是否存在且为该窗口的顶层 frame，管理页协议与来源是否匹配。将 payload 当作 `unknown` 解析，再用 `worldId` 查该会话有权操作的世界。只向 Git 管理器传递已解析 ID 和存档名。消息正文里的窗口 ID 或单独一个 localhost 主机名均不足以确认身份。

| 输入 | 断言 |
|---|---|
| 管理窗口操作已注册的世界 | 只调用一次 Git 管理器，结果可序列化 |
| 游戏页、未登记窗口或管理页子帧请求同一操作 | 请求被拒绝，Git 引用、进度与会话都未改变 |
| 合法窗口给出无权限的世界 ID、系统路径或损坏参数 | 不启动命令，日志只含错误阶段与标识 |
| 健康检查重定向到外部，或游戏尝试导航到管理页 | 拒绝此导航，不能得到管理 preload |

## Windows 进程与版本升级

按启动会话管理进程树。工具使用已验证的绝对路径，例如用受管 Node 执行 pnpm 的 JS 入口并传参数数组，避免 Windows 批处理转义差异。启动超时、取消、关闭窗口和退出应用共用幂等清理逻辑。用孙进程占用端口，另开一个独立世界，清理后核验 PID、端口及另一会话。[M1-05 任务](../开发计划/M1独立世界启动.md#m1-05)

首版维护一个受支持的 Electron 主版本并锁定精确版本。升级先记录起止版本及对应 Chromium/Node 变化，逐主版本阅读官方清单。对每项变更记录调用点、受影响包、迁移办法、回归结果或无影响的检索依据。复测两个窗口的 IPC、进程回收、旧世界启动、Git 恢复、候选激活与 Windows 安装升级。Electron 内置 Node 和世界的受管 Node 各核对一次。[重大变更](https://www.electronjs.org/zh/docs/latest/breaking-changes) · [M5 升级演练](../开发计划/M5Windows发行与维护.md#m5-02)
