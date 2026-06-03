# How does it work?

```
import os # imports operating system so we can do commands via terminal
from typing import Dict, Any
from urllib.parse import urlencode # formats url
import json # for printing json data in a readable way
import plotext as plt # for making charts
import requests # requests library for making requests to api server
from dotenv import load_dotenv # reads .env files
from datetime import datetime
```
We import all the libraries required.
Most of these are preinstalled with python. However, you will need to manually install dotenv and plotext.

```
BASE_URL = "http://api.marketstack.com/v1/eod"
```
This is the base URL. This URL will be built upon for the API request. The URL library will encode it into the correct syntax for an API request.

```
def _get_api_key() -> str: # specifies it will be a string
    load_dotenv() # loads dotenv from library
    key = os.getenv("MARKETSTACK_API_KEY") # gets api key from .env
    return key # returns the key when it is run so can be assigned to variable value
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
def _format_plotext_date(date_string: str) -> str: # we found  this code online. it basically makes it so the date format can work (we programmed this program for windows)
    date_short = date_string[:10]
    try:
        return datetime.strptime(date_short, "%Y-%m-%d").strftime("%d/%m/%Y")
    except ValueError as exc:
        raise ValueError("Date Form should be: %d/%m/%Y") from exc
```
This program was designed for multiple systems, the previous version did not work for Windows 11 so we found this.