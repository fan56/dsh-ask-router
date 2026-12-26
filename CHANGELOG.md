# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Changed
- Switch license from MIT to Apache 2.0-NC (source-available, No Claude exclusion; see LICENSE).

## 0.9.1 (2026-12-15)

### Changed
- **0.3.0-rc.2 wave**: devDependencies exact pins `0.3.0-rc.1` -> `0.3.0-rc.2`; peer ranges unchanged; CI/release host pins and canary PIN moved to `0.3.0-rc.2`; lockfile regenerated from origin/main for the rc.2 closure. Zero runtime/code changes.


## 0.8.0 (2026-11-19)

### Fixed
- **Prepend the waterfall answerer ahead of the host client bridge.** On dsh 0.2.2-rc.x the GUI client bridge claims and consumes `user-questions/request` without calling `next()`, so a tail-registered router never sees the ask. Registering with `{ prepend: true }` (leaving `global` off to preserve the existing scope filtering) puts the router ahead of that bridge on GUI-opened sessions (fan56/dsh-feishu#7).

### Added
- **Race arbiter (`raceAsk`).** The surface fan-out and the downstream `next()` now start in the same tick: the first terminal answer wins and `next()` is issued exactly once. A downstream win settles every surface and returns its answer; a late surface answer or rejection is swallowed. Added `test/race.test.mjs` (11 cases: both win paths, double-reject classification with signal-abort precedence, sync-throw normalization, prepend sanity, and a real-cordis consuming-bridge simulation).
- **npm packaged upgrade regression test.** `test/packaged-upgrade.test.mjs` installs the published 0.7.0 baseline in a scratch consumer, packs the repo, then upgrades that consumer to the tarball and asserts the package carries no `preinstall`/`install`/`postinstall` hook, still ships its bundle patch and entry, and leaves the consumer tree untouched — the pnpm 11 `strictDepBuilds` / `ERR_PNPM_IGNORED_BUILDS` class (see dsh-subagent-registry#10). No product change. The existing `node --test test/*.test.mjs` glob already picks the file up.

### Changed
- **settled() fires at most once per surface, per race.** A race-scoped `settledOnceDispatcher` is shared by the downstream mass-dismiss and `routeAsk`'s loser dismissal, so a zombie surface answer arriving after a downstream win cannot re-settle a surface already dismissed. `routeAsk` takes an optional settle dispatcher (default `safeSettled`).
- **0.2.2-rc.2 wave**: the dev pin `@deepseek-ai/dsh-user-questions` rides the host closure from `0.2.2-rc.1` to `0.2.2-rc.2`; the umbrella peer floor `>=0.2.0-rc.2` is unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.2), and ci.yml / release.yml need no edits — both already resolve the host closure as newest-of(latest,next) with a prerelease-aware node compare, so they adopt `dsh@0.2.2-rc.2` (the `next` dist-tag) on their next run. Added a repo `.npmrc` with `legacy-peer-deps=true` / `auto-install-peers=false` (the dsh-llm-proxy precedent): the rc.2 closure ships exact cross-package peer pins that npm's modern resolver cannot reconcile against the previous wave in the tree. `package-lock.json` regenerated against registry.npmjs.org — with peers no longer auto-installed, the stale rc.1 peer tower collapses (package-lock entries 21 → 10). Typecheck clean, 10/0 tests, boot smoke pass.

## 0.7.0 (2026-11-06)

### Changed
- **0.2.2-rc.1 wave**: zero code changes — the plugin declares no `@deepseek-ai/*` dev pins, CI's host closure install already resolves newest-of(latest,next) with a prerelease-aware compare (it adopts 0.2.2-rc.1 on its next run), and the peer floor `>=0.2.0-rc.2` is unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.1). Verified against a real 0.2.2-rc.1 host closure (scratch `dsh@0.2.2-rc.1` install, cordis 4.1.0 / schemastery 3.19.0): typecheck clean, 10/0 tests, boot smoke pass. Also regenerated `package-lock.json` against registry.npmjs.org — the committed lock still captured the old hard-peer tower; with every peer optional the fresh install collapses it to the real dependency graph.
- **release.yml picks the host closure with ci.yml's prerelease-aware compare** — the leftover `sort -V` decision (which ranks an rc above a same-version stable once one lands on `latest`) is replaced by the same node comparator ci.yml uses, so the release gates against exactly the closure CI installs. Review hardening on top: the rc segments compare NUMERICALLY per dot segment (`rc.10` > `rc.2` — the plain string compare would pick the OLDER rc once an index reaches two digits; latent only, `latest` has always been a stable, and the pre-existing ci.yml copies keep the string form, so the two agree in practice today).
- **0.2.1-rc.2 wave**: CI closure tower restored to newest-of(latest,next) with a prerelease-aware compare (the 10-17 pin-to-latest hunk is undone); zero code changes — peer floor `>=0.2.0-rc.2` unchanged (pre-flight `includePrerelease` already matches 0.2.1-rc.2); typecheck clean, 10/0 tests, boot smoke pass against a 0.2.1-rc.2 host closure.
- **Raise dsh host floor to 0.2.0-rc.2**（umbrella peer `@deepseek-ai/dsh >= 0.2.0-rc.2`；README 同步）。devDeps 保持零 `@deepseek-ai` 钉：类型经 npm peer 自动安装的伞包（rc.2）+ `link-dsh-closure` 指向全局 0.2.0-rc.2 闭包双轨解析。零源码改动——waterfall 面编译安全，`AskUserQuestionRequestEvent` 的新增可选 `wait` 字段纯增量不触及（timed ask 接线属可选跟进，不在本波）。
- dsh host floor raised to `>= 0.1.7-rc.1` and declared for the first time as a real `peerDependencies` entry (`"@deepseek-ai/dsh": ">=0.1.7-rc.1"`) — from 0.1.7 the official plugin compatibility precheck reads peerDependencies semver; undeclared plugins are waved through as compatible, declared ones get checked
- Verified against the 0.1.7-rc.1 host closure (scratch prefix install linked in via `DSH_CLOSURE_DIR`): `tsc --noEmit` clean and the full unit suite green — no source-level breakage; the `dsh-user-questions` exports this plugin imports (`AskUserQuestionAnswer`, `AskUserQuestionRequest`, `UserQuestionError`) all still exist in 0.1.7-rc.1
- src/index.ts: rc-era provider-slot history notes dropped from the header comment (docs-only)
- **Plugin Manager metadata.** Added `icon.svg` and `locale/{en,zh}.json` (`meta.title`/`meta.description` per the official `readPluginMeta` contract); `package.json` now declares the `icon` and ships both in the tarball.

## 0.6.1 (2026-10-26)

### Fixed
- Every `@deepseek-ai` peer is now optional (`peerDependenciesMeta.optional: true`) — npm-class profile installs auto-resolve hard peers from the stable tower, and those exact-pinned copies shadow the host closure so the host pre-flight gate disables the plugin rows (the 10-26 cron 0.6.0 failure class, first seen 10-19). Surfaced by the new peer-meta audit in fan56/dsh-subagent-registry's weekly `e2e install`. No code change.

## [0.4.2] - 2026-09-11

### Changed
- README declares the dsh support floor as `>= 0.1.5-rc.2` (docs-only — the package declares no `@deepseek-ai/*` dependencies, so the manifest and the shipped artifact are unchanged)
- Release: the publish-verify loop polls `npm view` for ~2 min instead of 30s — packument propagation measured ~50s on dsh-dcp v0.11.0 outran the old window and falsely failed a landed publish

## [0.4.1] - 2026-09-05

### Changed
- Clean-uninstall documentation + an uninstall leg in the boot smoke asserting removal reconciles the profile tree back to stock: a README 卸载 (Uninstall) section (`dsh plugin --profile <name> remove @aiwayds/dsh-ask-router` — the host splices the bundles entry and drops the patch layer; the plugin keeps zero on-disk state, so the ask_user_question waterfall falls through to other answerers, with dsh-tui-pi answering as itself and fail-closed when neither is present), and the stale cordis.patch.yml "Do NOT install into a web profile" comment corrected to match the README (the upstream web apiproxy gained duplicate tolerance after that comment was written)

## [0.4.0] - 2026-09-03

### Changed
- **BREAKING — dsh host floor `>= 0.1.2-alpha.3`, rc-line support dropped**: the rc-era provider-slot path is deleted — `ctx.userQuestions.registerProvider` ownership, the DUPLICATE_PROVIDER yield (`isDuplicateProviderError`), and the "load before the UI bundles" ordering requirement are all gone; the `'user-questions/request'` cordis waterfall answerer (return to answer, `next()` to delegate) is the single registration path
- README rewritten accordingly: no slot, no load-order rule, and the rc-era "never install into a web profile" ban is history (waterfall answerers coexist)
- CI/release rides the dsh RC/stable line: the host closure resolves at runtime to the newest of the `latest`/`next` dist-tags — the retired `@alpha` dist-tag is no longer followed (policy 2026-09-03)
- dsh host floor re-declared as `>= 0.1.2-rc.1`; the alpha line is no longer a supported target
- README declares RC/stable-only support (CI and releases resolve the newest `latest`/`next` dist-tag at runtime; the alpha line is no longer supported)

### Added
- Boot smoke (`npm run smoke`, `scripts/smoke-boot.mjs`): mounts the packed plugin into a scratch dsh profile and boots it with the real dsh CLI; CI gates on it, installs the host from the rolling rc/stable line (see Changed), and gains a daily schedule

## [0.2.0] - 2026-08-29

### Added
- alpha-era (v0.1.2-alpha+) host support: when `ctx.userQuestions.registerProvider` is absent, register as a `'user-questions/request'` cordis waterfall answerer (return to answer, `next()` to delegate); with zero surfaces the router steps aside for a co-present native answerer (e.g. the web UI)
- 4 unit tests covering `apply()` on both host eras (slot registration/disposal, DUPLICATE yield, zero-surface delegation, multi-surface fan-out)

### Changed
- README rewritten: why the plugin exists, its sharper alpha-era positioning (upstream solved coexistence but is queue-based, not race-based), demo video, and the web-profile ban now scoped to rc-era hosts only

### Fixed
- rc-era (≤ v0.1.1) behavior unchanged: the provider-slot path, DUPLICATE_PROVIDER yielding, and load-order requirements are preserved verbatim

## [0.1.1] - 2026-08-29

### Changed
- npm metadata-only release: add keywords (dsh, dsh-plugin, deepseek-harness, ask-user, routing) for registry discoverability; no code changes
