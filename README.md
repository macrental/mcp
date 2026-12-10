# MacRental MCP server

Rent a dedicated Mac mini or Mac Studio by the day or month: live stock, prices, order links.

[MacRental](https://macrental.eu/) rents dedicated physical Macs (Mac mini and Mac Studio) for remote use: one Mac per customer, full administrator access over SSH and Screen Sharing, with a setup target of 5 minutes after payment. One Mac is guaranteed within 60 minutes or you get one day free; a linked set is cabled by hand, with a target of 3 hours and no such guarantee. The Macs are hosted in a data centre in Prague, Czech Republic.

This repository documents the hosted MCP server. There is nothing to install: it is a remote server you connect to over a URL.

## Endpoint

```
https://macrental.eu/mcp
```

Streamable HTTP, no sign-in, read-only.

## Tools

| Tool | What it returns |
| --- | --- |
| `list_macs` | Mac mini and Mac Studio models for rent, with memory, storage, prices in EUR per day, week and month, linked sets of Mac Studio M5 Ultra for large local models, SSD add-ons, and live availability. |
| `get_order_link` | Order form link with the machine, length, start, linked set and SSD chosen, and the price in EUR. Whoever opens the link enters an email address and pays in Stripe Checkout. |

Call `list_macs` for the models, prices in EUR and live availability, then `get_order_link` to open the order form with the choice made. The person pays in Stripe Checkout; no account is needed.

## Connect

Any MCP client that supports Streamable HTTP can use the endpoint above. In Claude Code:

```bash
claude mcp add --transport http macrental https://macrental.eu/mcp
```

## Customer server

Customers can connect an assistant to their own rentals:

```
https://macrental.eu/mcp/account
```

OAuth 2.1 sign-in with a code sent to the customer's email. Tools: `list_my_rentals`, `get_extension_payment_link` (a Stripe payment that extends a rental), `request_password_link` (emails the customer a new one-time password link) and `get_order_link`. It never gives out a Mac password.

## Listings

- Official MCP Registry: `eu.macrental/mac-rental` ([server.json](server.json))
- Glama: [![MacRental MCP connector](https://glama.ai/mcp/connectors/eu.macrental/mac-rental/badges/score.svg)](https://glama.ai/mcp/connectors/eu.macrental/mac-rental)
  On the Glama listing you can browse the server's tools, check its quality score and test the server online.

## More for agents

- Live prices, units and availability as JSON: https://macrental.eu/catalog.json
- Briefing for agents: https://macrental.eu/llms.txt
- Contact: hello@macrental.eu

Operated by ANOVIA Finance s.r.o. (Czech Republic). Mac, Mac Studio and Mac mini are trademarks of Apple Inc., registered in the U.S. and other countries. MacRental is an independent service and is not affiliated with, sponsored or endorsed by Apple Inc.
