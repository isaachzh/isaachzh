# Hi, I'm Isaac Hen Zhi Heng

I'm an ICT diploma student specialising in **Software Engineering at Asia Pacific University (APU)**. My interest in financial markets led me to build tools that monitor live prices and extract data from charts.

One of my favourite problems came up in Gold Radar. What if the price jumps past a target between updates? I designed the alert to detect the crossing even when the price never lands exactly on the target.

**Seeking a 12-week software engineering internship from 15 March 2027**, especially in fintech, backend development or automation.

[LinkedIn](https://www.linkedin.com/in/isaac-hen-zhi-heng/) · [View all projects](https://github.com/isaachzh?tab=repositories)

## Selected projects

| Preview | What it does |
| --- | --- |
| <a href="https://github.com/isaachzh/gold-radar-local"><img width="245" alt="Gold chart with a zone and breakout levels found by Gold Radar" src="https://raw.githubusercontent.com/isaachzh/gold-radar-local/a2d18c853974e058cd64c8fe9baedd5516bed330/docs/breakout-levels.png"></a> | **[Gold Radar](https://github.com/isaachzh/gold-radar-local)**<br>Monitors live gold prices and sends alerts when prices cross levels drawn on a chart. An experimental algorithm identifies significant price movements. 57 automated tests cover alerts, pattern detection and feed recovery.<br>Python · JavaScript · WebSockets |
| <a href="https://github.com/isaachzh/leadbot"><img width="245" alt="LeadBot dashboard with fictional lead records" src="https://raw.githubusercontent.com/isaachzh/leadbot/6fdf3070718e02f06b31d9065a56481b0dd6fc39/docs/desktop-demo.png"></a> | **[LeadBot](https://github.com/isaachzh/leadbot)**<br>Ranks business leads using a weighted score. The mobile app queues edits offline and syncs them when the desktop is available again.<br>JavaScript · Node.js · SQLite |
| <a href="https://github.com/isaachzh/tradelog"><img width="245" alt="TradeLog OCR result from a historical chart" src="https://raw.githubusercontent.com/isaachzh/tradelog/26bbaf87084e8cf62c624699959ee891012f9f36/docs/ocr-chart-preview.png"></a> | **[TradeLog](https://github.com/isaachzh/tradelog)**<br>Reads dates and times from supported chart screenshots using local OCR. Users can correct the extracted details before saving a journal entry.<br>React · TypeScript · Tesseract.js |
| <a href="https://github.com/isaachzh/QuickNote-local"><img width="245" alt="QuickNote configurable shortcut chooser" src="https://raw.githubusercontent.com/isaachzh/QuickNote-local/fbb5b124a1122f47e8ab6e7a7e73013cbfab13fa/docs/shortcut-setup.png"></a> | **[QuickNote](https://github.com/isaachzh/QuickNote-local)**<br>Opens a floating notebook with a shortcut so you can capture an idea without leaving your work. Notes are encrypted locally and earlier versions can be restored.<br>Electron · React · IndexedDB · Web Crypto |

## Freelance software development

For a private client, I delivered a Python application that processes market data using REST APIs and WebSockets. I evaluated **over 90,000 parameter combinations** against historical gold prices and used Monte Carlo simulations to check how sensitive the results were to changes in the entry rules.

I translated the client’s changing requirements into application workflows, directed AI-assisted development and tested the results.

My programming foundations are Python, Java and SQL.

## Automated checks

GitHub Actions runs tests on pushes and pull requests to main. QuickNote and TradeLog also check production builds.

[LeadBot](https://github.com/isaachzh/leadbot/actions/workflows/verify.yml) · [QuickNote](https://github.com/isaachzh/QuickNote-local/actions/workflows/verify.yml) · [TradeLog](https://github.com/isaachzh/tradelog/actions/workflows/verify.yml) · [Gold Radar](https://github.com/isaachzh/gold-radar-local/actions/workflows/verify.yml)

**Other projects** · [Z-Stocks](https://github.com/isaachzh/z-stocks) · [CRM Local](https://github.com/isaachzh/crm-local) · [Alt SS](https://github.com/isaachzh/alt-ss)
