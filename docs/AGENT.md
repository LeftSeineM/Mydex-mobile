# Mydex-agent · Windows / Linux / macOS

Windows x64 0.1.12 · Linux / macOS 0.1.9

推荐将下面同一段指令发给电脑上的 Agent。它会识别系统与 CPU，下载相应版本。

> 请阅读 https://app.leftseinem.com/agent-guide.html ，检查本机系统、CPU 架构、运行环境和已安装的编程工具。从 https://app.leftseinem.com/agent/latest.json 下载并验签匹配的 Mydex-agent 安装包，解压后阅读 desktop/headless/skill/SKILL.md。安装到我选的位置（Windows 优先非 C 盘），保留已有配置，接入当前工具的 MCP，启用后台自启，不弹命令行、不建桌面快捷方式。检查本机工具和原会话能否接入；遇到不兼容的地方，优先用官方接口或现有插件完成适配，改配置前先备份。需要授权时问我。问我用安卓应用还是手机网页版，打开对应的配对码。实际验证连接和可用功能，列出仍不支持的项目，不泄露密钥。

[按系统下载与完整教程](https://app.leftseinem.com/agent-guide.html) · [固定签名版本索引](https://app.leftseinem.com/agent/latest.json)

- Windows x64：登录启动任务、无窗口宿主。
- Linux x64 / ARM64：systemd 用户服务，后台不依赖 Coding 工具窗口。
- macOS Intel / Apple Silicon：登录用户 LaunchAgent。
- 包内附带 Node 运行时；不安装新的 Coding 工具，不替换原会话。标准 MCP 配置在安装目录 mydex-mcp.json。
- 更新：mydex_check_update 获取匹配本机的签名发布信息，下载校验后使用 mydex_update，并查询实际操作结果。
- 卸载：mydex_uninstall 移除程序和自启，保留配置与兼容桥备份；再删除宿主内的 Mydex MCP 条目。

Linux x64 已在 Ubuntu 24.04 / WSL 验证安装、鉴权 API、二维码生成、标准 MCP、更新保留配置、坏包拒绝、卸载及重装。Windows 隔离升级另做核验。macOS 与 ARM 为预览，尚未做真机端到端验证。各 Coding 工具的原会话能力以实际接口为准。无图形桌面的 Linux 配对需打开返回的本地 HTML 文件；不应发布配对文件。Linux 注销后运行需管理员按需配置 linger；macOS 需登录用户会话。

现有 Mydex-desktop 保留；手机端无需为安装方式更新。此公开包不包含私有 Router/Superagent 灰度功能。
