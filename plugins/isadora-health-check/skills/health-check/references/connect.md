# Connect a website

Give one step at a time and wait for the user. Never ask for the key in the chat. Each person makes their own key for each website.

## What the website needs

- WordPress 6.9 or newer, over HTTPS.
- The plugins **MCP Adapter** and **Isadora Health Check**, both active.
- Application passwords allowed. Wordfence blocks them by default: **Wordfence > All Options > Disable WordPress application passwords** must be off.
- **Wordfence** active with a recent scan. Without it, vulnerabilities of plugins and themes show as "Not verified".

## Steps

1. An administrator logs in to WordPress, opens **Tools > Health Check** and clicks **Create my key**, then **Copy**.
2. On the same page, click **Connect to Claude**. Claude opens with the name and address of the connector filled in.
3. Choose **API key**, paste the key into that field only, and click **Add**. Then click **Connect** next to the new connector.
4. Back in the chat, call `health_overview`. Say it is connected only when the call works and `site` is the right website. Then offer to run the first health check.

The key can only run health checks and read their reports. It can't log in to WordPress or change content. To revoke it: **Tools > Health Check > See or revoke the keys**.

## If something goes wrong

| Problem | What to do |
|---|---|
| The page says application passwords are not available | It also says why: no HTTPS, Wordfence, or another plugin or the host. |
| 401 | Create a new key and add it again. If it happens again, the server may remove the Authorization header; ask the host. |
| 403 | A firewall may be blocking the request. Ask the host. |
| 404 | Check the site address, and that both plugins are active. |
