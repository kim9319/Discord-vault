# Discord-webhook
# [Discord Webhook Vault](https://kim9319.github.io/Discord-webhook/)

> **Disclaimer:** This project was built **just for fun** as a personal experiment. It is not intended for production use, mission-critical backups, or bypassing platform limits. Use it at your own risk and always follow Discord's Terms of Service.
This tool uses official Discord Webhooks for lightweight notifications and small backups. **Do not abuse this tool** to bypass file size limits (e.g., automated file chunking), spam requests, or use Discord as a mass cloud storage/CDN service. Doing so violates [Discord's Terms of Service](https://discord.com/terms) and Developer Policy, which can result in permanent account termination or IP bans. You are solely responsible for how you configure and use this software.

A lightweight, mobile-friendly, client-side web app that splits files into chunks in your browser, uploads them via a Discord Webhook, and lets you fetch and reassemble them later.
<img width="1246" height="852" alt="image" src="https://github.com/user-attachments/assets/fed384dc-af33-48ac-b01f-15ba62064739" />




## Features
- **100% Client-Side:** Runs in the browser using `Blob.slice()`, `fetch()`, and `localStorage`—no backend required.
- **Mobile-Friendly:** Responsive layout with touch-friendly controls.
- **Chunked Uploads:** Splits larger files into 5 MB, 8 MB, or 20 MB parts.
- **Fetch & Preview:** Reassembles uploaded parts in-browser to preview images/videos or download the original file.
- **Index Export/Import:** Export and import `discord_vault_index.json` to move your file list between devices.

## Usage
1. Open `web/index.html` in your browser [Discord Webhook Vault](https://kim9319.github.io/Discord-webhook/)
2. Paste your Discord Webhook URL in **Webhook Settings** and click **Save**.
3. Select or drop a file to split and upload it.
4. Use **Fetch Image** / **Download** under **Stored Files** to retrieve your file.
5. The index file is stored locally so if you need to check the list of file please export index on the device if possible.
## Notes
- Your Webhook URL and file index are stored locally in your browser's `localStorage`.
- Never share your Webhook URL publicly—anyone with the URL can post to that Discord channel.


## Goals 

1. mobile integrations ✅
2. able to select mutliple file ✅
3. shared index file (setup a database, maybe)
4. edit files (name and content)
5. better ui /ux intergration 
6. able to custom message or text(too lazy)
7.  Tutorial ?
