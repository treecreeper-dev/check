# Treecreeper check

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-treecreeper-dev-check-81c3d2bf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-treecreeper-dev-check-81c3d2bf)

A GitHub Action that checks the agent skills and MCP servers in a repository against the
[Treecreeper](https://treecreeper.dev) record. The job fails when one of them is flagged, has changed since you
approved it, or is new.

There is no account to create and no token to store.

## Add it

Save this as `.github/workflows/agent-components.yml`:

```yaml
name: Agent components
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "17 6 * * *"
  workflow_dispatch:
    inputs:
      approve:
        description: Print a lock file for what is in the repository now
        type: boolean
        default: false
permissions:
  contents: read
  id-token: write
jobs:
  treecreeper:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: treecreeper-dev/check@v1
        with:
          approve: ${{ inputs.approve }}
```

`id-token: write` lets the run prove to the Treecreeper API which repository it is. That is the only identification
the check needs. The daily schedule is there because a remote MCP server can change without any commit in your
repository.

## What it looks at

- Skill folders in `.claude/skills`, `.agents/skills`, `.agent/skills`, `.cursor/skills`, `.codex/skills`,
  `.github/skills`, `.opencode/skills`, `.gemini/skills` and `skills`.
- Remote MCP servers named in `.mcp.json`, `mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`,
  `.agents/mcp_config.json`, `.gemini/settings.json`, `.claude/settings.json` and `.claude/settings.local.json`.
- That covers Claude Code, Cursor, VS Code, Codex, OpenCode, Gemini CLI and Antigravity. On your own machine,
  `--user` adds what is set up for your account, such as Antigravity's `~/.gemini/config/mcp_config.json`, its
  `~/.gemini/config/skills` and its installed plugins.
- Servers started with `npx`, `uvx`, `pipx run` and the like. The check works out which npm or PyPI package the
  command runs and looks that up: new versions, a new install script, a changed publisher, a known-malicious
  listing.
- Claude Code plugins enabled in `.claude/settings.json`, with their hooks, commands and bundled servers.

For each one the run prints a line: whether the record has seen it, whether it changed, and what a review of the
change said. A skill you have edited is not in the record, so it is searched on the runner with the same pattern
rules instead.

## Approving

Without a lock file the check is mostly a report. It fails only when something is flagged: a second, closer model
review judged it suspicious or malicious, or a package is on the OSV malicious list. A concern from the first automated
pass alone shows as unreviewed.

To pin what you have, run the workflow by hand (Actions, Agent components, Run workflow) with `approve` ticked.
The run summary prints a `treecreeper.lock.json`. Commit it to the root of the repository. From then on the check
also fails when a component differs from the lock file or a new one appears. Repeat this after you accept a change.

Flagged components are left out of the lock file, so they keep failing until you remove or replace them.

Deleting the lock file turns pattern failures into warnings, so review its removal like any other change to the check.
A lock file that is damaged stops the check with an error.

## Inputs

| Name | Default | What it does |
| --- | --- | --- |
| `path` | `.` | Folder to check, relative to the repository. |
| `approve` | `false` | Print a lock file in the run summary and skip the check. Nothing in the repository is changed. |
| `strict` | `false` | Also fail on components that are unknown, modified, behind or not yet reviewed. |
| `lock-file` | `treecreeper.lock.json` in `path` | Where the lock file is. |
| `token` | none | An API token, if you were given one. Not needed with `id-token: write`. |
| `api-url` | `https://api.treecreeper.dev` | Address of the lookup API. |

## Outputs

| Name | What it holds |
| --- | --- |
| `result` | `pass` or `fail` |
| `failing` | Number of components that failed |
| `components` | Number of components found |
| `lock-file` | With `approve`, the path of the proposed lock file on the runner |

## What is sent

- The name of each skill, its folder, the path of each file inside it, and a hash of each of those files.
- MCP server addresses. Usernames, passwords and query strings are removed, and so are parts of the path that look
  like a key: a UUID, a known key prefix such as `sk-` or `ghp_`, or 20 or more letters, digits, `-` and `_` with at
  least one letter and one digit. A long name made of ordinary words is kept. A key in another form would be sent.
- The name and version of an npm or PyPI package that a server runs. Not the rest of the command.
- The names of enabled plugins and the marketplaces they come from.
- GitHub's identity token for the run, which names the repository. We keep the name of a public repository. For a
  private one we keep only GitHub's number for it.

If the account that owns the repository has its view on, we also keep the repository's name and
the list above, so the view can show what the organisation runs. A scheduled job deletes a list that has not arrived
for 30 days, and the lists and history in a view 30 days after we end the view. Otherwise nothing about a run is kept
beyond a daily count of checks, components and flagged components.

File contents, headers, environment variables and prompts are never sent. The whole check is the two Python
files in this repository, and they use the standard library only.

## Limits

- Pull requests from forks get no identity token from GitHub, so the check stops with a message. Keep the push or
  schedule trigger so the main branch is still checked.
- One repository can run 30 checks a minute.
- A flag means someone should read the change. It is not proof of an attack. Pattern rules give false alarms and a
  model can be wrong, which is why the run prints the text it is talking about.
- A local server that is not a public npm or PyPI package is listed but its code is not examined.

## On your own machine

CI sees what a repository declares. Skills, plugins and servers set up for your own account are in no repository,
so check them where they run.

```bash
curl -fsSLO https://raw.githubusercontent.com/treecreeper-dev/check/v1/treecreeper.py
```

```bash
python3 treecreeper.py login
```

```bash
python3 treecreeper.py check --user
```

`login` shows a code to confirm on GitHub. It asks for nothing beyond your public profile, and what it saves is a
Treecreeper token for looking things up and managing your account. We keep your GitHub username and account number, and for
each day you use it a count of checks, components and flagged components. A folder in your home folder is named from
`~`, so your computer's username is not sent.

To delete your account and those counts, run `python3 treecreeper.py logout --delete-account`.

A company that would rather not use GitHub accounts can ask for a company key by writing to hello@treecreeper.dev. Each
machine then runs `python3 treecreeper.py login --key` once, and we keep the daily counts for the key and nothing about the
person or the machine.

### Run it with uvx or pipx

The repository is also a Python package, so either of these runs the check without downloading a file by hand.
Nothing else is installed.

```bash
uvx --from git+https://github.com/treecreeper-dev/check@v1 treecreeper check --user
```

```bash
pipx run --spec git+https://github.com/treecreeper-dev/check@v1 treecreeper check --user
```

The command is then `treecreeper` wherever this page says `python3 treecreeper.py`, so you sign in with
`treecreeper login`.

## In Claude Code

The plugin in [`plugin/`](https://github.com/treecreeper-dev/check/tree/main/plugin) runs the same check
when a session starts and stays quiet unless something is flagged.

```text
/plugin marketplace add treecreeper-dev/check
/plugin install treecreeper@treecreeper
/treecreeper:login
```

It also has a skill that tells Claude to look a component up in the record before installing it.

## MCP server

`treecreeper mcp` runs the check as an MCP server on your own machine, so an agent can call it as a tool. It speaks MCP
over standard input and output. [uv](https://docs.astral.sh/uv/) needs to be installed for the commands below.

Sign in once first:

```bash
uvx --from git+https://github.com/treecreeper-dev/check treecreeper login
```

In Claude Code:

```bash
claude mcp add treecreeper -- uvx --from git+https://github.com/treecreeper-dev/check treecreeper mcp
```

Or in a project's `.mcp.json`:

```json
{
  "mcpServers": {
    "treecreeper": {
      "type": "stdio",
      "command": "uvx",
      "args": ["--from", "git+https://github.com/treecreeper-dev/check", "treecreeper", "mcp"]
    }
  }
}
```

Other clients that read an `mcpServers` block take this:

```json
{
  "mcpServers": {
    "treecreeper": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/treecreeper-dev/check", "treecreeper", "mcp"]
    }
  }
}
```

It has two tools:

| Tool | What it does |
| --- | --- |
| `check_project` | Checks a project folder, like `treecreeper check`. It lists what is flagged, what changed since it was approved and what is new. With `include_user_setup` it also covers what is set up for your account, like `--user`. |
| `lookup_component` | Shows what the record holds on one skill, remote MCP server, npm package or PyPI package. A skill or server comes with its dated history. |

Both tools only read. They cannot approve a change, write the lock file or sign in. They send what the check sends, listed
under [What is sent](#what-is-sent), and never report to an organisation's view. They do not wait for a component the
record is reading for the first time. The answer says so, and you can ask again in a minute.

A component with no flag is not proven safe. The record can miss things.

### Hosted endpoint

The change history on the [public lookup pages](https://treecreeper.dev/lookup) is also an MCP server at
`https://api.treecreeper.dev/mcp`. It needs no sign-in and nothing installed, and it reads no files on your machine.

In Claude Code:

```bash
claude mcp add --transport http treecreeper-record https://api.treecreeper.dev/mcp
```

Other clients take the address as a Streamable HTTP server.

| Tool | What it does |
| --- | --- |
| `search_record` | Finds skills and MCP servers in the record by part of a name, a repository or an address. |
| `skill_history` | Shows when a skill in a public GitHub repository was first recorded and which files changed on which date. |
| `server_history` | Shows when a server in the official MCP registry was checked, the tool names it returned and what changed. |

It shows what the public pages show: dates, file names, tool names and what changed. It does not check your project and
has no security review in it. For those, use `treecreeper mcp` above.

<!-- mcp-name: dev.treecreeper/treecreeper -->

## For an organisation

Organisation views are by request for now. A GitHub admin of the organisation signs in and asks for one:

```bash
python3 treecreeper.py login --org <name>
```

```bash
python3 treecreeper.py org <name> --enable --note "About 40 people. Reply to ann@example.com"
```

The note is optional. You can also write to hello@treecreeper.dev. We turn each view on by hand, and
`python3 treecreeper.py org <name>` shows whether it is on. We keep the organisation's name and GitHub number, who
asked, when, and the note. Until the view is on, no lists are kept for it.

Once it is on, checks from its repositories, and from machines that set `TREECREEPER_REPORT_TO=<name>`, are gathered into one
list of what the organisation's agents run, with a webhook alert when something in it is flagged or changes.
`python3 treecreeper.py org <name> --open` shows it.

A machine that reports also sends its name, which is kept with the person's GitHub username. To use the view or report
from a machine, sign in with `python3 treecreeper.py login --org <name>`. GitHub's answer that you belong counts for 30
days, then you run it again. Checks from repositories do not need this.

An admin can turn the view off, or withdraw a request, with `python3 treecreeper.py org <name> --disable`. That deletes
its lists, history, webhook and the request, and nothing about the view is kept. A request that is still waiting is also
deleted when the person who made it deletes their account. Copies in backups are deleted after about a month.
