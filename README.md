# NeoDB Skills

Agent skills for [NeoDB](https://neodb.social) — search, mark, rate, and review books, movies, music, games, podcasts, and performances.

Compatible with [Codex](https://developers.openai.com/codex/skills), [Claude Code](https://claude.com/claude-code), and any agent that supports the [Agent Skills](https://agentskills.io) standard.

## Skills

| Skill | Description |
|-------|-------------|
| [neodb](skills/neodb/) | Search, mark, rate, review, and manage your NeoDB shelf via API |

## Install

### Codex

```
$skill-installer install https://github.com/user/neodb-api/tree/main/skills/neodb
```

### Claude Code

```bash
cp -r skills/neodb ~/.claude/skills/
```

### Manual

Copy the `skills/neodb/` folder into your agent's skill directory.

## Setup

The skill requires a NeoDB OAuth token. Run the setup script once:

```bash
bash skills/neodb/scripts/setup-auth.sh [instance]
```

Then set environment variables:

```bash
export NEODB_TOKEN="your-access-token"
export NEODB_INSTANCE="neodb.social"  # optional, defaults to neodb.social
```

## License

See [LICENSE.txt](skills/neodb/LICENSE.txt) in each skill directory.
