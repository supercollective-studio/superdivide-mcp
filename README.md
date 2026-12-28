<p align="center"><img src="plugins/superdivide/assets/logo.png" width="88" height="88" alt="SuperDivide"></p>

# SuperDivide MCP

Ask your agent to split a dinner, divide a receipt or settle a group trip. [SuperDivide](https://superdivide.com) returns each person's share and a list of suggested repayments.

**Try it** with “A paid $60 for dinner and B paid $30 for the ride. A, B and C shared both equally. Who owes whom?” Each person's share is $30. C owes A $30, and B is square.

The hosted calculator works without a login. It has no access to your account, saves no expenses and moves no money. Use aliases and amounts. Keep contact information, bank details, credentials and receipt images out of tool calls.

## Connect

Add `https://mcp.superdivide.com/mcp` as a remote **Streamable HTTP** server with no authentication. A browser GET to this endpoint returns 405. Use the [catalog](https://mcp.superdivide.com/) or [server card](https://mcp.superdivide.com/mcp/server-card) to inspect the service.

### Claude Code

For the server and [agent instructions](plugins/superdivide/skills/superdivide/SKILL.md), run these commands in Claude Code.

```text
/plugin marketplace add supercollective-studio/superdivide-mcp
/plugin install superdivide@superdivide
```

To connect directly from a terminal, use the following command.

```sh
claude mcp add --transport http superdivide https://mcp.superdivide.com/mcp
```

### Cursor

Add the server to your `mcpServers` configuration in `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "superdivide": {
      "url": "https://mcp.superdivide.com/mcp"
    }
  }
}
```

### Hermes Agent

See the [Hermes package](hermes/superdivide) for installation from this repository.

## Examples

All three tools return `currency`, `total`, `people` with `paid` and `share`, and `transfers` with `from`, `to` and `amount`. Money uses decimal strings in one currency per call. JPY, KRW and IDR use whole units.

### Split one bill with `split_expense`

A paid $10. A and B shared equally. To split in a ratio, add integer `shares` to each person. For an exact split, set `owed` for everyone and omit `shares`.

```json
{
  "currency": "USD",
  "people": [{"name": "A", "paid": "10.00"}, {"name": "B"}]
}
```

B owes A $5.00. If A pays $10.01 in the same example, A’s share is $5.00 and B owes A $5.01. Keep the returned amounts when rounding leaves a cent to allocate.

### Assign items with `split_receipt`

A and B shared a €12 dish. B also ordered a €4 drink. The €2 tip is divided in proportion to their food and drink totals.

```json
{
  "currency": "EUR",
  "people": [{"name": "A", "paid": "18.00"}, {"name": "B"}],
  "items": [
    {"amount": "12.00", "splitBetween": ["A", "B"]},
    {"amount": "4.00", "splitBetween": ["B"]}
  ],
  "tip": "2.00"
}
```

A's share is €6.75 and B owes A €11.25.

### Combine bills with `settle_group`

Reuse participant labels across bills. Include only the people involved in each bill.

```json
{
  "currency": "USD",
  "expenses": [
    {"people": [{"name": "A", "paid": "60"}, {"name": "B"}, {"name": "C"}]},
    {"people": [{"name": "A"}, {"name": "B", "paid": "30"}, {"name": "C"}]}
  ]
}
```

C owes A $30.00. Each bill is rounded independently. To combine a previously calculated receipt, supply each person's returned share as their exact `owed` amount.

## Limits and support

Up to 50 people, 100 bills or 100 receipt lines per call, subject to a 64 KiB request limit. The service limits traffic to 120 requests per minute per IP at the edge. Follow `Retry-After` on HTTP 429.

[Support](https://superdivide.com/contact) · [Privacy](https://superdivide.com/privacy) · [Terms](https://superdivide.com/terms)

The client package is [MIT licensed](LICENSE). SuperDivide's terms apply to the hosted service. The SuperDivide name and logo belong to their owner.
