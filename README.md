# Price Watch Concierge for E-commerce Sellers — n8n & MCP Starter Template

Live e-commerce price & stock monitor (Shopify JSON, Schema.org JSON-LD, OpenGraph & HTML) with ready-to-import n8n workflow and Apify MCP support.

**Try it live on Apify Store**: [Price Watch Concierge for E-commerce Sellers](https://apify.com/gaussien/concierge-veille-prix-ecommerce-1208)

## 1. Import into n8n (30 seconds)
1. Download `n8n-workflow.json` from this repository.
2. In **n8n**, click **Import from File** and set your `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` environment variables.
3. Enable the schedule to receive automated alerts.

## 2. Use with AI Agents (Claude / Cursor via Apify MCP)
Add Apify MCP Server (`https://mcp.apify.com/`) to your AI client and call this Actor directly in one tool call:
- Actor URL: https://apify.com/gaussien/concierge-veille-prix-ecommerce-1208

## 3. Run via CLI / cURL
```bash
export APIFY_TOKEN='apify_api_...'
bash run_example.sh
```
