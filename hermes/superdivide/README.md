# SuperDivide for Hermes Agent

Use [SuperDivide](https://superdivide.com) to split one bill with `split_expense`, assign line items with `split_receipt`, or calculate suggested repayments across bills with `settle_group`.

## Before installing

Hermes Agent 1.0.8 reads this package's untrusted server setting. The plugin sends labels and amounts directly to `https://mcp.superdivide.com/mcp` over Streamable HTTP. It requires no login, token or local bridge. Use aliases and leave out personal or payment details.

The tools have no access to accounts and cannot save expenses or move money. Use one currency, up to 50 people and at most 100 expenses or receipt lines per request.

## Install from GitHub

```sh
hermes plugins install supercollective-studio/superdivide-mcp/hermes/superdivide
hermes plugins enable superdivide
```

Try “A paid ₹900 for dinner for A, B and C. Split it evenly.” B and C each owe A ₹300.

[Support](https://superdivide.com/contact) · [Privacy](https://superdivide.com/privacy) · [Terms](https://superdivide.com/terms)
