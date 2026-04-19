# MarketLens

A simple browser-based stock strategy analysis app that combines uploaded chart images and news text to generate trade ideas.

## Features

- Upload a stock chart image for visual context
- Enter company news, earnings notes, or analyst commentary
- Receive sentiment analysis, strategy recommendations, and outcome scenarios
- Clean, gradient-driven UI with minimal assets

## How to use

### Option 1: Run as a local web server (Recommended)
1. Make sure you have Node.js installed
2. Run `npm start` from the project directory
3. Open your browser and go to `http://localhost:3000`
4. Enter the stock symbol and paste the latest news
5. Upload a screenshot or chart image if available
6. Click **Analyze trade setup**

### Option 2: Open directly in browser
1. Open `index.html` directly in your web browser

## Notes

- This prototype uses keyword-based sentiment analysis and heuristics rather than live market data.
- For deeper research, integrate a news API and chart analysis library in the future.
