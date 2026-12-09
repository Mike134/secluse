# Market Recommendations

Stock symbols you've heard about, with their prices since.

- **Download:** [Market Recommendations.secluse-pack](https://secluse.app/packs/Market%20Recommendations/Market%20Recommendations.secluse-pack)
- **Made by:** Secluse
- **Reviewed:** 2026-11-30
- **Rate it:** [discussion](https://github.com/Mike134/secluse/discussions/6)
- **Pack hash (SHA-256):** `f534a3f83ea25720616a4ae57923c2b8f973eaddf64c91ae35ea3906364f7ee4`

## How to use

Keep a list of stock symbols you've been told about, and see how each has done since.

Add a record with the Symbol, where you heard about it (Source) and any Notes. List Date is today. Initial Price is filled in by the first quote, and Last Price by each one after; Change and Percent Change show the difference. Tick Processed when you're done with a symbol, and it's left out of the Not Processed list and of price updates. Issue is ticked when no price comes back for a symbol.

Prices come from Tiingo (tiingo.com), which needs a free account and its API token. Put your token in both scripts, Quote_Single and Quote_Request, where it says insert yours here. Then, on each device that will fetch prices, turn on Settings, Automation, Allow scripts to use the internet on this device. A record's This Quote button fetches its price, and a new record fetches its own. All Quotes, in the bar above the table, fetches the price of every record the view shows that isn't Processed. The scripts arrive turned off: press All Quotes to read Quote_Request and choose Turn on and run, and turn Quote_Single's events on in Settings, Automation, Manage events.

This is a record of prices, not advice to buy or sell.

## What's in it

- **Market Recommendations** (2 records): Symbol, Single Quote, Initial Price, Last Price, Change, Percent Change, Quote Update, List Date, Processed, Issue, Source, Notes
- **Scripts** (they arrive turned off): Quote_Request, Quote_Single

[How to import a pack](../README.md#how-to-import-a-pack)
