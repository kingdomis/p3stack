# p3stack fork notes

p3stack is [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto (Lauren Tan), ported to run from T3 Code threads on Windows. Upstream skill files, pstack's and the three it uses from `cursor-team-kit`, stay byte-identical. The port is an adapter (`docs/harness/t3-code.md`) plus a generated plugin tree (`harness/t3-code/`), the same pattern upstream uses for Claude Code. License: MIT, unchanged (`LICENSE`).

## Install (per machine)

Install from a clone kept only for installing, such as `C:\dev\p3stack`. Never edit it or switch its branch, and do all development in a different clone. The installed copies point into the clone the installer ran from, so its working tree is what every running thread reads.

```
git clone https://github.com/kingdomis/p3stack.git C:\dev\p3stack
cd C:\dev\p3stack
pwsh scripts/install-t3.ps1
```

The installer runs a preflight first and changes nothing if any check fails. Then it:

- links `%USERPROFILE%\.p3stack\tree` to `harness\t3-code` (a junction; every skill and brief uses that path)
- installs the Claude Code plugin `p3stack` in `~/.claude` and in each enabled T3 Claude instance's config dir (Grok imports it from `~/.claude`)
- junctions each skill into `~/.codex/skills`, and copies each skill into `~/.gemini/config/skills` for Antigravity (Antigravity skips junctions)

Then, in each open T3 thread, use **Restart agent session** from the command palette (Ctrl+K). Run `setup-pstack` once per machine where you start a lead: `/p3stack:setup-pstack` in a Claude thread, or on any provider tell the thread to read `~/.p3stack/tree/skills/setup-pstack/SKILL.md`. It writes `~/.p3stack/pstack-models.md`, which every provider's lead reads.

To move an install to another clone, first remove the `~/.p3stack/tree` junction (`[IO.Directory]::Delete("$env:USERPROFILE\.p3stack\tree")` removes only the link) and run `claude plugin marketplace remove p3stack` in each Claude config dir, which also uninstalls the plugin there. Then run the installer from the new clone. Until both are gone, its preflight refuses.

## Deploy

A merged PR reaches a machine only when you deploy it there. Do it when no p3stack run is dispatching, in the install clone:

```
git pull --ff-only
pwsh scripts/install-t3.ps1
```

Then use **Restart agent session** in each open T3 thread.

## Upstream sync

Run the sync in a development clone, not the install clone. Start from `main`, the branch that holds `harness/` (upstream's own `main` lives in `cursor/plugins`), with a clean tree. Run the commands in Git Bash or PowerShell 7 (Windows PowerShell 5.1 rejects `&&`).

```
# in a cursor/plugins clone (e.g. %TEMP%\p3stack-split)
git fetch origin && git checkout origin/main
git subtree split --prefix=pstack -b pstack-upstream
git diff <generatorCommit>..origin/main -- scripts/generate-pstack-harness-trees.mjs   # upstream generator changes to port by hand
# in a p3stack development clone, on main, clean
git fetch <split-clone-path> pstack-upstream
git checkout -b sync/upstream-<date>
git merge --no-ff --no-commit FETCH_HEAD      # to back out: git merge --abort, git checkout main, git branch -D sync/upstream-<date>
git diff --stat <splitCommit>..MERGE_HEAD    # every upstream change, including plugin.json and docs/guide
git diff <splitCommit>..MERGE_HEAD -- skills agents docs   # review behavior changes against t3-code.md
# resolve each conflict and git add it: the generator refuses while a path outside harness/ is unmerged
# update t3/upstream.json (fields below), then git add it and every source you changed (t3-code.md, ported generator code)
node scripts/generate-t3-tree.mjs          # writes harness/, stages it, sets modes
node scripts/generate-t3-tree.mjs --check  # harness/ content, modes, nothing unstaged under harness/
git status                                 # nothing unstaged anywhere: --check doesn't see an unstaged source
git commit                                 # one merge commit: upstream, provenance, regenerated tree
git push -u origin sync/upstream-<date>
gh pr create --base main --title "sync: upstream pstack <upstream-sha>"   # merge with "Create a merge commit"
git checkout main && git pull --ff-only && git branch -d sync/upstream-<date> && git push origin --delete sync/upstream-<date>
# then deploy it (see Deploy): in the install clone, git pull --ff-only and pwsh scripts/install-t3.ps1
grok inspect --json                        # after a version bump: p3stack's path must end in the new version
```

Land the PR only with **Create a merge commit**. Squash or rebase drops the merge's upstream parent, so `splitCommit` is no longer in `main`'s history and the next sync merges from an older base.

The `t3/upstream.json` fields:
- `pstackVersion`: `plugin.json`'s `version`.
- `cursorPluginsCommit`: the last `cursor/plugins` commit that touches `pstack/` (`git log -1 --format=%H origin/main -- pstack`).
- `splitCommit`: `git rev-parse MERGE_HEAD`.
- `generatorCommit`: the `cursor/plugins` commit whose generator you reviewed (`git log -1 --format=%H origin/main -- scripts/generate-pstack-harness-trees.mjs`), whether or not anything needed porting.
- `teamKitCommit`: the `cursor/plugins` commit that `t3/team-kit/` was copied from (see cursor-team-kit skills).

`<splitCommit>` and `<generatorCommit>` in the commands are the values before you update them. Review against `MERGE_HEAD`, which stays fixed while the merge is open; `FETCH_HEAD` changes with any later fetch. If upstream changed only its generator, the split is unchanged and the merge says "Already up to date": port the change by hand on a branch from `main`, update `generatorCommit`, regenerate, commit it as fork work, and land it through a PR the same way. Then deploy it.

The generator fails when a Cursor term it knows has no adapter text, and when `pstackVersion` doesn't match `plugin.json`. It can't see a new Cursor term or a changed spawn behavior, so the diff review step is not optional. Conflicts land only in `README.md` (an edit next to the banner) and in any upstream `.gitattributes`, `.claude-plugin/`, `AGENTS.md` or `CLAUDE.md`. `harness/` is never in the split; always regenerate it. After a version bump, Claude Code keeps the old version's folder under `plugins/cache/p3stack/p3stack/` in each Claude config dir; `installed_plugins.json` names only the new one. Once `grok inspect --json` shows the new version, delete the old folders.

Source files in `agents/` stay upstream-identical. The generator rewrites the `claude-opus-5-5-xhigh-fast` Cursor model slug in `agents/poteto-agent.md` to `model: inherit` in `harness/t3-code/agents/poteto-agent.md`. Agent files with no `model:` line, such as `comment-sicko.md`, stay unchanged. Both generation and `--check` fail if any emitted `agents/*.md` file has a `model:` value other than `inherit`, a Claude alias (`opus`, `sonnet`, `haiku`, or `fable`), or a full `claude-` model ID without an effort suffix. If an upstream sync changes an agent file to a new Cursor slug, add it to `UPSTREAM_AGENT_MODEL_REWRITES` in `scripts/generate-t3-tree.mjs` and regenerate.

## Fork-owned skills

A skill that exists only in p3stack lives in `t3/skills/<name>/`, a folder with a `SKILL.md` and no symlinks. The generator renders it into the tree's `skills/<name>/` next to upstream's skills, and the installer handles it like any other skill. It is written for T3 Code, so the generator skips the Cursor-term check and adds no adapter line. The generator refuses a fork-owned skill whose name an upstream skill already uses, in any letter case, so an upstream sync that adds a skill with that name fails loudly; rename the fork-owned one. Relative links in a fork-owned skill must land on a file under the tree's `skills/`, because Codex and Antigravity install only the skill folders; the generator fails on one that doesn't. Point at anything else with a `~/.p3stack/tree/...` path in code font.

- `poteto-crews`: run a project as the foreman of crew threads, each a T3 thread in poteto-mode that builds one piece and opens one PR. A crew's subagents run on the crew's own model, instance and level, except its reviewers, second opinions and the arena skill. Those, when they use the foreman's vendor, run on the foreman's instance (its subscription) unless the settings name another for a reviewer. Only the owner starts it: `/p3stack:poteto-crews` in Claude, `/poteto-crews` at the start of the message in Grok Build; on Codex or Antigravity, tell the thread to read `~/.p3stack/tree/skills/poteto-crews/SKILL.md` and follow it. Its state lives in `~/.p3stack/crews/<folder name>-<path hash>/`. To change its saved settings, in the foreman's thread add `settings` after the skill's name (`/p3stack:poteto-crews settings` on Claude, `/poteto-crews settings` on Grok Build, or after the read-the-file sentence on Codex and Antigravity), or ask in plain words. `settings model`, `settings review`, `settings reviewers`, `settings pr` or `settings proof` ask one part. Each question shows the saved value. Started in another thread, it offers to take over as foreman first.

## cursor-team-kit skills

pstack's poteto-mode calls three skills from Cursor's `cursor-team-kit` plugin, in the same `cursor/plugins` repo: `deslop` before every commit, and `control-ui` and `control-cli` for evidence when shipping a UI or CLI. p3stack carries them byte-identical in `t3/team-kit/skills/<name>/`, with the kit's MIT license in `t3/team-kit/LICENSE` (rendered as the tree's `LICENSE-cursor-team-kit`). The generator renders them into the tree's `skills/` and checks them like pstack's own skills, and the adapter's "cursor-team-kit skills" section maps them to T3 Code and Windows. Never edit them; the generator refuses a name that clashes with a pstack or fork-owned skill.

To update them, in the `cursor/plugins` clone from Upstream sync (Git Bash), on a branch of a p3stack development clone:

```
git fetch origin
git diff --stat <teamKitCommit>..origin/main -- cursor-team-kit/LICENSE cursor-team-kit/skills/deslop cursor-team-kit/skills/control-ui cursor-team-kit/skills/control-cli
# review each change against the adapter's cursor-team-kit rows, then copy each changed or added file with upstream's exact bytes
# (mkdir -p its folder first if it is new; git rm a file upstream deleted):
git show origin/main:cursor-team-kit/<path> > <p3stack-clone>/t3/team-kit/<path>
git log -1 --format=%H origin/main -- cursor-team-kit   # the new teamKitCommit
# in the p3stack clone: set teamKitCommit, git add t3, regenerate and --check, commit, then check each folder is identical:
git rev-parse HEAD:t3/team-kit/skills/<name>             # must equal, in the cursor/plugins clone:
git rev-parse origin/main:cursor-team-kit/skills/<name>
```

Land it through a PR, then deploy it. To carry another team-kit skill, copy its folder the same way and add an adapter row if it needs one. If a kit skill starts linking to a kit skill p3stack doesn't carry, the generator fails on the dead link; carry that skill too. `.gitattributes` keeps `t3/team-kit/` out of line-ending conversion, so the bytes stay upstream's.

## Conventions

- Never edit an upstream-owned file except the README banner. `t3/team-kit/` is upstream-owned. Fork content lives in new files: `docs/harness/t3-code.md`, `t3/**` (except `t3/team-kit/`), `scripts/*t3*`, `FORK.md`, `AGENTS.md`, `CLAUDE.md`, `.gitattributes`, `.claude-plugin/marketplace.json`. Never hand-edit `harness/`.
- Commit messages: `t3: …` for fork work, `sync: upstream pstack <upstream-sha>` for merges.
- The install clone stays on `main` with a clean tree. Develop in another clone or a worktree of one.
- The local `/build-plan/` line in `.gitignore` belongs in `.git/info/exclude`, so `.gitignore` stays upstream's.

## Things to know

- Codex's equivalent of `disable-model-invocation` is `allow_implicit_invocation: false` under `policy` in a skill's `agents/openai.yaml`. It hides the skill from the model's list (Codex CLI 0.177.1, `codex debug prompt-input`, 2026-12-12). With or without p3stack, Codex lists only names and paths, no descriptions. p3stack leaves the setting off because Codex uses that list to find a skill's path when you ask for it by name. So Codex can auto-trigger p3stack skills with generic names such as `tdd`, `why`, or `teach`. Antigravity and Grok Build in T3 hide skills marked `disable-model-invocation` from the model (seen 2026-12-05). In none of the three did `/p3stack:<skill>` load the skill's text. A bare `/<skill>` at the start of the message loads it in Grok Build, and words after it reach the skill, but it loads nothing in Codex or Antigravity (seen 2026-12-06). A prompt that must work on any of them tells the thread to read `~/.p3stack/tree/skills/<skill>/SKILL.md`, as poteto-crews' crew prompts do.
- T3's Grok Build runs on the `cursor` driver, and `delegate_task` rejects the retired `grok` driver. It offers `grok-4.7` with a `fastMode` switch, so the adapter maps the Models table's `grok-4.7-build-fast` to `grok-4.7` with `fastMode:true`.
- Plain Claude Code on `~/.claude`, plain Grok, plain Codex, and plain Antigravity also load p3stack. The 26 skills that carry the generated adapter line (pstack's 23 that use Cursor names, and the three `cursor-team-kit` skills) send them to the adapter, which stops outside T3; `poteto-crews` stops on its own when T3's tools are missing. Upstream `pstack` can't be installed in the same Claude config dir; the installer refuses.
- Upstream pstack can stay installed in Cursor. Grok Build uses Cursor's plugins and rules. For a name both packs have, a bare `/<name>` loaded p3stack's copy on Grok Build (seen 2026-12-07). `setup-pstack` is the exception: it is the one upstream skill listed to the model, so Grok Build lists it twice, and upstream's writes `~/.cursor/rules/pstack-models.mdc`, which p3stack ignores. Don't type `/setup-pstack` or ask for it in plain words in Grok Build; start it as Install says. In Grok Build, start `deslop`, `control-ui` and `control-cli` the same way, since Cursor's `cursor-team-kit` would list them twice too. The installer warns when Cursor has either plugin. p3stack's copy of a skill with the adapter line starts by reading `~/.p3stack/tree/docs/harness/t3-code.md`; if a thread skips that, upstream's copy loaded, and telling the thread to read `~/.p3stack/tree/skills/<name>/SKILL.md` always works.
- Cursor Automations and `/loop` map to T3 scheduled tasks (`schedule_task`), as the adapter's Automations section describes. A run that wakes itself needs a finish check that can pass or fail, expires 12 hours after it starts unless you name another limit when you start it, and deletes its schedule when it ends. Webhook routines, such as `make-bot-ui`'s, need T3 Connect. T3 gives a webhook run only its prompt, so the prompt carries the payload as `{{body}}` templates.
- Under poteto-mode, "babysit this pr" runs the Babysit playbook on T3's PR tools (`watch_pull_request`, `pull_request_read`, `pull_request_respond`, `ci_logs`, `ci_rerun`) in place of `watch-pr`. They cover GitHub; elsewhere Babysit does one pass and reports, with no wait. Babysit never merges or approves.
- Antigravity's skills are copies, so a skill edit reaches it only after an installer run.
- Seat worktrees and their `t3/<slug>` branches remain after a run settles. T3's opt-in Storage cleanup removes the worktrees.
