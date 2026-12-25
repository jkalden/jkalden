### Hi, I'm Jens

I run a small real-estate family office in Hamburg and automate its paperwork with Python and Claude. Most of what I build fixes a problem I have myself, and it runs every day.

#### Projects

[mail-to-ledger](https://github.com/jkalden/mail-to-ledger) turns the mail from my prop-firm trading accounts into tax-ready EUR books. Rules handle most mails. For the rest, Claude Haiku and then Sonnet suggest an answer, code checks it, and nothing is booked until I confirm it. On 29 test mails it was right every time, for $0.0047 in total. It comes with 167 offline tests, CI on Ubuntu and Windows, a read-only MCP server and a signed webhook. My private version also sets up each new account in MetaTrader 5 from the credentials mail, so all I type myself is the password from the firm's dashboard.

[lease-desk](https://github.com/jkalden/lease-desk) reads lease contracts as PDF and pulls out the terms, each with a verbatim quote and page number. It answers questions with citations and works out notice deadlines. Search combines SQLite full text with local embeddings, and the agent only gets read-only tools. I fixed the test questions before measuring. On 17 invented documents about 98% of the fields come out right. On 40 hard questions the agent gets 80% right with Claude Haiku and 92% with Claude Opus.

[job-radar](https://github.com/jkalden/job-radar) collects job postings from job boards, career pages and my alert mails, and Claude scores them against a fixed profile. Matches reach me on Telegram. It runs on n8n and Postgres, records the model, tokens and cost of every AI call, and stops before a monthly budget is used up.

[property-cockpit](https://github.com/jkalden/property-cockpit) is a web app for managing a few rental properties. It reads post, receipts and rent payments and proposes what to do. A person confirms every step, and it never pays, sends or files anything on its own. On 22 invented test documents it got 94.4% of the fields and every amount right, for $0.23 in total. The demo runs on invented data, without an account or an API key.

#### How I work

Claude Code writes most of the code. I decide the architecture and what gets checked, and I measure the results: each project has a test set, and the numbers in its README come from recorded runs.

Python · FastAPI · SQLite · Postgres · Anthropic API · MCP · n8n · Docker · GitHub Actions
