# Option Pricing Web Application

I built a Flask app that prices European calls and puts on NIFTY 50 and BANKNIFTY using Black–Scholes, binomial and trinomial trees, and Monte Carlo.

Live demo: [OWNER TO FILL]

## Run locally

```bash
git clone https://github.com/Aryan-Choudhari/Option-Pricing-Web-Application.git
cd Option-Pricing-Web-Application
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000`. Choose the index, enter the strike, expiry date, and annual risk-free rate as a percentage. The app returns both call and put prices. I checked the setup with Python 3.12.

## Example output

I called `calculate_option_prices` with spot 100, strike 100, maturity 1 year, an annual risk-free rate of 5%, and annual volatility of 20%. Both trees use 1,000 steps. Monte Carlo uses 50,000 simulations per option type. I set NumPy's seed to 42 before the call.

| Model | Call | Put |
|---|---:|---:|
| Black–Scholes | 10.4506 | 5.5735 |
| Binomial | 10.4486 | 5.5715 |
| Trinomial | 10.4496 | 5.5725 |
| Monte Carlo | 10.4462 | 5.5702 |

```python
import numpy as np
from app import calculate_option_prices

np.random.seed(42)
prices = calculate_option_prices(100, 100, 1, 0.05, 0.20)
```

## How it works

![Option Pricing Web Application](OptionPricing.gif)

The browser submits `underlying`, `strike_price`, `expiry_date`, and `risk_free_rate` to `POST /calculate`. The route requests 90 days of historical closes and uses the latest daily close available from yfinance as the spot input. It annualizes volatility from daily returns and divides calendar days to expiry by 252 to obtain the pricing maturity.

| Function | Role |
|---|---|
| `fetch_historical_data(ticker_symbol, period='252d')` | Fetches a Series of closing prices. The app route passes `'90d'`. |
| `get_spot_price(underlying)` | Returns the most recent close from the one-day history request. |
| `get_sigma(df)` | Estimates annualized historical volatility as the standard deviation of daily simple returns times the square root of 252. |
| `calculate_days_until_expiry(expiry_date)` | Counts calendar days to the date supplied in `YYYY-MM-DD` format. |
| `calculate_option_prices(S, K, T, r, sigma)` | Returns call and put prices, in pairs, for Black–Scholes, binomial, Monte Carlo, and trinomial, in that order. |
| `black_scholes_call(S, K, T, r, sigma)` and `black_scholes_put(S, K, T, r, sigma)` | Evaluate the closed-form equations for European options. |
| `binomial_option_pricing(S, K, T, r, sigma, n)` | Prices both options by backward induction in a two-branch tree. |
| `trinomial_option_pricing(S, K, T, r, dividend_yeild, sigma, trinomial_steps, option_type)` | Prices one option by backward induction in a three-branch tree. The signature shows the parameter name used by the code. |
| `monte_carlo_option_price(S, K, T, r, sigma, option_type, num_simulations)` | Simulates terminal prices and discounts the mean payoff. The app uses 50,000 draws per option type. |

See [app.py](app.py) for the Flask backend, [index.html](templates/index.html) for the form, and [script.js](static/script.js) for request and display handling.

## Limitations

- The models price European options only.
- Volatility is estimated from historical closes. The app has no implied volatility input.
- The app excludes dividends. It sets the dividend yield to zero in the trinomial model.
- yfinance data may be delayed. The spot input is a daily close, so displayed prices are model estimates based on the available data.
- The interface labels historical volatility as trailing 252 days. The route requests 90 days of prices and uses 252 for annualization.

## Contribution and contact

Ayush Aswal contributed the frontend. [GitHub](https://github.com/Ayush583-Aswal)

[aryanchoudhari09@gmail.com](mailto:aryanchoudhari09@gmail.com)
