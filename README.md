"""
Trump Truth Social Stock Alert Monitor
"""

import requests
import time
import re
import os
from datetime import datetime
from twilio.rest import Client

TWILIO_ACCOUNT_SID  = os.getenv("TWILIO_ACCOUNT_SID",  "")
TWILIO_AUTH_TOKEN   = os.getenv("TWILIO_AUTH_TOKEN",    "")
TWILIO_FROM_NUMBER  = os.getenv("TWILIO_FROM_NUMBER",   "")
YOUR_CELL_NUMBER    = os.getenv("YOUR_CELL_NUMBER",     "")

POLL_INTERVAL_SECS  = 30

WATCHLIST = {
    "AAPL"  : "Apple",
    "NVDA"  : "Nvidia",
    "MSFT"  : "Microsoft",
    "AMZN"  : "Amazon",
    "GOOGL" : "Alphabet/Google",
    "META"  : "Meta",
    "TSLA"  : "Tesla",
    "PL
