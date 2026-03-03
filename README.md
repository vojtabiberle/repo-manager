# repo-manager

A lightweight bash CLI for managing multiple git repositories from a central registry.

Designed for machine-readable output (stdout = data, stderr = messages), making it easy to integrate with automation tools like [ccbot](https://github.com/vojtabiberle/ccbot).

## Requirements

- bash 4+
- [jq](https://jqlang.github.io/jq/)
- git
- [git-wt](https://github.com/vojtabiberle/git-wt) (optional, for worktree commands)

## Installation

```bash
# Clone
git clone https://github.com/vojtabiberle/repo-manager.git ~/tools/repo-manager

# Add to PATH
echo 'export PATH="$HOME/tools/repo-manager:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Configuration

Config lives at `~/.config/repo-manager/repos.json` (auto-created on first run):

```json
{
  "repos_dir": "/home/user/repos",
  "repos": {
    "myproject": {
      "path": "/home/user/repos/myproject",
      "url": "git@github.com:user/myproject.git"
    }
  }
}
```

## Commands

| Command | Description | stdout |
|---------|-------------|--------|
| `list` | List registered repos | TSV: `name\tpath\tbranch\tclean\|dirty` |
| `add <url> [name]` | Clone and register | path of new repo |
| `remove <name>` | Unregister (keeps files) | — |
| `update [name]` | fetch + pull --ff-only | TSV: `name\tupdated\|up-to-date\|failed` |
| `status [name]` | Detailed status | JSON object or array |
| `scan` | Auto-register repos in repos_dir | newly registered names |
| `wt-list <name>` | List worktrees | TSV: `path\tbranch` |
| `wt-add <name> <branch> [--from src]` | Create worktree | worktree path |
| `wt-rm <name> <branch>` | Remove worktree | — |

## Examples

```bash
# Scan existing repos
repo-manager scan

# List all repos
repo-manager list

# Add a new repo
repo-manager add git@github.com:user/project.git

# Check status
repo-manager status myproject

# Update all repos
repo-manager update

# Create a worktree (requires git-wt)
repo-manager wt-add myproject feature-branch
```

## Design

- **stdout** = machine-readable data (TSV or JSON) for programmatic consumption
- **stderr** = human-readable messages
- Atomic config writes via `flock`
- No destructive operations (no push, force, reset, delete)
- Exit codes: 0 = success, 1 = error, 2 = usage error

## License

MIT
