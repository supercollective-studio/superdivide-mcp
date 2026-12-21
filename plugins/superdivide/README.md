# SuperDivide for Claude Code and Cursor

Split a shared bill with `split_expense`, assign receipt items with `split_receipt`, or calculate repayments for several bills with `settle_group`.

In Claude Code, install with the following command.

```text
/plugin install superdivide --marketplace supercollective-studio/superdivide-mcp
```

[Install and see examples](../../README.md) · [Agent instructions](skills/superdivide/SKILL.md)

Use `https://mcp.superdivide.com/mcp` over Streamable HTTP without authentication. The tools receive your labels and amounts. Use aliases. They cannot access accounts, save expenses or move money. Use one currency per request, with up to 50 people and 100 bills or receipt lines.

[Support](https://superdivide.com/contact) · [Privacy](https://superdivide.com/privacy) · [Terms](https://superdivide.com/terms)
