This is my documentation which I wrote for my program. It includes literally how everything works. 

**No LLM was used to write any part of this (maybe except like 1 or 2 lines of code).**
# Table of contents
(yes the table of contents is very small)
- [How?](https://github.com/chimmus/ChimmusCompare/wiki/Documentation#how-does-it-work)
- [Thought Process](https://github.com/chimmus/ChimmusCompare/wiki/Documentation#thought-process)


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

```
    second = symbols[1] if len(symbols) > 1 else None
    if second:
        data2 = fetch_eod_data(second, 7)
        prices2 = data2["data"]
        prices2.reverse()
```
Now we check if there is a second entry in the symbol list, if yes -> we go do the exact same thing as before, except that we just add a 2 next to all the variable names.

```
    plt.clear_terminal() 
    plt.clear_data() # clear plot data
    plt.clear_figure() # clear the plot
    print(json.dumps(prices, indent=4))
    print(json.dumps(prices2, indent=4))
```
So next we use the plotext built in command to clear the terminal. Compared to using the os to clear the terminal, this is more friendly as we don't have to make more if statements depending on the operating system.
We also print out the json responses so we can actually troubleshoot.

```
    dates = []
    closes = []
    opens = []
    highs = []
    lows = []
    for day in prices: # for every day in prices we we add the thing to the list
        dates.append(_format_plotext_date(day["date"]))
        closes.append(day["close"])
        opens.append(day["open"])
        highs.append(day["high"])
        lows.append(day["low"])
```
So now we can start on the lists. We define 5 lists.
Then for every entry in the prices list which we made earlier, we add (append) the date format (this is from an earlier function we made), closing price, opening price, high and low.

```
    if closes:
        growth1 = closes[-1] - closes[0]
    else:
        growth1 = 0
    better1 = 0
    for i in range(1, len(closes)):
        if closes[i] > closes[i - 1]:
            better1 += 1
        elif closes[i] < closes[i - 1]:
            better1 -= 1
```
This is a simple algorithm which calculates the amount of times the price (closing) rose - the price lowering.
Then we calculate the closing price on day 7 against the closing price on day 1.

```
candle_data = { 
        "Open": opens,
        "High": highs,
        "Low": lows,
        "Close": closes,
    }

    plt.candlestick(
        dates,
        data=candle_data,
        colors=["red+", "green+"], 
        label=ouch,
    )
```
We start making a .json var which tells the candle stick what data it will hold.
Then we actually create the candlestick, for simplicity, we made a line break for each argument. Basically it makes a dates axis and refers to the candle_data. Then we get the colours red and green.
And we make a key called ouch which basically helps us differentiate which is which.

```
    if second and "prices2" in locals(): # checks if there is a second symbol
        dates2 = []
        closes2 = []
        opens2 = []
        highs2 = []
        lows2 = []
        for day in prices2: # gets the closes and all that
            dates2.append(_format_plotext_date(day["date"]))
            closes2.append(day["close"])
            opens2.append(day["open"])
            highs2.append(day["high"])
            lows2.append(day["low"])
        
        better2 = 0
        for i in range(1, len(closes2)):
            if closes2[i] > closes2[i - 1]:
                better2 += 1
            elif closes2[i] < closes2[i - 1]:
                better2 -= 1
        if closes2:
            growth2 = closes2[-1] - closes2[0]
        else:
            growth2 = 0
        candle_data2 = {
            "Open": opens2,
            "High": highs2,
            "Low": lows2,
            "Close": closes2,
        }
        plt.candlestick( # adds it to the graph
            dates2,
            data=candle_data2,
            colors=["blue+", "orange+"], # colours for symbol 2
            label=second,
        )

    if second:
        title = f"{ouch} vs {second}"
    else:
        title = ouch
```
For the first part of this we do the exact same thing as before (after we check that there is a second symbol).
However, at the end, we check if there is a second stock symbol, if yes then we name the graph {ouch} vs {second}.

```
plt.title(title)
    plt.xlabel("Date")
    plt.ylabel("Price (USD)")
    plt.show()
    if second:
        if better1 > better2:
            print(f"{ouch}'s price rises more than {second}!")
        elif better2 > better1:
            print(f"{second}'s price rise more than {ouch}!")
        if better1 == better2:
            print(f"rising seems to be the same!")
    if second:
        if growth1 > growth2:
            print(f"{ouch} grew more than {second}!")
        elif growth2 > growth1:
            print(f"{second} grew more than {ouch}!")
        if growth1 == growth2:
            print(f"growth seems to be the same!")
    # eventually we will track the percentage growth to truly track
```
Name the graph and all that boring stuff.
Now we check if there is a second. Then we have an if statement monster which basically tells if there was rise and growth.

## Revised algorithm
```
if second:
        if better1 > better2:
            print(f"{ouch}'s price rises more than {second}!")
            point1 += 1
        elif better2 > better1:
            print(f"{second}'s price rise more than {ouch}!")
            point2 += 1
        if better1 == better2:
            print(f"rising seems to be the same!")
            point2 += 1
            point1 += 1
    if second:
        if growthper > growthper2:
            print(f"{ouch} grew more than {second}!")
            point1 += 1
        elif growthper2 > growthper:
            print(f"{second} grew more than {ouch}!")
            point2 += 1
        if growthper == growthper2:
            print(f"growth seems to be the same!")
            point1 += 1
            point2 += 1
    if second:
        if growth1 > growth2:
            point1 += 1
        if growth1 < growth2:
            point2 += 1
        if growth1 == growth2:
            point1 += 1
            point2 += 1
    if second:
        if growthper < 0:
            print(f"{ouch} lost value by {growthper}%")
        if growthper2 < 0:
            print(f"{second} lost value by {growthper2}%")
    if second:
        if point1 > point2:
            print(f"{ouch} seems to be the better option")
        elif point2 > point1:
            print(f"{second} seems to be better option")
        else:
            print("Both options seem to be good options")

```
Now this is our final thing. Basically it like uses a bunch of if statements and gives 'points' out to the different symbols.
Then the symbol with most marks is recommended.


# Thought process
So after we got the green light to start the project, we decided that matplotlib was not going to cut it in terms of visuals so we read an article on terminal based graphing libraries. We stumbled upon plotext and implemented it. At first we encountered difficulties: the date format was terrible (so we used Copilot to help with that one because I am not reading through assembly code or something to figure out how the library works).

Now we found out about the candle stick graph type. Then we researched on how to make it.
Click [here](https://github.com/piccolomo/plotext/blob/master/readme/special.md) to look at the repo which we learnt a lot from.

Then after that, we made some algorithms to like detect if the price rose or not and whose price is growing (we are in process of calculating in terms of percentage of rise). 
## C.L.I.C.K.
CLICK is an open source python library used for making CLIs (hence the name Command Line Interface Creation Kit). I have tried experimenting with it. However due to my limited knowledge of .toml and time constraints (aka. procrastination), I chose not to use it but rather to split the input into 2 and store them in a list.

## Previous repo
The original request.py when we started was made in a different private repo. I went through a bunch of articles detailing how the git remote command works and how to use it.
We tried to merge the Compare branch with the main branch however it failed so the Compare branch is now the default branch.
New note: I transfered the data back to the private repo and made it public