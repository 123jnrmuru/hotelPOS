# Hotel POS

A till for a hotel that sells **Osubuko soup**: a plate of soup with a big piece of chicken and beef.

| Dish | Price |
|---|---|
| Osubuko soup | KES 350 |
| Osubuko full plate: soup with ugali or chapati and kienyeji greens | KES 400 |

Prices and dishes can be changed in the **Menu** tab.

## What it does

- **Till:** tap a dish to add it. The full plate asks for ugali or chapati. Choose dine-in (with table number) or takeaway.
- **Payment:** cash (works out the change) or M-Pesa (records the 10-character confirmation code).
- **Kitchen:** paid orders show as tickets, oldest first, amber after 10 minutes and red after 20. Tap **Served** to clear one.
- **Sales:** net sales, plates sold, cash and M-Pesa totals, ugali vs chapati, and every receipt for any day.
- **Voids:** a receipt is never deleted or edited. Voiding needs a reason and adds a reversing receipt.

## Running it

It is a single file, `index.html`, with no build step.

- **Inside claude.ai** (the published artifact), sales are stored online and shared live between every device that opens the till.
- **Anywhere else** (open the file, or host it on GitHub Pages), sales are saved in that browser's local storage only. Tabs on the same device stay in sync, but a phone and a tablet do not share orders. Clearing the browser's site data erases the sales, so use one device as the till.

## Not done yet

- M-Pesa payments are not confirmed with Safaricom. The cashier types the code from the customer's SMS. STK push and automatic confirmation need a backend with a Daraja shortcode.
- No printing. The receipt shows on screen and its text can be copied.
