<p align="center">
  <img src="assets/logo-128.png" width="80" alt="EasyAG">
</p>

<h1 align="center">EasyAG Lite</h1>

<p align="center">免 TUN 代理 · 可逆界面汉化 · 上下文圆环</p>

本 fork 适配 macOS 上的 **Antigravity 桌面版 2.37.0**。EasyAG 4.0.8 默认开启界面汉化，使用直连网络。首次使用时请先保存任务，正常退出 Antigravity，再打开 EasyAntigravity 并点击「启动 Antigravity」。下次仍从 EasyAntigravity 启动即可。

macOS 启动检测按应用的可执行文件路径匹配。已从原图标启动的窗口会提示需要从 EasyAG 重开。词典与运行时更新从本 fork 获取。

## 功能

- **免 TUN 代理**：启动时向程序传入本地代理配置，支持常用端口和自定义端口。直连环境可关闭；EasyAG 不提供代理节点。
- **进程冲突恢复**：已有 AG 进程阻止启动时，在弹窗中选择清理并重新启动；运行中点击原启动按钮也能打开。请先保存工作。
- **启动目标选择**：在桌面版与 IDE 版间切换，自动寻找安装位置。找不到程序时才弹出路径设置，支持手动输入、浏览选择、保存及恢复默认。
- **可逆界面汉化**：桌面版通过 CDP 动态翻译界面，关闭开关后恢复原文，不修改安装包。
- **上下文圆环**：桌面版与 IDE 输入区显示最近请求的上下文估算，详情提供采样模型与输出速度。估算值不代表服务端精确计费。
- **热更新**：检查更新可拉取词典与后台/UI 补丁，执行 SHA-256 校验；原生外壳升级仍需下载完整包。
- **后台驻留**：关闭窗口后继续驻留托盘或 macOS 顶部菜单栏；macOS 隐藏窗口时隐藏 Dock 图标。

桌面版与 IDE 均支持启动、代理配置和上下文圆环（含模型与速度详情）。界面汉化仍仅用于桌面版。CLI Companion 在 [cli-edition 分支](https://github.com/DSDS-CMHL/EasyAntigravity/tree/cli-edition) 独立开发，不集成到本程序。

## 下载与使用

1. 在本 fork 的 [Actions](https://github.com/LIBai11/EasyAntigravity/actions/workflows/tauri-ci.yml) 选择成功的构建，下载对应系统的完整包。
2. Windows 完整解压后运行 `EasyAntigravity.exe`，保留同目录 `easyag-node.exe` 和 `backend` 文件夹；macOS 解压后打开应用。
3. 默认使用直连。需要代理时打开免 TUN 代理，选择 HTTP / Mixed 端口。
4. 选择桌面版或 IDE，点击启动。若程序已经打开，请保存工作并退出，再通过 EasyAG 启动。

从托盘或顶部菜单栏选择“退出应用”可彻底退出 EasyAG。详细使用方式见 [便携版说明](docs/PORTABLE.md)。

首次从上游切换到本 fork 需要替换 EasyAntigravity 应用。此后可点击「检查更新」获取本 fork 的运行时和词典更新。

macOS Apple Silicon / Intel 包仍为 Beta，未经过 Apple 公证。要获得 Dock 修复，需要下载完整包并替换整个应用。本次后台、界面与词典更新也支持 macOS Lite 热更新；检查更新按钮无法使用时，请下载完整包。

## 反重力账号与登录指南

遇到 Antigravity 账号注册、登录受限等问题，可以参考社区整理的 [Antigravity 账号登录与常见问题指南（飞书知识库）](https://zcn91ppq6ur7.feishu.cn/wiki/L748wAHTriwwGVkc7TSc3TSennb)。

## 版本说明

当前 Lite 版专注代理、汉化与上下文监控。Turbo Pilot、ARES 风险提示等历史功能属于 [v3.2.4](https://github.com/DSDS-CMHL/EasyAntigravity/releases/tag/v3.2.4)，代码保留在 `v3-pilot` 分支。

## 开发

基于 Tauri、Node.js 和原生 Web 前端。需要 Node.js 22 或更高版本；构建原生应用还需要 Rust 和平台构建依赖。

```sh
npm ci
npm start
npm run check
npm test
```

浏览器交互回归使用独立测试页面和模拟接口，不会启动真实 Antigravity：

```sh
npm run test:launcher:browser -- "浏览器可执行文件的完整路径"
```

三个平台均通过 GitHub Actions 打包验证，并提供 SHA-256 校验和。老用户可通过应用内热更新升级，新用户可直接下载对应平台的最新完整便携包。

## 致谢

- 汉化词典来源于社区整理，包括 [nicktan @ linux.do](https://linux.do/t/topic/2896116)。
- 上下文监控相关实现参考 [Antigrative Dashboard / AG Pulse](https://github.com/YOU-SHOULD-KNOW-ME/antigrative-dashboard)（MIT 协议）。

EasyAG 为独立社区项目，与 Google 官方无关。使用 [MIT License](LICENSE)，第三方声明见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
