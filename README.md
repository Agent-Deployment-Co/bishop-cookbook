# Bishop Cookbook

Plugins for agents running under [Bishop](https://bishop.agentdeployment.co). The repository is one plugin marketplace, `bishop-cookbook`, that Claude and Codex both install from. Each directory in `plugins/` is one plugin.

| Plugin | What it does |
|---|---|
| [`bishop-memory`](plugins/bishop-memory/skills/memory/SKILL.md) | Remembers what people teach the agent across every conversation, kept as Markdown notes on a `memory` branch apart from the agent's own files. |
| [`bishop-notion`](plugins/bishop-notion/skills/notion/SKILL.md) | Searches, reads, and writes the team's Notion pages and databases through the agent's own Notion connection. |

## Adding a plugin to an agent

Declare the plugin in the agent's repository and commit the change. Bishop installs the plugins an agent's committed settings declare on the first turn of each new thread, under both harnesses, with nothing to run or trust on the host first. [Harness configuration](https://bishop.agentdeployment.co/running/harness) covers the details.

An agent either follows this repository's `main` branch or pins a commit of it. Following `main` means a plugin change reaches the agent without a commit to the agent's repository. Pinning means each update is a commit there, so whoever owns the agent reviews it first. An agent that runs under both harnesses declares the plugin in both files, the same way in each.

### Following main

For Claude, in `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "bishop-cookbook": {
      "source": { "source": "github", "repo": "Agent-Deployment-Co/bishop-cookbook" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "bishop-memory@bishop-cookbook": true }
}
```

Bishop refreshes a marketplace marked `autoUpdate` before a new thread's first turn, at most once an hour. Without `autoUpdate`, the host keeps the first copy it fetched.

For Codex, in `.codex/config.toml`:

```toml
[marketplaces.bishop-cookbook]
source_type = "git"
source = "https://github.com/Agent-Deployment-Co/bishop-cookbook.git"
ref = "main"

[plugins."bishop-memory@bishop-cookbook"]
enabled = true
```

Bishop fetches a Codex marketplace once per process, so a change reaches new threads after Bishop restarts.

Under either harness, a change arrives only when the plugin's `version` changes, and threads already running keep the copy they started with.

### Pinning a commit

For Claude, declare the plugin in an inline marketplace with the commit as its `sha`:

```json
{
  "extraKnownMarketplaces": {
    "bishop-cookbook": {
      "source": {
        "source": "settings",
        "name": "bishop-cookbook",
        "plugins": [
          {
            "name": "bishop-memory",
            "source": {
              "source": "git-subdir",
              "url": "https://github.com/Agent-Deployment-Co/bishop-cookbook.git",
              "path": "plugins/bishop-memory",
              "sha": "<commit>"
            }
          }
        ]
      }
    }
  },
  "enabledPlugins": { "bishop-memory@bishop-cookbook": true }
}
```

For Codex, set `ref` in the declaration above to the commit instead of `main`.

To update a pinned plugin, change the commit. A changed pin installs on the next new thread. Codex keeps one cached copy of each plugin and replaces it only when the plugin's `version` changes, even when the pin moves.

### Removing a plugin

Delete its entries from both files.

An agent that copied memory from an earlier version of this repository has it in `.agents/skills/bishop-memory` and `.claude/skills/bishop-memory`. Delete both when adding the plugin, or the agent loads it twice.

## Testing

Tests go in `test/`, outside the plugins so they never reach an agent. The setup is Bishop's: vitest for tests, Biome for linting and formatting, and `tsc` for typechecking, all run by `npm run check`, which CI runs on every pull request. Node 24 or later.

```sh
npm install
npm run check
```

`test/manifests.test.ts` fails when the Claude and Codex manifests disagree about a plugin. A plugin's scripts get tests in `test/<plugin>/`. A test runs a script the way an agent does, with `runScript` in `test/support/script.ts`, and asserts on its exit status, output, and what it left on disk. `test/support/git.ts` makes real repositories in temp directories, with a bare repository on a local path standing in for the remote, so nothing reaches the network. Both run git with the developer's own git config shut out.

## bishop-memory

The agent keeps one Markdown note per topic in a checkout of a `memory` branch, which shares no history with the agent's own files. Every conversation on the host reads and writes that one checkout, so a note saved in one thread is there for the next without a fetch. Each save is a commit saying what was learned and who taught it, pushed to the remote, so the history is a log of what the agent was taught and any change can be undone. Because memory lives on its own branch, saving never moves the branch Bishop runs the agent from, and the agent's own branch can stay protected.

Under Bishop, `memory.sh` reads who taught a fact from the [turn file](https://bishop.agentdeployment.co/reference/agent-environment#the-turn-file) and records it in a `Taught-by` trailer as the sender's handle, and records the turn in a `Bishop-Turn-Id` trailer. The agent names who taught it instead when that isn't the sender, as when a turn answers several people or comes from a schedule.

`memory.sh` makes every change, holding a `flock` lock so concurrent saves on one host take turns. It pulls before each save and refuses one made against a version of the topic that has since changed. A save that can't be pushed stays on the host and goes out with the next one. If something else changed the same topic before it went out, the remote's version wins: the save is kept on a `refs/memory/set-aside/*` ref in the checkout and handed back to the agent to merge.

### Setting it up

Once per agent, create the branch from any clone of the agent's repository:

```sh
git switch --orphan memory
git commit --allow-empty -m "Start memory"
git push origin memory
```

Then on each host that runs the agent, make sure the user Bishop runs as has a git identity (`git config --global user.name` and `user.email`) and can push to the agent's repository. `bishop github setup` provides a credential, and `gh auth setup-git` makes git use it.

That's all. The first time the agent reads or saves memory, `memory.sh` clones the branch from the `origin` of the agent's working directory into `~/.local/share/bishop-memory/<owner>-<repo>`, or under `$XDG_DATA_HOME` when that is set. A branch that doesn't exist yet fails the clone, and the agent tells people it can't remember things yet.

Under `agent.sandbox`, grant `~/.local/share/bishop-memory` read and write in the nono profile Bishop uses. Bishop's own grants don't reach it.

The host needs `flock`, which util-linux provides on Linux. On macOS, install it with Homebrew.

With more than one host, each pulls the others' notes only when it saves, so a host that hasn't saved lately reads older notes.

### Settings

Both are optional, set in Bishop's `.env`, and take effect when Bishop restarts.

| Variable | Default | What it sets |
|---|---|---|
| `AGENT_MEMORY_HOME` | `~/.local/share/bishop-memory/<owner>-<repo>` | Where the memory checkout lives. A directory you name here must already be a checkout of the branch, since `memory.sh` clones only into the default. |
| `AGENT_MEMORY_BRANCH` | `memory` | The branch memory lives on. `memory.sh` refuses a checkout of any other branch. |

Version 1 of this plugin read `AGENT_MEMORY`. Rename it to `AGENT_MEMORY_HOME`, or delete it to use the default.

### Moving from notes on the default branch

Earlier versions kept notes under `memory/` on the default branch. Copy those files into the new checkout, commit and push them there, then delete `memory/` from the default branch.

## bishop-notion

The agent reaches Notion through its REST API as its own internal Notion connection, not as any person, so it sees only the pages and databases shared with that connection. It searches page titles, reads pages as Markdown, queries databases, and creates and edits pages and rows. It writes only when someone asks, and confirms before rewriting a whole page. It never deletes content, trashes pages, or changes a database's schema unless someone asks for that change.

`notion.sh` makes every call. It reads the token from `NOTION_TOKEN`, pins the Notion API version, and retries rate limits and brief gateway errors. The token goes to curl in a header file in the temp directory, never on the command line, and the file is deleted when the call ends.

### Setting it up

1. In Notion's [developer portal](https://app.notion.com/developers/connections), create an **internal** connection for the agent. Under Capabilities, turn on only what it should do: usually **Read content**, **Update content**, and **Insert content**, with comments off and **No user information** (or user info without email).
2. Put its token in `NOTION_TOKEN` in Bishop's `.env`, then restart Bishop. The agent inherits Bishop's environment. Keep the token out of the agent's repository and out of chat.
3. Share pages with it: on each top-level page or teamspace page the agent should use, open `•••` → **Connections** and add the connection. Pages under a shared page inherit access.

Until `NOTION_TOKEN` is set, the agent tells people Notion isn't connected yet.

The host needs `curl` and `jq`. Bishop's container image has both. Under `agent.sandbox` there is nothing to grant: the script writes only to the temp directory, and the sandbox leaves the network open.

An agent that copied this skill into `.claude/skills/notion` or `.agents/skills/notion` has it twice once the plugin is enabled. Delete the copy when adding the plugin.
