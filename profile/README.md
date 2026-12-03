# Bree

AI agents for serious engineering work, done as a team.

Starting an agent in the cloud is the easy part. Bree is built for what
engineering teams care about once agents do real work: environments that are
fast and reproducible, workspaces that last, and security boundaries strict
enough for compliance.

Each repository describes its app's environment in a `.bree/` definition:
build steps, services such as Postgres, and the dev server. Bree builds it
with content-keyed caching, so a change rebuilds only what it touches, and
keeps a warm snapshot ready. A task starts in a running copy of the app, with
the database seeded and the server up.

Agents run in isolated sandboxes that are checkpointed when idle and resume
where they left off, on any worker. An agent can change its own environment
and move into the new build with its session and uncommitted work intact.

Agents never hold credentials, git credentials included. Everything an agent
does outside its sandbox goes through a gateway that acts as the person who
asked, under policy enforced in code. Every action is audited, and each
organization's data is isolated down to the database.

The team shares one Bree. Anyone can hand it work from the CLI or Slack,
follow along and steer, and it opens pull requests as the person who asked.
It works with Claude Code and Codex.

Bree is in early development. Follow along at [bree.bot](https://bree.bot).
