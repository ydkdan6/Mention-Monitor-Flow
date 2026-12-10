AI Brand Mention Monitor (n8n)

An n8n workflow that watches social media for mentions of a business, uses AI to decide whether each mention is genuine, rates its sentiment and urgency, and sends the owner an instant Telegram alert with a suggested reply.

Workflow screenshot

Why this exists

Small businesses often find out about complaints days late. This workflow catches mentions within minutes, filters out noise, and hands the owner a ready-to-use reply.

How it works
Schedule → Config → Apify (X) → Clean → Remove Duplicates
        → AI analysis → Merge fields → IF → Telegram alert
#	Node	What it does
1	Schedule Trigger	Runs the workflow automatically (every 30 minutes).
2	Config (Edit Fields)	Stores the business name, search keyword, and Telegram chat ID.
3	Apify	Runs a tweet-scraper actor to find recent posts for the keyword.
4	Clean (Code)	Converts raw results into one standard shape: business, source, post_id, author, text, url, date. Drops empty results.
5	Remove Duplicates	Remembers seen post_ids so the same post never alerts twice.
6	AI analysis (Basic LLM Chain)	Decides if the post is really about the business, then returns sentiment, urgency, a one-line summary, and a suggested reply as structured JSON.
7	Merge fields (Edit Fields)	Combines the AI output with the original post details (URL, source, chat ID).
8	IF	Passes only posts that are genuinely about the business (removes false positives).
9	Telegram	Sends the owner an alert with the summary, link, and suggested reply.
Example alert
🚨 Zara mentioned on x
Sentiment: negative | Urgency: high

Customer says their order arrived three days late.

🔗 https://x.com/...

Suggested reply:
Sorry about the delay. Please DM us your order number and we'll fix this today.
Tech stack
n8n (workflow automation)
Apify (scraping)
OpenAI or Gemini (analysis)
Telegram Bot API (alerts)
Setup
Import mention-monitor.json into n8n (Workflows → Import from File).
Create a Telegram bot with @BotFather, then message your bot /start. Get your chat ID from @userinfobot.
Get an Apify API token (Settings → Integrations) and add it as an Apify credential in n8n.
Add an AI credential (OpenAI or Gemini) to the chat model node.
Edit the Config node:
business: the brand name
keyword: what to search for
chat_id: your Telegram chat ID
Run it once manually to test, then toggle the workflow Active.
Customisation
Add sources: copy the Apify + Clean nodes, change the actor and field mapping, and join them with a Merge node (Append). Keep the clean step's output shape identical.
Alert only on bad news: add a second IF condition, sentiment = negative.
Multiple businesses: read business names and keywords from a Google Sheet instead of hardcoding them in Config.
Known limitations
Scraper availability and free-plan limits vary by Apify actor. If you get empty results, check the actor's input and plan limits.
Public data only. Private posts cannot be seen.
Keyword matching can produce false positives, which is why the AI filter step exists.
The workflow only alerts and suggests replies. It never posts anything on its own.
Roadmap
[ ] Reddit and Google News sources
[ ] Daily digest of mentions and sentiment trend
[ ] Log all mentions to Google Sheets
[ ] Error-handling workflow that alerts on failures
Author

Built by Daniel. Open to automation projects, so feel free to reach out.
