<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-ask-router icon">

  # dsh-ask-router

  **dsh 插件：把 ask-user 的提问同时弹给所有绑定该会话的交互面（TUI 面板、飞书卡片、web…）——先答先得。**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-ask-router.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-ask-router)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.en.md) | 简体中文
</div>

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-ask-router/stargazers">在 GitHub 上给个 Star</a><br>关注作者的<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书</a></h3>
</div>

## 功能亮点

- **多端同弹，先答先得。** AI 中途提问（`ask_user_question`）时，问题同时弹给所有绑定该会话的交互面——人在工位就在 TUI 里答，起身了就在手机飞书卡片上答，哪边先点哪边生效。
- **认领路由。** UI 通过 `claim(request)` 声明「我正在驱动这个会话」；提问只路由给认领者，无人认领时问所有 surface——宁可多弹，不可漏问。
- **落选端自动收起。** 一端先答，其余 surface 收到 `settled(request, 胜者名)` 自动收起 UI；turn 中止则全部撤销。
- **与官方机制共存。** 作为 `'user-questions/request'` waterfall 应答者注册（`prepend: true`，抢在宿主 client bridge 之前）；没有 surface 时自动让位给下游应答者（如 web UI），不会吞掉提问。
- **零配置、零落盘。** 没有配置项、没有数据文件、不占用 settings 命名空间——装上即生效，卸载不留残留。
- **失败兜底。** `claim` 抛错按不认领处理；单个 surface 失败不影响其它端；所有端都失败才报错（取第一个错误）。

## Demo

AI 发起 `ask_user_question` 时，问题同时弹到手机飞书，点选项即答，竞答的另一端是桌面 TUI 面板（视频来自 dsh-feishu，另含交互式 /resume）：

https://github.com/user-attachments/assets/c0d7092f-deda-4443-b75a-2bc93bd30d86

## 安装

要求 **dsh >= 0.3.0-rc.1**（`peerDependencies` 声明该地板——dsh 0.1.7 起官方安装预检会读取插件 peerDependencies 做兼容性检查）。本插件只跟随 dsh RC/stable 线，**不支持 alpha 线**。

```bash
npm install -D @aiwayds/dsh-ask-router
```

`@aiwayds/dsh-tui-pi` 已依赖本包（`^0.9.0`），通过它安装时无需重复安装。装完后在 profile 的 bundles 里登记（放在 `dsh-base` 之后即可；waterfall 上多应答者共存，无加载顺序硬要求）：

```jsonc
{
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base",
    "@aiwayds/dsh-ask-router",      // ← dsh-base 之后、UI 之前
    "@aiwayds/dsh-tui-pi",
    "@aiwayds/dsh-feishu"
  ]}}
}
```

装进 web profile 也是安全的：waterfall 多应答者共存，没有 surface 的提问会自动让位给 web UI 应答。

## 卸载

```bash
dsh plugin --profile <name> remove @aiwayds/dsh-ask-router
```

宿主自动清掉 profile `bundles` 里对应的条目和插件的 patch 层。本插件零落盘状态，卸载后不留任何残留；`ask_user_question` 的 waterfall 自然回落给其它应答者（dsh-tui-pi 会以自身应答者接住提问；两者都没有时调用按失败收场）。

## Surface 协议（UI 插件作者）

UI 插件通过 `ctx.get('askSurfaces')` 注册为 surface，即可参与多端竞答：

```ts
ctx.get('askSurfaces').register({
  name: 'my-ui',
  claim: request => 我当前驱动的会话 === String(request.agent?.session?.id),
  ask: request => 渲染问题并返回答案 Promise,
  settled: (request, by) => 另一端先答，收起我的 UI,
})
```

- `register()` 返回注销函数；`settled` 可省略。
- UI 检测不到本插件时应独立可用：自行注册 `'user-questions/request'` waterfall 应答者（零回归）。
- `claim` 抛错按不认领处理；`settled` 抛错被吞（胜者不受影响，且每个 surface 每轮至多收到一次）。
- 所有 surface 失败才 reject（取第一个错误）；无人认领时全体弹出。

## 测试

```bash
npm test    # 纯逻辑单测：先答先得 / 认领路由 / abort / 失败聚合 / 注册表 / race 仲裁
npm run smoke   # 打包挂进 scratch profile，用真实 dsh CLI 启动并校验卸载回滚
```

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-ask-router/stargazers">在 GitHub 上给个 Star</a><br>关注作者的<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书</a></h3>
</div>

---

本项目基于 [Apache 2.0-NC 许可证](./LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
