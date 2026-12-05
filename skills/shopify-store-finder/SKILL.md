---
name: shopify-store-finder
description: Find Shopify stores by niche, country, currency, catalogue size and price range, then check or monitor their products, prices and stock. Use for "find Shopify stores selling X in Australia", B2B prospect lists of ecommerce brands, or competitor price and stock tracking.
---

# Shopify store finder and price monitor

Uses `wisekit/store-qualifier` and `wisekit/product-price-monitor` through the Apify MCP server.

## Connect (once)
`https://mcp.apify.com/?tools=wisekit/store-qualifier,wisekit/product-price-monitor` (Claude Code: `claude mcp add --transport http apify "<that URL>"`). The user signs in to Apify. Billing: $0.004 per matching store returned; for the monitor, $0.0005 per product plus $0.002 per store read. Stores that don't match or can't be read are free.

## Find stores
Call `wisekit--store-qualifier` with:
```json
{"searchDirectory": true, "keywords": ["candles"], "countries": ["AU"], "minProducts": 20, "maxResults": 25}
```
Each store is read live and returns home country, currency, product count, median price, own label vs reseller and sample products. Run again with the same filters to get the next stores.

## Watch prices and stock
Call `wisekit--product-price-monitor` with `{"storeUrls": ["store.com"], "monitorName": "rivals"}`. Later runs with the same `monitorName` flag price and stock changes.

## Limits
Public storefront data only. If a store asks not to be read, it is excluded.
