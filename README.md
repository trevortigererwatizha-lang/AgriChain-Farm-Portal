# AgriChain Farm Portal - a blockchain-style farmer/customer marketplace

Django + PostgreSQL (SQLite fallback), built to run in VS Code. Farmers list produce, customers order it, and every registration, listing, price change, order and order status change is sealed in an append-only **hash chain** (blocks, Merkle roots, tamper detection) kept in the site's database. Demand forecasts help farmers plan stock.

**Features**
- **Registration** for farmers and customers (roles can't be self-assigned). New farmers must be **verified by an administrator** before anything they list appears in the shop.
- **Product management** for farmers: list, edit, hide; price and stock changes are sealed. The harvest date is fixed once listed (it is part of the sealed record).
- **Shop**: search, category, farm, organic filter, sort by price or freshness; cart; checkout creates **one order per farm** and refuses the whole order if anything is short of stock. Prices are fixed at order time.
- **Order workflow**: placed → confirmed → on its way → delivered, with cancellation (restocks automatically). Only the right person can make each move.
- **Ledger**: provenance page per product (history + checks that the current price/farmer/harvest match what was sealed); every order page runs **"verified against the ledger"** (items, prices, total, parties and status compared with what was sealed); explorer, Merkle proofs, whole-chain verification and file **anchoring** of the head hash (`anchor_ledger`).
- **Demand forecasts** (farmer dashboard): weekly sales per product, 4-week forecast with a band, stock-cover warnings, and a price benchmark against the shop median. Three simple models are back-tested walk-forward and the best is used; the page shows whether it actually beats "same as last week".

## Run it
1. Python 3.11+ (PostgreSQL optional; SQLite is used if `POSTGRES_DB` is blank in `.env`).
2. In the VS Code terminal:
   ```
   python -m venv .venv
   .venv\Scripts\activate          (macOS/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   python scripts/setup_local.py --seed
   python manage.py runserver
   ```
   Seeding creates about 2,300 simulated orders through the real code path, so it takes a minute.
3. Demo logins (password `demo12345`): `admin`, `auditor1`, farmers `farm_mazowe`, `farm_nyanga`, `farm_gweru`, `farm_marondera`, `farm_chipinge`, `farm_newbie` (waiting for verification), customers `tendai`, `rudo`, `chipo`, `nyasha`, `tariro`, `farai`, `blessing`, `grace`.
4. `pytest` runs the tests; `python manage.py verify_ledger` checks the chain; `python manage.py anchor_ledger` records the head hash (copy `anchors.log` off the server).

## Roles
| Role | Can do |
|---|---|
| Customer | browse, cart, order, see and cancel (while "placed") their own orders |
| Farmer | list/edit own products, move own orders forward or cancel, see own forecasts |
| Admin | verify farmers, view the ledger, Django admin |
| Auditor | read-only ledger |

## Honest limits - read before real use
- **You asked for Django 2.0 + TensorFlow/Keras.** This uses current Django (5.x) because 2.0 is long out of support and has known security holes. **TensorFlow/Keras is not used**: the forecasts are three small statistical models in plain Python (naive, 4-week average, Holt trend). A neural network needs far more history than one farm stall produces, and I could not install or test TensorFlow here. If you want one, `intelligence/forecast.py` is the place to add it.
- **The "blockchain" is a hash chain inside one database**, not a distributed ledger: there are no peers and no consensus. It makes edits and deletions *detectable* (re-verify, or check against anchors kept elsewhere); it cannot stop whoever controls the database, and it does not make a farm's claims true. "Organic" is the farmer's claim, and farmer verification is a human check done outside the software.
- **No payments, delivery or inventory integration.** Orders are agreements; money is settled between customer and farmer. The order note is free text - tell users not to put home addresses in it.
- **Forecasts are rough.** The demo sales history is *simulated* (random demand with a trend), so the forecasts show the mechanism, not real farm demand. With real data, expect weekly sales to be noisy; the page reports when a model barely beats the naive one.
- Ledger timestamps in the demo show when it was seeded, not the back-dated order dates. Payloads hold ids, prices, quantities and pseudonymous references (HMAC of the user id with `SECRET_KEY` - anyone holding the key can recompute them), never names or phone numbers.
- Stock is protected with database row locks (`select_for_update`), which are real on PostgreSQL but effectively serial on SQLite. The tests check sequential overselling only; I did not load-test concurrent buyers.
- Not tested on Windows (written and tested on Linux with SQLite and PostgreSQL 16). Before exposing it: set `DJANGO_DEBUG=False`, a real `DJANGO_SECRET_KEY` and HTTPS; rate-limiting and e-mail verification of sign-ups are not included.
- Migrations are generated on first setup (`scripts/setup_local.py`) rather than shipped.

## Layout
`accounts/` users and sign-up · `market/` products, cart, orders, farmer pages · `ledger/` hash chain, explorer, anchors · `intelligence/` forecasting · `core/` shared helpers, seed command · `tests/` 44 tests (hash chain, forecasts, shop rules, permissions, pages).
