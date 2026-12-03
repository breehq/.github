# Bree

AI agents for serious engineering work, done as a team.

Bree runs each task in a full, warm copy of your app's environment, built
from a `.bree/` definition with content-keyed caching. Workspaces survive
idle time and restarts, and agents never hold credentials: every action goes
through a gateway, under policy enforced in code, and is audited.

Read more in the [bree](https://github.com/breehq/bree) repository, or at [bree.bot](https://bree.bot).
