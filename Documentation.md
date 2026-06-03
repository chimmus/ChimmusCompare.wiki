# How does it work?

```
import os 
from typing import Dict, Any
from urllib.parse import urlencode
import json
import plotext as plt
import requests 
from dotenv import load_dotenv 
from datetime import datetime
```
We import all the libraries required.
Most of these are preinstalled with python. However, you will need to manually install dotenv and plotext.

```
BASE_URL = "http://api.marketstack.com/v1/eod"
```
This is the base URL. This URL will be built upon for the API request. The URL library will encode it into the correct syntax for an API request.

```
def _get_api_key() -> str: 
    load_dotenv() 
    key = os.getenv("MARKETSTACK_API_KEY") 
    return key 
```
This is a function which grabs the API key from the .env file which is hopefully somewhere in the system. It uses the dotenv library.

```
def fetch_eod_data(symbol: str, limit: int = 30) -> Dict[str, Any]:
    """
    Fetch recent EOD data for the given symbol.
    Returns dict like: {"data": [...], "pagination": {...}}
    Raises RuntimeError with a helpful message on failure.
    """
    params = { # parameters read by urlencode
        "access_key": _get_api_key(),
        "symbols": symbol,
        "limit": limit # request rate limit
    }
    url = f"{BASE_URL}?{urlencode(params)}"

    resp = requests.get(url) # gets the response

    if resp.status_code != 200: # checks if response is valid
        raise RuntimeError(f"HTTP error {resp.status_code}: {resp.text[:200]}")
    woof = json.dumps(resp.json(), indent=4) # we basically made this for like yk testing
    return resp.json() # we return the data, so when this function is called, it can be called as a variable
```
The params .json list includes the information for our API request like the symbol and the limit (how many days will be requested).
The function will has parameters which we can input later when calling it. It checks if the response code is correct and then it will return the response (resp.json).

```
def _format_plotext_date(date_string: str) -> str: 
    date_short = date_string[:10]
    try:
        return datetime.strptime(date_short, "%Y-%m-%d").strftime("%d/%m/%Y")
    except ValueError as exc:
        raise ValueError("Date Form should be: %d/%m/%Y") from exc
```
This program was designed for multiple systems, the previous version did not work for Windows 11 so we found this. It is designed to give back a string to the user. It does something by slicing the date format. It also just gives the date, not the exact time.

```
while True: 
    meoow = input("Enter your stock symbol(s): ").strip()
    symbols = meoow.upper().split() # splitting the symbols up
    if not symbols:
        continue
```
Now this is the start of our loop. The .strip() basically removes the spaces in the front and back of the input so our user doesn't crash the program for a simple mistake. Then we make the symbols upper case for formatting reasons, and also split the symbols in 2.
Now if the symbols are empty, we restart the loop with continue. The symbols var is actually a list!

```
    ouch = symbols[0]
    data = fetch_eod_data(ouch, 7)
    prices = data["data"]
    prices.reverse()
```
Now we get the first entry of the symbols list and assign to ouch.
Call function to get the data for stock symbol ouch for 7 days. The data will be put into the data variable as a .json as the function returns resp.json.
We then make the prices list and get the data part of the json from data (yes I know confusing).
Then we reverse the prices list so its in the order that we want.

