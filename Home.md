This repo holds my ASX related scripts and tools.

**Current contents:**
* avh.py
    * Python script to pull ASX price data for AVH from a 3rd party json API, compare the most recent daily low price against my buy-in price, and if found send me a message on Pushover that it's time to consider buying back in
    * Set up to run on weekdays via cronjob
    * Includes a heartbeat message via Pushover, once a week on Mondays
    * To do:
        * Buy-in price is currently hard coded.  Do something smart with this - dynamoDB or something
        * Uses jripper app on Pushover.  Create a specific Pushover app for this - needs some thought about how to manage these dynamically or at least better than hard coded

**Configuration**
0 9 * * 1,2,3,4,5 python /projects/asx/avh.py

**To do:**
* There are other tickers I want to watch (RSG, VDHG, VTS, VGS) - update the script to let it take ticker query input from dynamoDB and iterate through them