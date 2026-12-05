# Step-by-step guide to automation using Zerodha's API

Python examples for automating trading with Zerodha's Kite Connect API.

## Files
| File | What it does |
|---|---|
| `Chapter 17.ipynb` | Jupyter notebook walkthrough |
| `tick2csv.py` | Streams live ticks and saves them to CSV |
| `tick2candle.py` | Converts live ticks into OHLC candles |
| `tick2candleBuySell.py` | Builds candles and places orders on signals |
| `RELIANCE.rar` | Sample RELIANCE market data (compressed CSV) |
| `TA_Lib-0.4.18-cp37-cp37m-win_amd64.whl` | Pre-built TA-Lib for Windows, Python 3.7 |

## Setup
1. Install Python 3.7+ and `pip install kiteconnect pandas`
2. On Windows: `pip install TA_Lib-0.4.18-cp37-cp37m-win_amd64.whl`
3. Get an API key and secret from the Kite Connect developer console
4. Put your key/access token in the script and run it

## Disclaimer
Educational code only. Test with small quantities. Trading involves risk.

See also: [Zerodha-Selenium-Login](https://github.com/FoxTradingSolutions/Zerodha-Selenium-Login)
