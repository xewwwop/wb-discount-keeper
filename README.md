# Wildberries Discount Keeper

> **Portfolio project.** Structure and interface only. Full implementation is available as a custom order.

Automation for Wildberries sellers: keeps target product prices (after seller discount) and restores them when the marketplace changes discounts without notice.

---

## What it does

- On startup: fetches all your products via WB API and saves current **discounted prices** as targets.
- Every 5 minutes: checks current prices.
- If WB changed a price → calculates the needed discount and restores the target price automatically.
- All actions are logged to a file.

**Result:** Your intended prices stay in place; WB cannot "silently" change your discounts.

---

## Tech stack

- **Python 3.8+**
- **requests** — WB API calls
- **Wildberries API** — [Prices and discounts](https://openapi.wb.ru/prices/) (seller cabinet)

---

## Project structure

```
wb-discount-keeper/
├── wb_discount_keeper.py
├── requirements.txt
├── config.example.py
├── screenshots/
└── README.md
```

---

## Screenshot

![How it works](screenshots/howwork.jpg)

---

## How the full version works

1. **Initialization** — GET `/api/v2/list/goods/filter` with pagination → save each product's `discountedPrice` as target.
2. **Loop** — Every 5 min: fetch current prices, compare with targets.
3. **Restore** — If `discountedPrice` changed: compute required discount from `price` and target, POST `/api/v2/upload/task` to set it.

Full logic (error handling, logging, batch restore) is implemented in the delivered project.

---

## Custom order

This repository shows **structure and approach** only. A complete, ready-to-run version with your WB token and instructions is delivered as a **paid custom project**.

- **Telegram:** [@Xewwwop](https://t.me/Xewwwop)
- **Kwork:** [kwork.ru/user/xewop](https://kwork.ru/user/xewop)
- **Fiverr:** [@xewopdev](https://www.fiverr.com/xewopdev)

---

## License

MIT. Use the structure and ideas; full implementation is provided under a custom order.
