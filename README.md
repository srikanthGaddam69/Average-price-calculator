# Average price calculator

A phone-friendly calculator for working out how much of a stock to buy to bring your average price down to a target.

Enter the number of shares, their value, your average price and a target average. It shows:

- the money to spend and the shares to buy
- the price rise needed to break even, before and after buying
- the loss if the price falls further
- a comparison of other targets

## Use it

Open `index.html` in any browser. There is nothing to install.

To put it online, go to **Settings > Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`. On Android, open the page in Chrome and choose **Add to Home screen**.

## Good to know

- Holdings are saved only in your own browser and are never uploaded.
- The starting figures are a made-up example.
- Prices are not live.
- Tax, currency conversion and selling fees are left out.
- It handles ordinary share purchases only, not short positions, margin or CFDs.
- This is arithmetic, not financial advice.

## The formula

With `s` shares at average price `a`, a price now of `p` and a buying fee of `f` (as a fraction), reaching a target average `t` costs:

    spend = (s*a - s*t) / (t/p - 1 - f) * (1 + f)

The target must be between `p * (1 + f)` and `a`.
