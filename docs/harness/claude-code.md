# dstack in Claude Code

dstack skills use Cursor names. In Claude Code, read this file once per session, then map each Cursor name in a skill with the tables below. `<dstack>` means the folder that holds `skills/` and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`. In `-p` mode it is absent, so ask in plain text. |
| Open a todolist, or copy steps into the todolist tool | Use `TodoWrite` if the session offers it. Otherwise keep the list in your reply and update it at each phase. |
| Run another dstack skill (`/name` or "the **name** skill") | `Read` `<dstack>/skills/<name>/SKILL.md` and follow it. The `Skill` tool refuses most dstack skills. When you tell the user to type it, write `/dstack:<name>`. |
| `Grep`, `Glob` | `Bash` with `rg` when the session has no `Grep` or `Glob`. |

## Subagent fields

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `dstack-agent`, `comment-sicko` | `dstack:dstack-agent`, `dstack:comment-sicko` |
| The `model:` line in `dstack-agent`'s file | It defaults to `opus` at `xhigh`. Pass `model` and `effort`, mapped with the Models table, on every `Agent` call that spawns `dstack:dstack-agent`, so the role's model wins over that default. |
| `readonly: true` | `subagent_type: "Explore"`. It keeps `Bash`, so the brief also says "do not edit files", and you check `git status` afterward. |
| `readonly: false` | `general-purpose`. It keeps the session's MCP servers. |
| `environment: "cloud"` | `isolation: "worktree"`. Name the branch or commit the worker checks out. |
| `environment: "local"` | Omit. |
| `cloud_base_branch: <b>` | Tell the worker to check out `<b>` first. |
| `run_in_background: true` | Omit. Subagents run in the background by default and notify you when they finish. |
| `resume` | Spawn a new agent and paste the earlier result into its brief. |
| `file_attachments` | List the paths in the brief. |

## Models

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`, such as `claude-opus-5-5-xhigh` | `model: "opus"` and `effort: "xhigh"`. `model` takes only `opus`, `sonnet`, `haiku`, `fable`. Drop `-fast`. |
| A `gemini-*` slug | Run the seat through `agy`. See Gemini seats. |
| Any other non-Claude slug | Omit `model` so the agent runs on the session model, and say so. |
| `auto` or `inherit-parent` | Omit `model`. |
| The `dstack-models.mdc` rule, `~/.cursor/rules/dstack-models.mdc` | `~/.claude/rules/dstack-models.md`. Claude Code loads it into every new session, so its role lines are already in context. If they are not, read the file. If the file or the role's line is missing, use the skill's default slug. |
| A role value `<model> <effort>`, such as `opus high` | `model: "opus"` and `effort: "high"`. |

## Gemini seats

`Agent` takes only Claude models, so a `gemini-*` seat runs through `agy`, Google's Antigravity CLI. Use it when `agy models` lists the slug. Otherwise omit `model` so an agent fills the seat on the session model, and say so.

1. Give the seat its own worktree or output folder, like every other seat.
2. Write its brief to a file outside that folder. Use the same brief as the other seats, but start it with `First read CLAUDE.md in this folder, if there is one, and follow its rules.`, because `agy` does not load `CLAUDE.md`.
3. From the seat's folder, run this with `Bash` and `run_in_background: true`, in the same message that spawns the other seats:

   ```bash
   agy --model gemini-4-neon-xhigh --mode auto --sandbox -p "$(cat <brief>)" < /dev/null > <report> 2>&1
   ```

   Add `--add-dir <path>` for each other folder the brief names. Keep `--mode auto`. `plan` writes a plan instead of a report, and `accept-edits` stops at the first command. Never pass `--dangerously-skip-permissions`.
4. When the command finishes, read the report. `agy` can fail and still exit 0, so treat an empty report, or one that says `agy: no output produced`, as a seat with no output.

A readonly seat, such as the arena judge, runs the same way. Its brief also says "do not edit files", and you check `git status` afterward.

The code a Gemini seat reads goes to Google and counts toward the user's Google plan.

## setup-dstack

Claude Code loads every `.md` file in `~/.claude/rules/` into each new session, so `setup-dstack` writes its rule there. Follow its steps with these changes:

- Detect. The detected models are the `model` values that the `Agent` tool schema lists, each with an effort from its `effort` values. Write a real model as `<model> <effort>`, such as `opus xhigh`. The effort is the last token, so the budget step works as written. When `agy models` works, the `gemini-*` slugs it lists are detected too. Write those as they are, and tell the user that a Gemini seat sends the code it reads to Google.
- Defaults. Map each default slug with the rows above: `claude-opus-5-5-xhigh-fast` is `opus xhigh`, `claude-opus-5-5-high-fast` is `opus high`, `claude-fable-5-2-high` is `fable high`, and `gemini-4-neon-xhigh` stays as it is when detected, else it is `inherit-parent`.
- Write. Write `~/.claude/rules/dstack-models.md` with no frontmatter, then the comment lines, the `# budget` line, and one line per role from step 5. Overwrite the whole file. Never put the role lines in `CLAUDE.md` or `AGENTS.md`.

## Paths

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.claude/skills/`, `~/.claude/skills/` |
| `~/.cursor/plugins/` | `~/.claude/plugins/` |
| `.cursor/rules/*.mdc`, always-applied rules | `CLAUDE.md`, or `AGENTS.md` when no `CLAUDE.md` exists. Claude Code never reads `.mdc` files. The model rule is the exception. See Models. |
| `https://github.com/danwlk/dstack/blob/main/<path>` | `<dstack>/<path>` when that file exists. The plugin ships the skills, `docs/guide/`, and `README.md`. Read the local copy and never fetch it. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | `~/.claude/projects/<slug>/<session>.jsonl`. The slug is the workspace path with each `/` and `.` changed to `-`, so `/Users/you/proj` is `-Users-you-proj`. The newest `.jsonl` directly in that folder is the current session. Its `<session>/subagents/` folder holds subagent transcripts. Read only this workspace's folder. |

## Cursor-only features

Claude Code has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Claude Code: <step>. <reason>.`, then go on to the next step. Do not stop, ask, or retry. When a later step needs what the skipped step made, such as a URL or a key, leave a placeholder and name it in the line.

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations: routines, `update_state` routine calls, `api2.cursor.sh/automations` webhooks, routine wakes, and `SendToUser` secret requests | Skip with the line. |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads, so triage them with the forge command that the step gives. Skip a step that starts, waits for, or configures Bugbot when the PR has no Bugbot check or comment. |
| Cursor cloud agents | `environment: "cloud"` maps to a worktree, as in Subagent fields. Skip a step that needs the cloud agent itself, such as its dashboard status or its own machine. |
| `/deslop`, `control-cli`, and `control-ui` from `cursor-team-kit` | That plugin is not available here. For `/deslop`, strip needless code and narrating comments from the diff yourself. For the other two, drive the app with the session's browser tools or `Bash`. That is not a skip, so write no line. |
| A built-in PR tool | Use the forge command that the step gives, such as `gh pr create`. That is not a skip, so write no line. |
