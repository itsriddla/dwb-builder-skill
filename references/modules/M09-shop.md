# M09 — Shop, stock & gift cards (DWB standard)

## Data
`products` (name, slug, description, images, active), `product_variants` (product_id, label, price_pence, stock_quantity int check >= 0, weight_grams, sku), `orders` (status pending/paid/shipped/cancelled, totals in pence, shipping address, stripe_session_id unique), `order_items`, `gift_cards` (code unique, initial_pence, balance_pence check >= 0, recipient_email, expires_at), `gift_card_ledger`.

## Build
- Cart in local state; server recomputes everything at checkout.
- Stock: decrement inside the webhook transaction with `update … set stock_quantity = stock_quantity - n where id = $1 and stock_quantity >= n`; if 0 rows, refund that item and email. Low-stock alert email to the owner under a threshold.
- Shipping: Stripe Checkout shipping rates (flat UK, free over threshold), address collection on.
- Owner orders view: mark shipped (+ tracking link) → customer email.
- Gift cards: purchase via Stripe → webhook mints 16-char code, emails recipient. At checkout `apply_gift_card_balance` RPC locks the row, deducts up to the total, writes ledger; Stripe charges the rest. Expiry min 12 months (UK advice).
