# TripMemo: travel photo books in ChatGPT, Claude and other AI apps

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-tripmemoapp-tripmemo-mcp-b2af9b13/badge.svg)](https://www.tensorblock.co/mcp/servers/github-tripmemoapp-tripmemo-mcp-b2af9b13)

<img src="tripmemo-logo.png" width="96" alt="TripMemo logo: a white shell shaped like an open book on a blue sky">

Tell your AI where you went and see TripMemo photo book covers for that trip, with your title and year on them. Choose one and your book opens on tripmemo.app, ready for your photos. There you see every page before you order.

It also answers price and delivery questions for the UK, the US, Canada and Australia.

- **Address:** `https://tripmemo.app/mcp` (Streamable HTTP, no sign-in)
- **Help and setup:** https://tripmemo.app/ai
- **Works with:** ChatGPT, Claude and any app that can add a remote MCP server

![TripMemo in ChatGPT showing Florence photo book covers with FLORENCE 2024 on them](tripmemo-in-chatgpt-florence-photo-book-cover-choices.png)

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `find_covers` | Finds cover designs for a trip from the customer's own words (places, trip type, colours, season). |
| `start_book` | Puts the customer's title and year on the chosen cover and gives the link that opens the book on tripmemo.app. |
| `get_prices` | Photo book prices for the UK, the US, Canada and Australia. |
| `get_delivery_dates` | When a book arrives if ordered today, and when to order to arrive by a date. |

## Privacy

Photos and payment never go through the chat. The server keeps no account data and needs no sign-in. Privacy policy: https://tripmemo.app/privacy. Terms: https://tripmemo.app/terms

## Support

support@tripmemo.app

This repository holds listing details only. The server is run by TripMemo at tripmemo.app.
