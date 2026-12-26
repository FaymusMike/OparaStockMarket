
# 📈 OparaStockFlow
### Stock Market Monitoring, Financial News & Watchlist Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Market%20Dashboard-OparaStockFlow-2563EB?style=for-the-badge" alt="OparaStockFlow" />
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Chart.js-Visualisation-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js" />
  <img src="https://img.shields.io/badge/Deployment-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Netlify" />
</p>

<p align="center">
  <strong>A focused market dashboard for monitoring stock quotes, exploring financial headlines and following selected companies.</strong>
</p>

<p align="center">
  <a href="https://oostockie.netlify.app/"><strong>🚀 Live Demo</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/FaymusMike/OparaStockMarket"><strong>Source Code</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/FaymusMike"><strong>Developer Profile</strong></a>
</p>

---

## 📌 About the Project

OparaStockFlow is a web-based stock market monitoring dashboard developed to bring selected financial market information into one accessible interface.

The application combines stock quote retrieval, market news, ticker search, a watchlist and chart-based visual presentation. It is designed around the everyday information needs of someone who wants to follow selected companies and review market developments without moving between multiple financial websites.

The project was developed as a commissioned software project for a final-year Computer Science student. The source code remains part of my independently retained development work and is being maintained as a project that can be improved and extended.

OparaStockFlow demonstrates practical frontend engineering through third-party API integration, asynchronous data retrieval, fallback handling, dynamic interface rendering and financial dashboard design.

**The application is an informational and demonstration dashboard. It does not execute trades, provide brokerage services or issue personalised investment recommendations.**

## ✨ Key Features

### 1. Stock Market Overview

The dashboard loads a predefined collection of stock symbols and retrieves their available quote information.

The default market cards include:

| Symbol | Company |
|---|---|
| AAPL | Apple |
| TSLA | Tesla |
| MSFT | Microsoft |

The cards present available market information such as:

- Company or ticker identification
- Current quote
- Previous closing price
- Price movement
- Percentage movement
- Visual indication of positive or negative movement

### 2. Multiple Market Data Providers

The application integrates two external financial-data services.

| Provider | Integration purpose |
|---|---|
| [Finnhub](https://finnhub.io/) | Primary stock quote retrieval and general market news |
| [Alpha Vantage](https://www.alphavantage.co/) | Alternative stock quote retrieval when the primary quote request fails |

The quote retrieval process attempts Finnhub first. When that request does not return a successful result, the application attempts Alpha Vantage.

This provider fallback approach demonstrates how a frontend application can handle more than one external data source.

Provider availability, API limits, subscription restrictions and network conditions can affect the results.

### 3. Financial Market News

The market news section retrieves general financial headlines through the Finnhub news endpoint.

Where the live request succeeds, the dashboard processes and displays selected information, including:

- Headline
- Summary
- News source
- Publication time
- Article link
- Available image

If the live news request fails, the application can display predefined demonstration news items.

These fallback items are illustrative content and must not be mistaken for verified live market news.

### 4. Stock Watchlist

The watchlist provides a separate area for monitoring selected ticker symbols.

The current predefined watchlist includes:

- GOOGL
- AMZN
- META
- NFLX
- NVDA

The application also provides an interaction for adding a stock symbol to the watchlist.

The current watchlist is maintained in the running page state. Persistent user accounts and cross-device watchlist synchronisation are not part of the existing implementation.

### 5. Stock Search

Users can enter a stock ticker symbol and request its available quote information.

The search interaction connects the entered symbol to the application's stock-data retrieval process and presents the returned information through the dashboard.

### 6. Market Charts

Chart.js is used to create chart-based visualisations within the stock cards.

**Chart data limitation:** the current chart movement is generated using simulated values. It is an illustrative visual representation, not a retrieved historical price series. It should not be used to analyse actual historical stock performance.

### 7. Automatic Refresh

The application includes scheduled refresh operations for market information and watchlist quotes.

The refresh interval is approximately 60 seconds. Successful updates depend on the availability of the configured providers and their request limits.

### 8. Dashboard Experience

The interface includes:

- Dark dashboard presentation
- Stock search controls
- Market overview cards
- Financial news panel
- Watchlist panel
- Refresh interactions
- Light/dark theme interaction
- Positive and negative movement indicators
- Loading and error feedback

## 🖥️ Application Preview

The screenshots below should be replaced with actual captures from the deployed application.

<!-- Add screenshot: Full OparaStockFlow dashboard -->
<!-- Add screenshot: Stock quote cards -->
<!-- Add screenshot: Financial news panel -->
<!-- Add screenshot: Watchlist and search -->
<!-- Add screenshot: Mobile responsive layout -->

| Screenshot | Recommended focus |
|---|---|
| Dashboard overview | Overall visual hierarchy and market summary |
| Stock quote cards | Price and movement presentation |
| Market news | Financial headline presentation |
| Watchlist | Selected ticker symbols and quote cards |
| Mobile view | Responsive dashboard layout |

## 🔄 How the Application Works

The dashboard follows a straightforward market-information retrieval process.

```mermaid
flowchart TD
    A([Open Dashboard]) --> B[Load Default Stock Symbols]
    B --> C[Request Quote from Finnhub]
    C --> D{Successful Response?}
    D -->|Yes| E[Process Quote Data]
    D -->|No| F[Try Alpha Vantage]
    F --> G{Fallback Successful?}
    G -->|Yes| H[Process Alternative Quote]
    G -->|No| I[Display Unavailable State]
    E --> J[Update Stock Card]
    H --> J
    J --> K[Render Dashboard Chart]
    K --> L[Scheduled Refresh]
    L --> C
```

### Market News Retrieval

```mermaid
flowchart TD
    A([Request Market News]) --> B[Send Finnhub News Request]
    B --> C{Request Successful?}
    C -->|Yes| D[Process Returned Headlines]
    C -->|No| E[Use Demonstration News]
    D --> F[Render News Panel]
    E --> F
    F --> G[User Refreshes News]
    G --> A
```

## 🏗️ Technical Architecture

OparaStockFlow uses a lightweight client-side architecture. The main HTML document contains the interface structure, styling and JavaScript application logic.

```mermaid
flowchart TB
    USER[User]
    UI[OparaStockFlow Dashboard]
    APP[JavaScript Application Logic]
    QUOTE[Stock Quote Retrieval]
    NEWS[Market News Retrieval]
    WATCH[Watchlist and Search]
    CHART[Chart.js]
    FINNHUB[Finnhub API]
    ALPHA[Alpha Vantage API]
    FALLBACK[Demonstration News Data]

    USER --> UI
    UI --> APP
    APP --> QUOTE
    APP --> NEWS
    APP --> WATCH
    APP --> CHART
    QUOTE --> FINNHUB
    QUOTE --> ALPHA
    NEWS --> FINNHUB
    NEWS --> FALLBACK
    QUOTE --> UI
    NEWS --> UI
    WATCH --> QUOTE
```

## 🧰 Technology Stack

| Technology | Application |
|---|---|
| HTML5 | Dashboard structure |
| CSS3 | Dashboard layout, styling and responsive presentation |
| JavaScript ES6+ | Application logic and interactions |
| Fetch API | External market-data requests |
| Chart.js | Market chart visualisation |
| Font Awesome | Interface icons |
| Finnhub API | Stock quotes and financial news |
| Alpha Vantage API | Alternative stock quote provider |
| Netlify | Application deployment |

## 📂 Project Structure

```text
OparaStockMarket/
│
├── index.html
│   ├── Dashboard structure
│   ├── Embedded CSS
│   ├── Market API configuration
│   ├── Stock quote retrieval
│   ├── News retrieval and fallback
│   ├── Watchlist interactions
│   ├── Stock search
│   ├── Chart.js visualisation
│   ├── Theme interaction
│   └── Dashboard initialisation
│
└── README.md
```

The current implementation is intentionally lightweight and contained in a single HTML file.

## ⚙️ Run Locally

### Prerequisites

- A modern web browser
- Git
- A local development server
- Internet access for external API requests

### 1. Clone the repository

```bash
git clone https://github.com/FaymusMike/OparaStockMarket.git
```

### 2. Enter the project directory

```bash
cd OparaStockMarket
```

### 3. Start a local server

Open the project folder in Visual Studio Code and launch `index.html` using Live Server, or use another static development server.

### 4. Configure API credentials

The existing source contains provider credentials in browser-side JavaScript. Browser code is publicly inspectable, so private API credentials must not be placed there.

Before further public development:

1. Rotate or revoke any active credentials already exposed in the repository.
2. Remove exposed credentials from the source code.
3. Remove sensitive values from Git history where applicable.
4. Introduce server-side or serverless API endpoints.
5. Store provider credentials in server-side environment variables.
6. Apply request validation and rate limiting.

The frontend should communicate with a controlled API layer rather than exposing private provider credentials.

## 🔐 Reliability & Data Considerations

OparaStockFlow depends on external financial-data providers. A successful request is not guaranteed at every moment.

Potential limitations include:

- API rate limits
- Provider service interruptions
- Network connectivity
- Symbol availability
- Provider subscription restrictions
- Different response formats between providers

The current chart visualisation is illustrative, and fallback news is demonstration content. Neither should be presented as verified historical market data.

The application is intended for market-information exploration and frontend demonstration, not financial decision automation.

## 🚀 Future Development

The following are planned improvement opportunities, not features currently claimed as complete.

- [ ] Introduce a secure serverless API layer.
- [ ] Move all private API credentials to environment variables.
- [ ] Integrate historical stock-price data for genuine chart plotting.
- [ ] Add chart periods such as daily, weekly and monthly.
- [ ] Add company profile and ticker search suggestions.
- [ ] Add persistent user watchlists.
- [ ] Add watchlist removal and editing.
- [ ] Display quote source and last-updated timestamps.
- [ ] Improve provider failure and rate-limit handling.
- [ ] Add currency and exchange information.
- [ ] Introduce automated tests for quote-data normalisation.
- [ ] Improve accessibility and mobile dashboard interactions.

## 💡 Engineering Highlights

OparaStockFlow demonstrates experience with:

- External financial API integration
- Asynchronous JavaScript
- Fetch-based data retrieval
- Multiple provider fallback logic
- Dynamic dashboard rendering
- Financial information presentation
- Chart.js integration
- Search and watchlist interactions
- Scheduled data refresh
- Responsive interface development

## 📌 Project Status

OparaStockFlow is an independently retained market-monitoring dashboard project developed through a commissioned software engagement.

The current application provides stock quote retrieval, market news, stock search, watchlist interactions and illustrative chart visualisation. It remains open to further development, particularly around secure API handling, persistent user data and genuine historical market charts.

## 🤝 Ownership & Collaboration

The source code is retained by the developer. The project's development context as a commissioned student project does not mean that the source code was transferred or sold as part of the academic deliverable.

This repository is publicly available for professional demonstration and technical review. Public visibility does not automatically grant permission to copy, redistribute, rebrand, modify for commercial deployment or reuse the source code.

For authorised adaptation, further development or collaboration, please contact the developer to discuss permission and contribution arrangements.

Where reuse is authorised, appropriate attribution is appreciated.

## 👨‍💻 Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- **GitHub:** [github.com/FaymusMike](https://github.com/FaymusMike)
- **LinkedIn:** [Michael Adedeji Fayoyiwa](https://www.linkedin.com/in/michael-adedeji-fayoyiwa/)
- **Email:** [fayosmichael@gmail.com](mailto:fayosmichael@gmail.com)

---

<p align="center">
  <strong>OparaStockFlow</strong><br />
  Market information presented through a focused, interactive dashboard.
</p>
