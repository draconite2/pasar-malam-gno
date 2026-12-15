# Pasar Malam

An on-chain night market (pasar malam) realm for [Gno.land](https://gno.land),
built for the Gnome Tavern hackathon.

Street-food vendors open a stall, publish a menu with prices, and take orders
into a public queue. Customers place orders, vendors mark them served, and
customers rate the stall with stars after being served. Stalls, menus, the
order queue, and reputation all live in realm state and render as a browsable
page in gnoweb — no separate frontend needed.

No payments move through the realm: prices are quoted in GNOT for display and
settlement happens off-chain at the stall, exactly like a real night market.

## How it works

| Function | Who | What |
|---|---|---|
| `OpenStall(name)` | anyone | Register a stall, returns its ID |
| `AddDish(stallID, dish, priceUgnot)` | stall owner | Add a menu item (price quoted in ugnot) |
| `SetOpen(stallID, open)` | stall owner | Open/close the stall for orders |
| `PlaceOrder(stallID, dish, qty)` | customer | Queue an order, returns ticket (order) ID |
| `ServeOrder(orderID)` | stall owner | Mark an order served |
| `RateStall(orderID, stars)` | customer | Rate 1–5 stars after being served, once per order |
| `StallCount()` / `OrderCount()` / `QueueLength(stallID)` | anyone | Read-only stats |
| `Render(path)` | gnoweb | Market square at ``, one stall at `stall/<id>` |

Design notes:

- **Identity:** every mutating call must come directly from a user account
  (`cur.Previous().IsUserCall()`), so no intermediary realm can open stalls,
  place orders, or rate on someone else's behalf.
- **Reputation is earned:** a rating requires a served order and each order
  rates once, so stars track real completed orders, not drive-by votes.
- **Render-safe input:** names/dishes are length-bounded and reject Markdown
  control characters, so user text prints safely in gnoweb.

## Deploy

```sh
# key
gnokey add nomeclature
# testnet tokens: https://faucet.gno.land (Onyx Faucet, chain onyx-1)

gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-g1-addr>/pasarmalam" \
  -pkgdir ./pasarmalam \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  nomeclature
```

Then open the realm in gnoweb, use the Actions tab to open a stall, add
dishes, place and serve an order, and rate it.

## Test

```sh
gno test ./pasarmalam/...
```

`pasarmalam_test.gno` walks the full flow: open stall → menu → stranger
rejected → order → rate-before-served rejected → serve → 5-star rating →
double rating rejected.

## License

MIT
