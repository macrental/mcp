# MacRental MCP server

Check prices and availability for a dedicated Mac mini or Mac Studio in Prague, then share a prefilled order link. The customer reviews the rental, enters an email address and pays in Stripe Checkout. Looking up an offer never reserves a Mac.

## Connect

Connect any MCP client that supports Streamable HTTP to `https://macrental.eu/mcp`. The [public server](https://macrental.eu/.well-known/mcp.json) is read-only and requires no sign-in. Version **1.1.1** checks the full rental period and can return a separate link for a later start.

In Claude Code, run this command.

```bash
claude mcp add --transport http macrental https://macrental.eu/mcp
```

This repository contains the guide and [registry manifest](server.json) for the hosted service. There is nothing to install locally.

## Get an order link

1. Call `list_macs` for current daily, weekly and monthly prices in EUR before VAT, even if a directory shows only a monthly rate. Use the customer's requirements to choose a model, linked set or SSD option. `availabilityByDuration` and `orderUrlsByDuration` cover common rental lengths.
2. Call `get_order_link` with that configuration and the requested period. For example, these arguments check five days on a Mac mini M6 with 24 GB of memory and request a Czech order form.

```json
{
  "machine": "mini-m6-24",
  "mode": "dates",
  "days": 5,
  "lang": "cs"
}
```

Read `priceEur`, `coveredDays`, `checkedAt` and `nextAction` together. If a seven-day block costs less than five individual days, the price covers seven days and the server checks availability for all seven. Prices exclude VAT. The order form rechecks the price and availability at checkout.

| `nextAction` | What to do |
| --- | --- |
| `share_order_link` | The requested period was available at `checkedAt`. Share `url` unchanged, including the query parameters and `#reserve`. |
| `offer_later_start` | Show `nextAvailable.start` in the customer's time zone. Share `nextAvailable.url` only if they accept the later start for the same configuration. |
| `retry` | A checkout is holding capacity. Check again in a few minutes. |
| `no_start` | No suitable start was found in the booking window. Ask whether the customer wants to change the request. |
| `check_availability` | The server could not verify availability. Share `availabilityUrl` for a manual check. |

### Dates and options

- Use `mode: "dates"` for a one-time rental of 1 to 365 days. Linked sets start at 7 days. For a recurring plan, use `mode: "monthly"` and omit `days`. The price is then per month until cancelled.
- Omit `start` to check availability now. For a scheduled start, send a future ISO 8601 timestamp to the minute, up to 180 days ahead. Include `Z` or a UTC offset. Times without an offset use Europe/Prague. MCP treats past starts as immediate requests. The HTTP quote endpoint rejects past starts.
- Use `units` for a linked set size from `linkedSets`. For one Mac, an optional `storage` ID comes from `storageAddOns`. Use `lang` to choose the form language. Keep personal details out of quote requests.

## Without an MCP client

Read the [JSON catalog](https://macrental.eu/catalog.json) and [request the same five-day quote](https://macrental.eu/quote.json?machine=mini-m6-24&mode=dates&days=5&lang=cs). The HTTP response uses the same `nextAction` values. For a browser view, see [live availability by rental length](https://macrental.eu/availability).

## Customer server

Customers can connect to `https://macrental.eu/mcp/account` and sign in with OAuth 2.1 using an email code. This endpoint provides `list_my_rentals`, `get_extension_payment_link`, `request_password_link` and `get_order_link`. Password links go to the customer's email. The server never returns a Mac password.

## About MacRental

[MacRental](https://macrental.eu/) provides dedicated physical Macs with full administrator access over SSH and Screen Sharing. For one Mac, the setup target is 5 minutes and the guarantee is 60 minutes or one day free. A linked set is cabled by hand with a target of 3 hours and no such guarantee.

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/eu.macrental%2Fmac-rental/versions/latest) · `eu.macrental/mac-rental`
- [![MacRental MCP connector](https://glama.ai/mcp/connectors/eu.macrental/mac-rental/badges/score.svg)](https://glama.ai/mcp/connectors/eu.macrental/mac-rental) [Browse tools and test the server on Glama](https://glama.ai/mcp/connectors/eu.macrental/mac-rental)
- [Briefing for agents](https://macrental.eu/llms.txt) · [Contact MacRental](mailto:hello@macrental.eu)

Operated by Open world technologies s.r.o. (Czech Republic). Mac, Mac Studio and Mac mini are trademarks of Apple Inc., registered in the U.S. and other countries. MacRental is an independent service and is not affiliated with, sponsored or endorsed by Apple Inc.
