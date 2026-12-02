### Hi, I'm Jens

I automate business workflows with Python and Claude, from the inbox to the books. I run a small real-estate family office in Hamburg, so most of what I build solves a problem I have myself and then runs every day.

#### Projects

**[mail-to-ledger](https://github.com/jkalden/mail-to-ledger)**: turns the business mail of my prop-firm trading accounts into tax-ready EUR books. Rules decide first, then Claude Haiku and Sonnet propose, and deterministic checks decide what counts. 29 of 29 test mails right for $0.0047, 167 offline tests, CI on Ubuntu and Windows, a read-only MCP server and a signed webhook. My private version also sets up every new account in MetaTrader 5 from the credentials mail: the only step left for me is the password from the firm's dashboard.

**[lease-desk](https://github.com/jkalden/lease-desk)**: reads lease contracts as PDF, extracts the terms with a verbatim quote and page for every value, answers questions with citations and calculates notice deadlines. Hybrid search (SQLite FTS5 and local embeddings), a read-only tool agent, and a goldset fixed before the search code existed: 194 of 196 fields right, 28 of 28 test questions answered with verified quotes.

In progress: a job-market radar (n8n, Postgres) and a cockpit for the property portfolio I manage.

#### How I work

Claude Code writes most of the code. I set the architecture, the rules and the checks, and I measure before I trust a result: every project has a test set, the numbers in a README come from recorded runs, and no model output is accepted without a deterministic check.

Python · FastAPI · SQLite · Postgres · Anthropic API · MCP · n8n · Docker · GitHub Actions
