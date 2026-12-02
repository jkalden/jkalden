### Hi, I'm Jens

I run a small real-estate family office in Hamburg and automate its paperwork with Python and Claude. Most of what I build fixes a problem I have myself, and it runs every day.

#### Projects

[mail-to-ledger](https://github.com/jkalden/mail-to-ledger) turns the mail from my prop-firm trading accounts into tax-ready EUR books. Rules handle most mails. For the rest, Claude Haiku and then Sonnet suggest an answer, code checks it, and nothing is booked until I confirm it. On 29 test mails it was right every time, for $0.0047 in total. It comes with 167 offline tests, CI on Ubuntu and Windows, a read-only MCP server and a signed webhook. My private version also sets up each new account in MetaTrader 5 from the credentials mail, so all I type myself is the password from the firm's dashboard.

[lease-desk](https://github.com/jkalden/lease-desk) reads lease contracts as PDF and pulls out the terms, each with a verbatim quote and page number. It answers questions with citations and works out notice deadlines. Search combines SQLite full text with local embeddings, and the agent only gets read-only tools. I fixed the test set before writing any search code. On it, 194 of 196 fields come out right, and the agent answers all 28 test questions correctly.

Still in progress: a job-market radar built on n8n and Postgres, and a cockpit for the property portfolio I manage.

#### How I work

Claude Code writes most of the code. I decide the architecture and what gets checked, and I measure the results: each project has a test set, and the numbers in its README come from recorded runs.

Python · FastAPI · SQLite · Postgres · Anthropic API · MCP · n8n · Docker · GitHub Actions
