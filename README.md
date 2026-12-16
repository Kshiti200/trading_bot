# Binance Futures Testnet CLI

A Python command-line client for submitting individual **testnet** orders. It accepts market and limit orders on either side, checks the inputs and prints the response status. It does not generate trading signals or run a strategy.

## Project structure

| File | Responsibility |
| --- | --- |
| [cli.py](cli.py) | Parse arguments, validate inputs and display the request summary and response |
| [bot/validators.py](bot/validators.py) | Check supported sides, order types, quantity and limit price |
| [bot/client.py](bot/client.py) | Load environment variables and configure the Binance Futures Testnet endpoint |
| [bot/orders.py](bot/orders.py) | Submit the request and set good-till-cancelled time in force for limit orders |
| [bot/logging_config.py](bot/logging_config.py) | Configure separate market, limit and error logs |

## Setup

From the repository root, create a Python 3 virtual environment.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python cli.py --help
```

On Windows PowerShell, use `.venv\Scripts\Activate.ps1` for activation. The help command displays the options without submitting an order.

For testnet requests, set `BINANCE_API_KEY` and `BINANCE_SECRET_KEY` in the environment or a local `.env` file. Use testnet credentials only. Keep credentials, response data and logs private.

## Command format

```text
python cli.py --symbol SYMBOL --side BUY|SELL --type MARKET|LIMIT --quantity QUANTITY [--price PRICE]
```

- **Symbol** is the contract identifier accepted by the testnet.
- **Quantity** must be positive for both order types.
- **Price** is required and must be positive for a limit order. Omit it for a market order.

To check the missing-price error locally, run the following deliberately incomplete command. Validation stops before the client is created.

```sh
python cli.py --symbol BTCUSDT --side BUY --type LIMIT --quantity 0.01
```

A complete, valid command attempts to submit a testnet order. The exchange may still reject it. A successful submission does not guarantee a fill.

## Logging

The logging module writes separate files under `logs/` for market requests, limit requests and API errors. The CLI’s printed reference to a single combined log differs from this configuration. Argument and validation errors can appear directly in the terminal.
