# Israel import charges calculator

**[Open the calculator](https://muzzybear54.github.io/import-calculator/)**

Estimates what you pay when a parcel from abroad arrives in Israel, and compares three carriers: Israel Post EMS, DHL and
FedEx.

## What it does

- Takes the product price, the shipping price and, if you have it, the billable weight. Prices can be in nine currencies
  (USD, EUR, NIS, JPY, CNY, THB, TWD, HKD, PHP).
- Applies the exemption threshold to the product price alone. When VAT applies, it is charged on product and shipping.
- Adds the fees of each carrier. Fees that apply only in some cases (storage, handling, government certificates) stay off
  until you select them.
- Compares a second shipping quote with the first.
- Fetches exchange rates when the page opens, from [Frankfurter](https://frankfurter.dev/) with a backup source. You can
  override each rate by hand. The last rates stay in the browser, so the page also works offline.
- Estimates the dollar rate that customs uses as the Bank of Israel rate of the previous applicable Friday plus 0.5%.

## Limits

The result is an estimate, not a quote. The customs rate is fixed when the parcel is cleared, and carriers change their
price lists. The page links to the price lists it uses (Israel Post, DHL, FedEx) and to the exchange-rate lookup of the
Israel Tax Authority.

## Run it yourself

The whole app is `index.html`: plain HTML, CSS and JavaScript, no build step and no dependencies. Open the file in a
browser, or serve the folder with any static server.
