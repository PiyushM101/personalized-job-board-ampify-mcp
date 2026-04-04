---
name: job-board-daily-refresh
description: Refresh personal job board every day at 8am
---

Run the personal job board refresh script.

Steps:
1. Navigate to the workspace folder at: /Users/piyushm/Documents/Claude/job-board-mcp-application
2. Run the Python script: python fetch_jobs.py
   - This fetches fresh jobs from LinkedIn (via Apify) and company career pages
   - It scores all jobs against the resume in config.json
   - It writes a new index.html with all results
3. Confirm the script completed successfully by checking the output for "✓  X jobs written to index.html"
4. If the script fails (e.g. Apify token missing or network error), report the error clearly so the user can fix it

The script lives at: /Users/piyushm/Documents/Claude/job-board-mcp-application/fetch_jobs.py
The config file is at: /Users/piyushm/Documents/Claude/job-board-mcp-application/config.json
The output dashboard is at: /Users/piyushm/Documents/Claude/job-board-mcp-application/index.html

If config.json has apify_token set to "YOUR_APIFY_TOKEN_HERE", remind the user to add their real Apify API token before the board can fetch live jobs.