### 觉得有用？[在 GitHub 上给个 Star](https://github.com/fan56/dsh-ask-router/stargazers)

![功能预览](preview.zh.svg)

AI 中途停下提问（`ask_user_question`）时，本插件把问题同时弹给所有绑定该会话的交互面——桌面 TUI 面板、手机上的飞书卡片、web——先答先得，落选端自动收起。

## 功能亮点

- **多端同弹，先答先得。** 人在工位就在 TUI 里答，起身了就在手机上答；哪边先点哪边生效，另一边自己收起。
- **认领路由。** UI 通过 `claim(request)` 声明「我正在驱动这个会话」；提问只路由给认领者，无人认领时问所有 surface——宁可多弹，不可漏问。
- **与官方机制共存。** 路由器注册在 `'user-questions/request'` cordis waterfall 上、抢在宿主 client bridge 之前；没有 surface 时自动让位给下游应答者（如 web UI），不会吞掉提问。
- **零配置、零落盘。** 没有配置项、没有数据文件、不占用 settings 命名空间——装上即生效，卸载不留残留。
- **失败兜底。** `claim` 抛错按不认领处理；`settled` 抛错被吞；所有端都失败才报错（取第一个错误）。

## Demo

[观看演示视频](https://github.com/user-attachments/assets/c0d7092f-deda-4443-b75a-2bc93bd30d86)——提问同时弹到手机飞书卡片（点选项即答），桌面 TUI 面板同场竞答，落选端自动收起。视频来自 dsh-feishu。

## 安装

要求 dsh >= 0.3.0-rc.1（`peerDependencies` 声明；只支持 dsh RC/stable 线）。安装进 profile 所在项目，并在 bundles 里登记在 `dsh-base` 之后：

```bash
npm install -D @aiwayds/dsh-ask-router
```

```jsonc
{
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base",
    "@aiwayds/dsh-ask-router",
    "@aiwayds/dsh-tui-pi",
    "@aiwayds/dsh-feishu"
  ]}}
}
```

`@aiwayds/dsh-tui-pi` 已依赖本包，装它即自动带上。装进 web profile 也是安全的：没有 surface 的提问会自动让位给 web UI 应答。

## 卸载

```bash
dsh plugin --profile <name> remove @aiwayds/dsh-ask-router
```

宿主自动清掉 profile 里的 bundles 条目和 patch 层；插件零落盘状态，ask waterfall 自然回落给其它应答者。

## 给 UI 插件作者

注册一个 surface 即可参与竞答：

```ts
ctx.get('askSurfaces').register({
  name: 'my-ui',
  claim: request => 我当前驱动的会话 === String(request.agent?.session?.id),
  ask: request => 渲染问题并返回答案 Promise,
  settled: (request, by) => 另一端先答，收起我的 UI,
})
```

- UI 检测不到本插件时应独立可用：自行注册 `'user-questions/request'` waterfall 应答者（零回归）。
- 完整协议与行为说明见 [GitHub 上的 README](https://github.com/fan56/dsh-ask-router/blob/main/README.md)。
