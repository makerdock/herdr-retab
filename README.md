# herdr-retab

A [Herdr](https://herdr.dev) plugin that names every tab `<status> <task>` from
what its primary pane is doing, and keeps it current as agents work.

```
🔄 Refer Page   🛑 Deploy Fix   ✅ Resume PDF   🟢 Billing Retry   🟣 Share Card
```

| | status | when |
|---|---|---|
| 🔄 | working | the agent is working |
| 🛑 | blocked | the agent is waiting on an approval or a question |
| 🟢 | PR open | the tab's PR is open |
| 🟣 | PR merged | the tab's PR is merged |
| ✅ | done | the agent finished |
| 💤 | idle | the agent is idle |
| 🏃 | running | a plain shell is running a command |
| 🐚 | shell | a plain shell at its prompt |
| ❓ | unknown | Herdr can't classify the agent |

- **Status** comes straight from Herdr, with no model involved. A PR status
  replaces idle, done and shell; working and blocked still show first. The
  tab's PR is the newest `github.com/…/pull/N` link in the pane's output, or
  else the PR for the pane's branch, checked with `gh`.
- **Task** comes from a decision model, [SubQ Snap](https://subq.ai/snap) by
  default (about 0.3 s per call). It picks from candidates built from the
  pane's terminal title, git branch and folder. The tab's old name is always a
  candidate, so names stay put until the work changes.
- **Only its own tabs.** Tabs named by hand or by another tool are left alone.
  Herdr's default numbered tabs, and tabs this plugin named, get updated.

## Install

```sh
herdr plugin install makerdock/herdr-retab
```

On its first start the plugin opens a prompt for your SubQ API key (get one at
[subq.ai](https://subq.ai)). Input is hidden. The key is checked with a test
call, then saved to the plugin's config directory as `.env`, readable only by
you:

```sh
cat "$(herdr plugin config-dir makerdock.herdr-retab)/.env"   # SUBQ_API_KEY=...
```

You can skip the prompt and set the key later, either from the plugin menu
(**Retab: set SubQ API key**) or by writing that `.env` file yourself.

**Without a key it still works.** Status emoji are unaffected, and task names
come from each agent's own terminal title, with no model call, so it's
instant and free. If the prompt can't open (for example, no Herdr window is
attached yet), you get a notification instead, once. If SubQ rejects the key
or can't be reached, tabs fall back to the same title-based names, and a
rejected key is reported once. When you run the CLI by hand without a key, it
uses the Codex CLI or Claude Code if one is installed.

## Requirements

- Herdr 0.9 or later, on macOS or Linux
- `python3` (standard library only)
- `gh`, signed in, for the PR statuses (optional)

## How it works

The plugin hooks `pane.agent_status_changed`, `pane.agent_detected`,
`pane.exited` and `tab.created`, and updates only the tab each event belongs
to. The status emoji changes immediately; then the model checks whether the
task name should change. At most one update runs per tab at a time, and events
that arrive meanwhile are merged into one rerun. The plugin doesn't hook
`tab.renamed`, so its own renames can't trigger it.

## CLI

The plugin's script also works on its own:

```sh
herdr-retab                  # every tab in this workspace
herdr-retab --all            # every workspace
herdr-retab w1:t4            # one tab, by id
herdr-retab --status-only    # status emoji only, no model call
herdr-retab -n               # dry run
herdr-retab --force          # also rename tabs named by hand or other tools
herdr-retab --model codex    # snap | codex | haiku | sonnet | ollama:<model> | heuristic
herdr-retab --style words    # "done: Refer Page" instead of emoji
herdr-retab --set-key        # set the SubQ key
```

## License

MIT
