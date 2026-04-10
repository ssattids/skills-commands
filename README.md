# skills-commands

A collection of reusable Claude Code/Cursor skills and slash commands.

## Structure

```
skills/       # Skill prompts loaded by the Claude Code harness
commands/     # Slash command prompts (e.g. /commit, /pull-request)
settings.json # Do not include authored by agent
```

## Commands

| Command | Description |
|---|---|
| `/commit` | Stages and commits changes with a generated message |
| `/pull-request` | Creates a PR from the current branch |
| `/pull-request-review` | Reviews the current branch's changes against base |
| `/write-tests` | Generates tests for recently modified code |

## Skills

| Skill | Description |
|---|---|
| `code-review` | Inline code review during development |

## Usage

Symlink the `commands/` and `skills/` directories into `~/.claude/` so Claude Code picks them up automatically.

**macOS / Linux**

```bash
# Clone the repo
git clone https://github.com/your-username/skills-commands ~/projects/skills-commands

# Symlink commands and skills into ~/.claude
ln -s ~/projects/skills-commands/commands ~/.claude/commands
ln -s ~/projects/skills-commands/skills ~/.claude/skills
```

If `~/.claude/commands` or `~/.claude/skills` already exist, remove them first:

```bash
rm -rf ~/.claude/commands ~/.claude/skills
ln -s ~/projects/skills-commands/commands ~/.claude/commands
ln -s ~/projects/skills-commands/skills ~/.claude/skills
```
  