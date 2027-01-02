# Track Shopify competitor prices and get Slack alerts in n8n

This n8n workflow checks the Shopify stores you list every morning and posts one Slack message with only what changed: prices, new products, and items that sold out or came back. When nothing changed, it stays quiet.

## Set up

1. In n8n, open **Workflows**, choose **Import from File**, and select `workflow.json`.
2. In **Get products from Shopify stores**, add a Bearer Auth credential with your Apify API token.
3. In **Send changes to Slack**, connect your Slack account and invite the app to your channel.
4. In **Settings**, enter your stores, the product limit per store, the smallest price change to report, and the channel name.
5. Run it once by hand. The first run saves the starting prices and sends no message.
6. Publish the workflow.

The workflow creates its data table on the first run. Tested on n8n 2.50.20.

## Cost and limits

- The product data comes from the [Shopify Products Scraper](https://apify.com/trovevault/shopify-products-scraper) on Apify, which charges per product. Start with a low product limit.
- It works with public Shopify stores only.
- The Apify request must finish within 5 minutes, so split long store lists.
- It compares the lowest variant price of each product, and skips the comparison when the currency changed.

**Video:** [How to Scrape Shopify Stores and Compare Prices (8 Stores, 3 Mistakes)](https://www.youtube.com/watch?v=6MhgHqzf83Y)
