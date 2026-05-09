# paseo-cli — instructions for AI assistants

A slim fork of [getpaseo/paseo](https://github.com/getpaseo/paseo) for a single-user VPS scenario. Drops desktop / mobile / voice / unused-provider weight; adds a Gemini provider that upstream is dragging on. The Mac client [`cnaron/paseo-mac`](https://github.com/cnaron/paseo-mac) is its sibling project; iOS still uses the upstream App Store build.

- **Repo home (development)**: `/Users/cc/Public/Project/paseo-cli` on Mac mini (`ssh mini`, Tailscale `100.81.48.42`)
- **Production install**: `/home/ubuntu/.npm-global/lib/node_modules/@getpaseo/cli` on VPS
- **Why this fork exists at all** (背景全文): `/home/ubuntu/paseo-relay/CLAUDE.md` on the VPS — read that first if you don't know the relay TLS regression saga, the iPhone outage on 2026-05-06, etc.

## Hard requirements (NEVER regress these)

| Metric | Upstream 0.1.70 | This fork target | If breached |
|---|---|---|---|
| Disk install size | 833 MB | **< 300 MB** | Revert |
| `paseo ls --json` wall time on VPS | 16-25 s | **< 8 s** | Revert |
| daemon RSS after warmup | 145 MB | **< 130 MB** | Revert |
| Relay protocol compat with upstream | 100% | 100% | Revert immediately — paseo-mac & iOS App must keep working without re-pair |
| `:443 → wss` (PR #774) + `daemon.relay.useTls` (PR #767) | works | works | Revert immediately — without these the VPS self-host breaks |

If a change breaches any row, revert. No exceptions; we sized the VPS for these limits.

## Repo layout (target after Phase 0)

Clone of getpaseo/paseo with these workspaces only:

| Kept | Reason |
|---|---|
| `packages/cli` | `bin/paseo` entrypoint, 8 deps, thin |
| `packages/server` | The daemon, agent providers, relay client. **Main fat-trimming target.** |
| `packages/highlight` | Internal lib used by server (small) |
| `packages/relay` | Relay client SDK — NOT the relay backend (that's a separate docker, see `/home/ubuntu/paseo-relay/`) |

Removed entirely:

| Dropped | Why |
|---|---|
| `packages/app` | Expo / React Native mobile App; user has plans for own iOS client later |
| `packages/desktop` | Electron desktop; user uses `cnaron/paseo-mac` SwiftUI native instead |
| `packages/website` | Marketing / docs site; not needed |
| `packages/expo-two-way-audio` | Voice subsystem; user disabled voice in `~/.paseo/config.json` |

Root `package.json` `workspaces` array gets shrunk accordingly.

## Phase plan

### Phase 0 — establish parity with upstream

Goal: this fork is byte-for-byte equivalent in behavior to upstream 0.1.70, just sourced from our own tarball.

1. `git clone https://github.com/getpaseo/paseo paseo-cli && cd paseo-cli && git remote rename origin upstream && git remote add origin <fork-repo>`
2. Delete the 4 unused workspace dirs and remove their entries from root `package.json` `workspaces` array
3. `bun install` succeeds, `bun run build` builds `cli` + `server` + `highlight` + `relay` cleanly
4. `cd packages/cli && bun pm pack` produces `paseo-cli-0.x.y.tgz`
5. On VPS: `npm i -g <tarball>`; `paseo restart`; verify `paseo status` shows `running` + `reachable` + version matches the fork
6. Verify `paseo-mac` and iPhone App Store still pair / send messages over relay — **this is the protocol-compat smoke test**

Exit criteria: VPS works the same as before, just sourced from this fork.

### Phase 1 — slim dependencies

Goal: hit the disk + startup-time targets in the table above.

Drop from `packages/server/package.json` `dependencies`:

- `onnxruntime-node` (CUDA + ML native, 254 MB)
- `sherpa-onnx` (speech models)
- `@mistralai/mistralai` (zero imports in source today)
- `@google/generative-ai` (deprecated, replaced in Phase 2 by `@google/genai`)
- `@aws-sdk/*` (Bedrock; zero imports)

Code changes in `packages/server/src/server/server/speech/`:

- Make speech runtime gracefully no-op when voice features are disabled in config (the user's setup)
- Stub or remove `sherpa-*` and `onnxruntime-*` import sites — kept type signatures only where needed for cross-module compatibility
- Verify `Speech provider reconciliation completed` log line still appears with all providers `unavailable`

Maybe drop unused provider dirs (audit first):

- `packages/server/src/server/agent/providers/{mistral,bedrock}/` if they exist as standalone

Verification:

- `bun run typecheck` clean
- `bun run test` (skip voice / removed-provider tests) green
- VPS install < 300 MB, daemon starts clean, no missing-module errors in `~/.paseo/daemon.log`

### Phase 2 — Gemini provider

Goal: `paseo run --provider gemini --model gemini-2.5-pro <prompt>` works; agents created via Gemini show up in `paseo ls` and stream tokens.

Reference: `packages/server/src/server/agent/providers/claude/` is the cleanest in-house provider; copy its structure. **Don't copy from any stale `gemini` dir that may exist in upstream** — Google's SDK changed.

Decisions (lock these before coding):

- SDK: `@google/genai` (the new official SDK — the predecessor `@google/generative-ai` is deprecated)
- Tool use shape: mirror Claude's tool-use streaming so agent lifecycle code reuses upstream's plumbing
- Config schema: extend `daemon.providers.gemini.{apiKey, defaultModel, baseUrl?}` in `~/.paseo/config.json`
- Token / quota tracking: out of scope for v1 (claude side has it; we'll add later if needed)

Tests:

- Unit: model param construction, tool-call serialization, error mapping
- Integration: real Gemini call gated behind `GEMINI_API_KEY` env var; runs only when key present

### Phase 3 — sync with upstream (ongoing)

Cadence: monthly. Don't try to keep up commit-by-commit.

Workflow:

1. `git fetch upstream && git log --oneline upstream/main ^main` — list new commits
2. **Filter:** keep daemon / agent / relay / cli / agent-sdk-claude / security work; **skip** desktop / app / website / expo-* / voice changes
3. Cherry-pick the kept commits, OR `git rebase upstream/main` and resolve conflicts in favor of "stay slim, stay Gemini"
4. Rebuild + re-run Phase 0 verification on VPS

Common conflict zones:

- `packages/server/package.json` (every release adds / bumps deps — re-prune the fat ones if upstream re-adds them)
- `packages/server/src/server/server/speech/` (any voice work upstream)
- Root `package.json` `workspaces` array (if upstream renames packages)

Resolution rule: **keep this fork slim; upstream features must justify their weight.** If a new upstream feature needs a 100MB native dep, the default answer is "no, drop the feature".

## Conventions

- **Branches**: `main` is deployable; long-lived feature branches for Phase 2 / Phase 3 work
- **Commit prefix**:
  - `fork:` for fork-specific changes (slimming, Gemini provider, anything that diverges from upstream) — makes rebase scanning trivial via `git log --grep=^fork:`
  - Other commits: match upstream's `<scope>: <summary>` style
- **AI-pair commits**: trailer
  ```
  Co-Authored-By: Claude <noreply@anthropic.com>
  ```
  matching `cnaron/paseo-mac` style
- **License**: AGPLv3 preserved from upstream (verbatim copy of `LICENSE` from upstream root). Note: AGPL has network-service share-alike implications — the user's VPS is single-user self-host so practically fine, but if the fork ever gets shared publicly, source must be available.

## Build / dev environment

Build machine: Mac mini (`ssh mini`).

Required tools (mini may not have these yet):
- node ≥ 20 (paseo's `engines` requirement)
- `bun` for monorepo install + build (upstream's `package.json` lists it as `packageManager`)
- `git` (already present on mini)

Bootstrap on mini:
```bash
curl -fsSL https://bun.sh/install | bash
# install node via mise / nvm / brew per user preference
```

VPS install workflow (use after each `bun run build`):

```bash
# on mini
cd /Users/cc/Public/Project/paseo-cli/packages/cli
bun pm pack
# → paseo-cli-0.x.y.tgz

# transfer to VPS (cc alias from /home/ubuntu/CLAUDE.md)
scp paseo-cli-0.x.y.tgz cc:~/

# install on VPS
ssh cc 'npm i -g --ignore-scripts ~/paseo-cli-0.x.y.tgz && paseo restart && paseo status'
```

Note `--ignore-scripts`: the VPS box is small (3.6GB RAM) and onnxruntime-node's post-install once OOM-killed npm. After Phase 1 this becomes irrelevant since onnxruntime-node will be gone, but keep the flag for safety until then.

## Useful upstream context

- Source: https://github.com/getpaseo/paseo (AGPLv3)
- The relay docker is `ghcr.io/zenghongtu/paseo-relay:latest` — a third-party project, protocol-compatible with upstream
- `0.1.69` had a relay TLS regression (commit `088a6c1`) that broke self-hosted clients on `:443`. Fixed in `0.1.70` by PR #774 (commit `24bdd3c`). PR #767 (commit `2e45650`) added the `daemon.relay.useTls` config opt-in. Both are mandatory for self-host to work cleanly. The user's VPS already has `useTls: true` in `~/.paseo/config.json`.
- Provider source dirs in upstream (templates for Phase 2 Gemini): `packages/server/src/server/agent/providers/{claude,acp-agent.ts,codex-app-server-agent.ts}`. Claude is the cleanest reference.
