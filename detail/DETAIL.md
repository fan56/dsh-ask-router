### Found it useful? [Give it a Star on GitHub](https://github.com/fan56/dsh-ask-router/stargazers)

![Example feature preview](preview.svg)

When the agent stops mid-turn to ask a question (`ask_user_question`), this plugin fans it out to every interaction surface bound to that session — desktop TUI panel, Feishu card on your phone, web — and the first answer wins. Losing surfaces dismiss themselves automatically.

## Highlights

- **Multi-surface prompt, first answer wins.** Answer at your desk in the TUI or from your phone; whichever answers first settles the race, and the other side closes on its own.
- **Claim routing.** Surfaces declare "this session is mine" with `claim(request)`; questions route to claimants only, and when nobody claims, every surface is asked — visible somewhere beats failing.
- **Coexists with the official waterfall.** The router registers on the `'user-questions/request'` cordis waterfall ahead of the host client bridge; with zero surfaces it delegates to the downstream answerer (e.g. the web UI), so no prompt is ever swallowed.
- **Zero configuration, zero on-disk state.** No config keys, no data files, no settings namespace — it just works once installed, and uninstalling leaves nothing behind.
- **Failure containment.** A throwing `claim` counts as no claim; a throwing `settled` is contained; only when every target fails does the ask reject (with the first error).

## Demo

[Watch the demo video](https://github.com/user-attachments/assets/c0d7092f-deda-4443-b75a-2bc93bd30d86) — the ask card pops on the phone as a Feishu card (tap an option to answer) while a desktop TUI panel races for the same question; the loser dismisses itself. Video from dsh-feishu.

## Install

Requires dsh >= 0.3.0-rc.1 (declared via `peerDependencies`; the dsh RC/stable line only). Install into the profile's project and list the bundle after `dsh-base`:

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

`@aiwayds/dsh-tui-pi` already depends on this package, so installing it pulls the router in. Installing into a web profile is safe: questions with no registered surface fall through to the web UI answerer.

## Uninstall

```bash
dsh plugin --profile <name> remove @aiwayds/dsh-ask-router
```

The host reconciles the profile (splices the bundles entry, drops the patch layer); the plugin keeps zero on-disk state, so the ask waterfall falls back to the other answerers.

## For UI plugin authors

Register a surface to join the race:

```ts
ctx.get('askSurfaces').register({
  name: 'my-ui',
  claim: request => mySession === String(request.agent?.session?.id),
  ask: request => render the question, return the answer Promise,
  settled: (request, by) => another surface answered first — dismiss my UI,
})
```

- UIs should stay independently usable without this plugin: register your own `'user-questions/request'` waterfall answerer (zero regression).
- Full protocol details and behavior notes: [README on GitHub](https://github.com/fan56/dsh-ask-router/blob/main/README.md).
