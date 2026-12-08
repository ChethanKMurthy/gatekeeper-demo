# gatekeeper-demo

A small order-pricing service (`shopcart`) used to demonstrate
[Gatekeeper](https://github.com/ChethanKMurthy/gatekeeper) pull-request reviews.

Five branches are prepared as pull requests:

| Branch | Kind | What changed |
|---|---|---|
| `bug/bulk-discount-off-by-one` | bug | the bulk discount now starts one unit late |
| `bug/drop-currency-param` | bug | `format_price` loses `currency`; `receipt()` still passes it |
| `bug/customer-search` | bug | a new search query is built with an f-string (SQL injection) |
| `refactor/rename-round-helper` | refactor | `_round_cents` renamed, every caller updated |
| `refactor/extract-discount` | refactor | bulk discount moved into a helper, same behaviour |

The review workflow is in `.github/workflows/gatekeeper-review.yml` and needs the
`ANTHROPIC_API_KEY` repository secret.

```bash
PYTHONPATH=src python -m pytest
```
