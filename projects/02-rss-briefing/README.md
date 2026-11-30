# 02 - RSS Digest

Sends a daily email with the top articles from my favorite RSS feeds, filtered by keywords.

![Workflow canvas](screenshots/workflow.png)

## What it does
1. Reads the latest articles from two RSS feeds
2. Combines them into one list
3. Keeps only articles whose titles match my keywords
4. Limits the list to the top 5
5. Builds one formatted message and emails it to me

## Workflow
Schedule Trigger -> RSS Read (x2) -> Merge -> Filter -> Limit -> Aggregate -> Edit Fields -> Send Email

## Services used
- n8n (self-hosted, Docker)
- RSS feeds (Hacker News and freeCodeCamp)
- SMTP email (Gmail with an app password)

## Setup
1. Import `workflow.json` into n8n (**⋯** menu > **Import from file**).
2. Replace the two RSS URLs with feeds you like.
3. Edit the keywords in the **Filter** node.
4. Turn on 2-Step Verification on your Google account and create an **app password**.
5. Create an SMTP credential in n8n:
   - Host: `smtp.gmail.com`
   - Port: `465`
   - SSL/TLS: on
   - User: your Gmail address
   - Password: your app password
6. In the **Send Email** node, set your From and To addresses.
7. Test with **Execute workflow**, then publish the workflow.

## Notes
- The workflow only runs on schedule while n8n is running.
- Never commit your app password or real email address to GitHub.

## What I learned
- How to combine data from several sources with the Merge node
- How to filter items using conditions with OR logic
- How the Aggregate node turns many items into one list, so I get one email instead of many
- How to use a JavaScript expression to format a message
- How to set up SMTP credentials safely with an app password