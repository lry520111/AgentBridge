# AgentBridge

把一段编程对话交给另一款助手，在同一台电脑上继续使用原项目目录。可以按报错、函数名或一句需求找回历史，选好要保留的问答，再附上任务进度和下一步。

**本版新增**　macOS 和 Linux 现可将所选问答直接写入 DeepSeek Harness（DSH）或 Antigravity 的原生历史。首次使用请先[检查工作区和存储格式](#迁入-dsh-或-antigravity)。这两项功能仍在测试中。

## 下载 0.11.0 测试版

| 系统 | 处理器 | 下载 |
| --- | --- | --- |
| Windows | Intel 或 AMD 64 位 | [安装包 .exe](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-Windows-x64-Setup.exe) |
| macOS 13 及以上 | Apple 芯片（M 系列） | [应用 .zip](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-macOS-arm64.zip) |
| macOS 13 及以上 | Intel | [应用 .zip](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-macOS-x64.zip) |
| Linux 桌面 | x86_64 | [安装包 .deb](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-Linux-x64.deb) · [便携包 .tar.gz](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-Linux-x64.tar.gz) |
| Linux 桌面 | ARM64 / aarch64 | [安装包 .deb](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-Linux-arm64.deb) · [便携包 .tar.gz](https://github.com/lry520111/AgentBridge/releases/download/v0.11.0/AgentBridge-0.11.0-Linux-arm64.tar.gz) |

[版本说明与 SHA-256 校验值](https://github.com/lry520111/AgentBridge/releases/tag/v0.11.0) · [历史版本](https://github.com/lry520111/AgentBridge/releases)

本仓库只提供下载和使用说明。请选择上表中的应用包。GitHub 自动生成的两个 `Source code` 压缩包只含本仓库的说明文件。

### 安装与兼容性

- **Windows**　升级前完全退出 AgentBridge。运行安装包，按当前用户安装。安装包尚未签名。
- **macOS**　在苹果菜单的「关于本机」里确认芯片。直接在 Mac 上解压并将 `AgentBridge.app` 移到「应用程序」。当前只有临时签名，尚未完成 Developer ID 签名、Apple 公证及 Mac 真机验收。系统可能阻止打开，请保留系统安全设置。
- **Linux**　运行 `uname -m` 确认架构。Ubuntu、Debian 桌面可用软件安装器打开 `.deb`。在适用的系统上，安装器会为 `/opt/agentbridge/agentbridge` 注册专用 AppArmor 配置，以支持 Chromium 沙箱。便携包需完整解压并用普通用户运行 `./AgentBridge/agentbridge`，需要兼容的图形运行库与用户命名空间支持。x64 已在 Ubuntu 24.04 WSLg 下通过合成数据测试。ARM64 只核对了包内容和架构，原生桌面安装及真实客户端接续仍需验证。

应用内置运行环境，无需另装 Node.js。请自行安装、登录目标工具并确认项目访问权限。Git 项目需要可用的 Git。

## 第一次迁移

1. 启动后自动扫描当前用户的本地记录。用 `Ctrl + K` 搜索标题或目录，用 `Ctrl + Shift + F` 搜索正文。Mac 用 `⌘ K` 和 `⌘ ⇧ F`。也可点加号选文件，或在「应用设置」更换记录目录、开启 Codex 归档。
2. 选择会话，核对项目路径与分支。如果目录已移动，请手动绑定。点击正文搜索结果可跳到命中消息，再用「选入整轮」保留相关问答。
3. 选择目标工具。长任务建议在「任务交接」填写目标、约束、验证结果和下一步。开启「随迁移附加」后，说明会附在副本最后一条选中的用户消息末尾。请先预览并核对敏感内容。
4. 按环境检查提示操作。若需关闭客户端，先保存工作，完全退出后点击「重新检查」。确认后点击迁移。
5. 在「迁移记录」定位文件、打开目标或复制恢复命令。继续工作前，可先让目标助手概括进度与待办，核对它实际读到的内容。

## 迁入 DSH 或 Antigravity

1. 在目标客户端打开本地工作区，创建一条普通会话。使用 Antigravity 时，请将原项目目录登记到唯一匹配的项目，并使用默认的 `~/.gemini` 数据目录。
2. 保存工作，完全退出目标客户端及其后台进程。在 AgentBridge 中选好来源会话、消息和目标工具，点击「重新检查」。
3. 看到「原生可用」后，点击「迁入 DSH 历史」或「迁入 Antigravity 历史」。应用会备份索引，在原工作区创建一条独立会话，无需导入 ZIP、粘贴文本或发送草稿。遇到占用或不兼容时，请按提示处理。写入失败不会自动切换为其他方式。
4. 再次打开目标客户端，核对新会话的标题、首尾问答与角色。勾选「完成后打开应用」可尝试启动已识别的客户端。在 Mac 和 Linux 上可能还需从侧栏选中新会话。

**Mac 和 Linux 的兼容范围**　DSH 需要工作区索引 v2 或 v3 和默认的 `session.v4.jsonl.zstd` 格式。Antigravity 需要摘要索引 v3、本地会话库 v1 和已登记的项目。客户端升级可能改变存储格式。建议先用非敏感对话验证，确认目标助手能复述任务进度后再继续工作。

**验证进度**　已在 Linux x64 的 Ubuntu 24.04 WSLg 环境中用合成数据验证两条迁移流程和重新扫描，并用两个版本的 DeepSeek 存储组件读回会话。Antigravity 只验证了合成数据库。Mac 仅在模拟环境中验证写入，Linux ARM64 尚未真机运行。Mac 和 Linux 的真实客户端能否显示新会话、模型能否继续任务，仍需实测。

## 支持的工具

以下五款产品都可作为来源，前提是本机有可读取的对话记录。目标能力会随客户端版本、安装路径及本地存储方式而变化。

| 目标 | 能带过去什么 |
| --- | --- |
| Codex | 创建独立会话副本，尝试核对历史列表。若登记未成功，可复制 `codex resume` 命令尝试恢复。Linux 通过终端继续。 |
| Claude Code | 创建项目会话副本，通过本机 Claude Code 的 `--resume` 恢复。此版本未做客户端实测。 |
| Gemini CLI | 生成导入文件，通过 `--session-file` 导入。重复导入会新建会话。 |
| DeepSeek Harness | 三个平台均可迁入兼容的原生工作区，也可手动选择导出 ZIP。Windows 适配桌面版 0.3.0-rc.4。 |
| Antigravity | 三个平台均可实验性写入兼容的原生历史，也可复制交接文本。Windows 适配桌面版 2.42.0。 |

若目标产品未列出，可以使用「复制 Markdown」。预览后复制所选问答及主动附加的交接说明，另行粘贴到目标工具。复制上限为 2 MiB，系统剪贴板可能保留或同步内容。

**接续已有任务**　点击「核对上次迁移」或「迁移记录 → 核对状态」，查看两端从上次迁移以来的变化。核对不会拼接或改写历史。旧版记录可能缺少源摘要，导入文件和草稿只能检查文件本身。Antigravity 的新增步骤可能包含工具活动。

## 数据与隐私

- AgentBridge 在本机执行迁移，保留原会话，沿用当前工作区。不会复制项目文件、切换 Git 提交或同步到另一台电脑。
- 迁移范围限于所选可见文字和开启的交接说明。模型私有记忆、隐藏推理、工具调用、附件、账号和运行中的进程不会随迁移恢复。目标模型可能截断或压缩长对话。
- 正文搜索只查找脱敏后的可见对话，不保存检索词或正文索引。单文件搜索上限 32 MiB，常规预览上限 128 MiB。损坏、正在写入或超限的文件可能被跳过。
- 脱敏规则可能遗漏敏感信息，复制或迁移前请自行核对。继续对话时目标工具可能按其设置将上下文发送给模型服务。
- 本地迁移记录包含路径、短标题、校验摘要和时间。原生写入备份的索引及交接文件可能包含敏感信息。卸载会保留这些数据，请妥善管理。

## 校验下载文件

在下载目录运行对应命令，替换为实际文件名，并和[本版发布页](https://github.com/lry520111/AgentBridge/releases/tag/v0.11.0)中的同名文件校验值对照。

| 系统 | 示例命令 |
| --- | --- |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 -LiteralPath .\AgentBridge-0.11.0-Windows-x64-Setup.exe` |
| macOS | `shasum -a 256 AgentBridge-0.11.0-macOS-arm64.zip` |
| Linux | `sha256sum AgentBridge-0.11.0-Linux-x64.deb` |
