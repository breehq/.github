# Bree

An AI teammate your company owns and your team builds together.

Mention Bree in a Slack thread and ask for a change. It starts a task in a
running copy of your app's environment, works on a branch, and opens a pull
request as you. Progress and the result come back to the thread, where anyone
on the team can follow along or steer. The team shares one Bree, so a skill
or tool one person adds is there for everyone.

Each repository describes its app's environment in a `.bree/` definition.
Bree builds that environment, caches each layer, and keeps a warm snapshot
ready, so an agent starts with the database seeded and the dev server
running.

Agents never hold credentials, git credentials included. Anything an agent
does outside its sandbox goes through a gateway that acts as the person who
asked. Policy is enforced in code at those gateways, where a model can't talk
its way around it, and every action is audited.

Every capability is an API and an MCP tool first, so agents can use Bree as
fully as people can. It works with Claude Code and Codex.

Bree is in early development. Follow along at [bree.bot](https://bree.bot).
