# dsh-commit-listener

A [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin: `/commit-listen`
watches the session workspace's git worktree and hands every new commit to the agent as a
formal new turn (`agent.followup()` → next-turn inbox → append-only session log).
Worktree-aware by default: `--all` watches every registered worktree,
`--worktree=<name|path>` binds to one, and a bare run in a multi-worktree repo
**asks which one** through a clickable picker above the composer.

## Files

```
package.json               dual-face manifest (dsh.client → lib/client.js)
lib/index.js               host plugin: /commit-listen + worktree/pick fetch routes
lib/client.js              browser half: composer worktree picker + pick panel
test-commit-listener.mjs   self-check against a real temp git repo (node test-commit-listener.mjs)
cordis.patch.yml           the patch-list overlay that loads the plugin
```

## Install (DSH Desktop)

Append the insert entry from `cordis.patch.yml` to the live profile's user patch layer:

```
~/Library/Application Support/dsh-desktop/harness/profiles/web/cordis.patch.yml   # macOS, desktop app
~/.dsh/profiles/<profile>/cordis.patch.yml                                        # default DSH_HOME
```

Use the **`file://` URL form** for the insert name (as in `cordis.patch.yml`):

```yaml
- insert:
    - id: commit-listener
      name: file:///abs/path/to/dsh-commit-listener/lib/index.js
```

A plain path loads the plugin fine, but dsh anchors inserted paths to `file://`
URLs internally, and the profile **config editor then rejects every settings
write** for the entry (`Configuration for "commit-listener" is overridden by a
home patch or command-line overlay`) because its config row carries the live
`file://` name while its own validation composes the plain-path row. The URL
form is identical on both sides and settings save normally.

The patch layer hot-reloads on long-lived surfaces (`patchReload: "live"`); otherwise restart the app.

## Usage

```
/commit-listen                                # multi-worktree repo: pick (click above the composer)
/commit-listen Focus on security risks        # …with your instruction, kept for the pick
/commit-listen --all                          # every registered worktree
/commit-listen --worktree                     # list available worktrees
/commit-listen --worktree=/                   # typing-time picker: menu completes a worktree name
/commit-listen --worktree=feat-x              # one worktree, by name or path
/commit-listen --set-prompt Focus on risks    # save the default analysis instruction (2.b)
/commit-listen --set-prompt="Focus on risks"  # …quoted values work too (one pair is stripped)
/commit-listen --set-prompt                   # clear it back to the built-in prompt
/commit-listen --set-picker=off               # deactivate the picker (2.a): watch session worktree
/commit-listen --set-display=compact          # picker labels: middle-ellipsis, keep the distinguishing tail (default)
/commit-listen --set-display=wrap             # picker labels: show the full name and let it wrap
/commit-listen --config                       # show current settings
/commit-listen --status                       # what is listening (or pending) + settings, zero tokens
/commit-listen off                            # stop watching
```

- Polls `git worktree list --porcelain` every 2.5 s — one subprocess covers every
  worktree. Bursts between polls coalesce into one turn per changed worktree
  reporting the full `base..latest` range (diffstat + truncated unified diff),
  labeled with that worktree's path and branch. Truncation is self-serve: when
  the diff was cut at 7,500 characters or the commit list hit its 25-entry cap,
  the turn carries a `Note:` line with the exact `git -C <worktree> diff` /
  `git -C <worktree> log --oneline` command (full SHAs) so the agent — which
  has shell access — can retrieve the rest itself; the diffstat is bounded at
  30 lines with a truncation marker.
- Failure guard: a repository that breaks while its directory remains
  (unmounted drive, corrupted `.git`) no longer silences the listener forever —
  after 10 consecutive failed polls (≈25 s) the listener stops and delivers
  exactly one final turn saying so, with the last git error wrapped in the
  standard guardrail; re-run `/commit-listen` to start again. Transient
  failures (rebase, gc, index lock) heal silently — the counter resets on any
  successful poll. `COMMIT_LISTENER_MAX_FAILURES` overrides the threshold
  (read at module load); a vanished workspace stops the same way, with a
  best-effort notice.
- **Interactive picker (feat 1)**: when the repository has more than one
  watchable (non-bare, with commits) worktree and no scope flag is given, the
  command does not start anything — the browser half renders one full-width
  panel above the composer (`conversation.input.dock`) with a button per
  worktree (the session's tagged) plus an **All worktrees** button. The button
  grid fills the available width, wraps into as many columns as fit, and
  scrolls inside a viewport-bounded height so large worktree sets stay readable
  without burying the composer. Labels default to **compact**: long names and
  branches are middle-ellipsized (`feat-cierre-…-simplification`) so worktrees
  that share a long prefix still show their distinguishing tail; hovering any
  tile shows the full branch and path. `--set-display=wrap` switches labels to
  wrapped full names. A click POSTs the worktree's exact path (not a
  possibly ambiguous basename) to the host's pick route and starts the listener
  with the invocation's prompt; the pending pick carries the live agent, so a
  session created before this plugin instance loaded still starts reliably.
  **×** dismisses. The multi-worktree command result is informational
  (`kind: 'success'`, not the red error treatment); on the TUI (or wherever the
  panel cannot load) it carries the plain discovery listing instead.
- **Status query (`--status`)**: a UI-only, zero-token report of this session's
  state: the mode (and target) in force, one line per watched worktree
  (branch, name, short baseline HEAD — with an arrow once heads moved past the
  start baseline), the prompt in force and where it came from (inline /
  configured default / built-in), a pending worktree pick, and the persisted
  settings. The same dock panel shows a persistent one-line
  `listening: repo @ a1b2c3d (all)` chip with a **×** stop button while a
  listener runs — no new route: `GET /api/commit-listener/pick` (the poll the
  panel already runs) now carries a `listening` field, and
  `POST {target:"__stop__"}` (a sentinel that is never a legal worktree name)
  stops the listener whether or not a pick is pending.
- **Settings (2.a/2.b)**: `--set-prompt <text>` stores a global default
  instruction (inline text at invocation still wins over it, and it wins over
  the built-in prompt); `--set-picker=off` deactivates the picker so a bare run
  watches the session worktree without asking; `--set-display=compact|wrap`
  chooses how picker labels fit (middle-ellipsis preserving the tail, or
  wrapping the full name; hover always shows the full path). All persist in the
  plugin's own config through the profile config editor (survives restarts,
  editable in the patch yml as `config: { prompt: …, picker: …, display: … }`). Saving reloads the plugin's
  fiber — active listeners now **re-arm automatically** from their last seen
  commits (nothing missed, nothing reported twice; `/commit-listen --status`
  confirms). Exceptions: a true *file* change re-imports the plugin module and
  leaves listeners stopped (re-run `/commit-listen` after editing plugin
  files), and an explicit `off` always stays off.
- Worktree scoping: the default watches only the worktree containing the
  **session workspace** (`agent.session.header.cwd`) — linked worktrees hold
  private HEADs, so sibling commits never fire a turn. `--all` watches every
  registered worktree (bare and unborn skipped, late arrivals baselined
  silently); `--worktree=<name|path>` binds to exactly one. A bare or empty
  `--worktree` is a read-only discovery query: it lists every registered
  worktree (branch, short HEAD, path, session marker) as a UI-only result and
  starts nothing — an active listener survives it.
- **Typing-time picker**: the browser half registers a second source under the
  composer's `/` trigger — type `--worktree=/` in the draft and the completion
  menu lists the repository's worktrees (branch · path, session worktree
  marked); Tab/Enter inserts the name inline. Worktree data comes from the
  host's `/commit-listener/worktrees` fetch route, resolved per session.
- **Live ghost hint**: when the session workspace has more than one worktree,
  the composer hint re-registers with the real names — `--worktree=<repo|feat-x>`
  — so they are visible (and copyable) while typing; refreshed on session open
  and every 10 s. A single worktree keeps the generic form.
- Stops on `/commit-listen off`, on the composer chip's **×**, on session close
  (`agent/disposed`), on plugin unload/HMR (`ctx.effect` disposer), and through
  the failure guard above (persistent git failures or a vanished workspace —
  each with exactly one final notification turn). One exception: a settings
  save is a config-only fiber update that reuses the cached module instance, so
  a module-level handoff re-arms every listener automatically after the reload.
  Explicit stops (`off`, chip **×**, session close, and failure-guard halts)
  stay off across any reload.
- Commands never consume model context: results render in the UI only, while
  `command/run` / `command/done` land in the session log for auditability.
