# Live API Dashboard

A Python application that combines live weather data, cryptocurrency prices, and tech news into one dashboard.

## Features

- Fetches weather information using Open-Meteo API
- Retrieves cryptocurrency prices from CoinGecko
- Displays top tech news from Hacker News
- Includes retry logic and error handling for API failures
- Supports custom city, coins, and news limits
- Saves dashboard output into JSON files
- Displays data in a clean terminal interface

## Technologies Used

- Python
- requests
- JSON
- argparse
- REST APIs

## APIs Used

- Open-Meteo API
- CoinGecko API
- Hacker News API

## Installation
pip install requests

How to Run: 
python task2_api_integration.py

Example Output
Current weather and forecast
Cryptocurrency prices with market cap and 24-hour changes
Latest top stories from Hacker News
Future Improvements
GUI dashboard using Tkinter or Streamlit
Support for stock market APIs
Export results to CSV or Excel
Add charts and graphs
