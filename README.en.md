<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-ask-router icon">

  # dsh-ask-router

  **dsh plugin: fan ask-user questions out to every interaction surface bound to the session (TUI panel, Feishu card, web, ...) — first answer wins.**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-ask-router.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-ask-router)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  English | [简体中文](README.md)
</div>

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-ask-router/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

## Highlights

- **Multi-surface prompt, first answer wins.** When the agent stops mid-turn to ask (`ask_user_question`), the question pops on every surface bound to that session at once — answer at your desk in the TUI, or from your phone on a Feishu card; whichever answers first wins.
- **Claim routing.** Surfaces declare "this session is mine" with `claim(request)`; questions route to claimants only, and when nobody claims, every surface is asked — visible somewhere beats failing.
- **Losers dismiss themselves.** The first answer settles the race: every other surface gets `settled(request, winnerName)` and closes its UI; aborting the turn revokes everything.
- **Coexists with the official waterfall.** Registers on the `'user-questions/request'` cordis waterfall with `prepend: true`, ahead of the host client bridge; with zero surfaces it delegates to the downstream answerer (e.g. the web UI) — no prompt is ever swallowed.
- **Zero configuration, zero on-disk state.** No config keys, no data files, no settings namespace — it just works once installed, and uninstalling leaves nothing behind.
- **Failure containment.** A throwing `claim` counts as no claim; one surface failing never blocks the others; only when every target fails does the ask reject (with the first error).

## Demo

When the AI asks mid-turn, the question pops on the phone as a Feishu card — tap an option to answer — while a desktop TUI panel races for the same answer (video from dsh-feishu, also shows interactive /resume):

https://github.com/user-attachments/assets/c0d7092f-deda-4443-b75a-2bc93bd30d86

## Install

Requires **dsh >= 0.3.0-rc.1** (declared via `peerDependencies` — since dsh 0.1.7 the official install precheck reads plugin peerDependencies for compatibility). This plugin targets the dsh RC/stable line only; **the alpha line is not supported**.

```bash
npm install -D @aiwayds/dsh-ask-router
```

`@aiwayds/dsh-tui-pi` already depends on this package (`^0.9.0`), so installing it pulls the router in — no duplicate install needed. Then list it in your profile bundles (after `dsh-base`; answerers coexist on the waterfall, no load-order requirement):

```jsonc
{
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base",
    "@aiwayds/dsh-ask-router",      // ← after dsh-base, before the UIs
    "@aiwayds/dsh-tui-pi",
    "@aiwayds/dsh-feishu"
  ]}}
}
```

Installing into a web profile is safe: waterfall answerers coexist, and questions with no registered surface fall through to the web UI answerer.

## Uninstall

```bash
dsh plugin --profile <name> remove @aiwayds/dsh-ask-router
```

The host splices the bundles entry and drops the plugin's patch layer. Zero on-disk state means no leftovers; the waterfall falls back to the other answerers (dsh-tui-pi answers as itself, and the `ask_user_question` call fails closed when neither is present).

## Surface protocol (UI plugin authors)

Register against `ctx.get('askSurfaces')` to join the multi-surface race:

```ts
ctx.get('askSurfaces').register({
  name: 'my-ui',
  claim: request => myCurrentlyDrivenSession === String(request.agent?.session?.id),
  ask: request => render the question, return the answer Promise,
  settled: (request, by) => another surface answered first — dismiss my UI,
})
```

- `register()` returns a dispose function; `settled` is optional.
- UIs should stay independently usable without this plugin: register your own `'user-questions/request'` waterfall answerer (zero regression).
- A throwing `claim` counts as no claim; a throwing `settled` is contained (the winner is unaffected, and each surface is settled at most once per race).
- Only every surface failing rejects the ask (with the first error); when nobody claims, everyone is asked.

## Testing

```bash
npm test        # pure-logic unit tests: first-answer-wins / claim routing / abort /
                # failure aggregation / registry / race arbiter
npm run smoke   # mounts the packed plugin into a scratch profile and boots it with the real dsh CLI
```

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-ask-router/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

---

Licensed under the [Apache 2.0-NC License](./LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
