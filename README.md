# YouTube Channel Anomaly Detector

A Python tool that connects to the YouTube Data API v3 to pull channel and video statistics, detects anomalous engagement patterns using Z-score analysis, and generates automated reports.

## What it does
- Connects to YouTube Data API v3 to fetch real channel data
- Pulls the latest 50 videos with views, likes, and comments
- Flags anomalous videos using Z-score statistical method (threshold > 2σ)
- Generates a visual chart highlighting flagged videos
- Exports a full CSV report and written summary

## Why this matters
Sudden unexplained spikes in views, likes, or comments can indicate coordinated inauthentic behaviour, bot activity, or platform manipulation — key signals in Trust & Safety analysis.

## Tools & Libraries
- Python, Pandas, Matplotlib, Seaborn
- Google YouTube Data API v3
- Z-score statistical anomaly detection

## Sample Output
![Anomaly Chart](anomaly_chart.png)

## How to run
1. Clone this repo
2. Install dependencies: `pip install google-api-python-client pandas matplotlib seaborn`
3. Add your YouTube Data API key in Cell 3
4. Run all cells in `youtube_analyst.ipynb`
