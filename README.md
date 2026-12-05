# Sarap Food Shop Project

The working shop project follows this path:

```text
Browser UI → Node.js API → compiled GnuCOBOL checkout
```

This is a demo only. It has no payment processing, customer accounts, or personal data. Inventory is held in the running Node process and resets when the server restarts.

## About This Project

This is a Filipino Food Shop web application built for a university COBOL integration project. It was adapted from a coffee shop classroom template into a 4-item food menu, while keeping the same three-layer architecture: a browser UI, a Node.js API, and a GnuCOBOL backend that performs the actual business logic (order validation and total calculation).

## Start Here

You do not need to install Visual Studio, Node.js, or COBOL on your computer. Work in GitHub Codespaces in your browser.

**Do these steps in order:**

1. Open this repository.
2. Click **Code → Codespaces → Create codespace on main** (or open an existing codespace).
3. Wait for setup to finish. It installs Node.js and GnuCOBOL and compiles the COBOL program automatically.
4. In the Codespaces terminal, type `npm start` and press Enter.
5. Open port `4173` when Codespaces offers it, or select port `4173` in the **Ports** tab.

## If You Edit COBOL

After changing `backend/shop.cbl`, rebuild it before testing:

```sh
npm run build:cobol
```

Then restart the app with `npm start`. Check `GET /api/status` to confirm that the compiled COBOL program is connected. If `cobc` is missing, use **Codespaces: Rebuild Container** from the Command Palette.

## Project Structure

1. **UI:** `index.html`, `styles.css`, and `app.js`. The browser loads products from the API, keeps basket changes local, and submits the basket only when Checkout is selected.
2. **API:** `server.js`. The Node server binds to `0.0.0.0:4173`, serves the UI, validates the request shape, and passes the current catalog, stock, and quantities to the COBOL executable. It updates stock only after a valid COBOL result.
3. **COBOL:** `backend/shop.cbl`. It validates order quantities against stock, rejects an oversell, calculates remaining stock and total cents, and writes a machine-readable result for the API. Rebuild with `npm run build:cobol`.

## Menu

| Product | Price | Starting stock |
| --- | ---: | ---: |
| Sisig | ₱180.00 | 15 |
| Fried Chicken | ₱150.00 | 20 |
| Fries | ₱80.00 | 25 |
| Ice Cream | ₱60.00 | 30 |

Adding an item changes only the basket. Stock changes after a successful checkout response.

## API Contract

- `GET /api/status` runs the compiled COBOL health check. A connected response is `{"api":"connected","cobolConnected":true}`. If the executable is missing or fails, the API reports an error and build instructions; it never replaces COBOL calculations with JavaScript.
- `GET /api/products` returns `{ "products": [{ "id", "name", "priceCents", "stock" }] }`.
- `POST /api/checkout` accepts `{ "items": [{ "id": "sisig", "quantity": 2 }] }`.
- `POST /api/reset` restores the starting stock for all products and returns the refreshed product list.
- A successful order returns receipt `items` with quantities and line totals, updated `products`, and `totalCents`.
- Invalid requests return `400`; stock conflicts return `409`; an unavailable COBOL executable returns `503`. Failed orders do not update stock.

The API and COBOL program exchange one fixed-width input record per catalog product. Each record contains a signed six-digit quantity, eight-digit unit price in cents, and six-digit stock. COBOL returns either an error or the four remaining-stock values and total cents.

## Project Map

- **UI:** `index.html`, `styles.css`, and `app.js`
- **API:** `server.js`
- **COBOL checkout:** `backend/shop.cbl`
- **Codespaces setup:** `.devcontainer/`

## Credits

Adapted from the "Corner Shop" COBOL classroom template, originally created for a GitHub Codespaces + GnuCOBOL lesson.