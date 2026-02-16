<p align="center">
  <img src="https://img.shields.io/badge/Platform-Apify-00C752?style=for-the-badge&logo=apify&logoColor=white" alt="Apify" />
  <img src="https://img.shields.io/badge/Twitter-X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Twitter/X" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
</p>

<h1 align="center">🐦 Apify Twitter/X Scraper</h1>

<p align="center">
  <strong>A powerful, production-ready Twitter/X data extraction actor built for the Apify platform.</strong><br/>
  Extract tweets, profiles, engagement metrics, media, and more — with intelligent scrolling, date filtering, and login support.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-ISC-blue?style=flat-square" alt="License" />
  <img src="https://img.shields.io/badge/version-1.0.0-green?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/status-Production%20Ready-brightgreen?style=flat-square" alt="Status" />
</p>

---

## 🚀 Overview

**Apify Twitter/X Scraper** is a specialized web scraping actor that runs on the [Apify](https://apify.com) cloud platform. It uses **Playwright** for reliable browser automation, navigating Twitter/X pages, auto-scrolling through infinite timelines, and extracting structured data from tweets, profiles, and search results.

> **Why this scraper?** Unlike API-based solutions limited by Twitter's expensive API tiers, this scraper works directly with the Twitter web interface — giving you access to public data without API key restrictions.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🐦 **Twitter-Specific Extraction** | Purpose-built selectors for tweets, profiles, and search results |
| 📊 **Rich Data Output** | Tweets, usernames, display names, timestamps, engagement metrics (likes, retweets, replies, views), and media URLs |
| 📅 **Date Range Filtering** | Extract tweets from specific time periods with smart `startDate` / `endDate` filtering |
| 🔄 **Infinite Scroll Support** | Automatically scrolls through Twitter's infinite timeline with configurable scroll count and delay |
| 🖼️ **Media Tab Navigation** | Auto-navigates to profile Media tabs for chronologically sorted media tweets |
| 🔐 **Login Support** | Optional Twitter login for accessing restricted content and avoiding rate limits |
| 🌐 **Proxy Support** | Built-in Apify Proxy integration to distribute requests and bypass rate limiting |
| 🧠 **Memory Optimized** | Intelligent DOM cleanup during long scroll sessions to prevent memory leaks |
| ⚡ **High Performance** | Configurable concurrency, aggressive scroll strategies, and smart early-exit logic |
| 🛡️ **Error Resilient** | Graceful error handling with fallback selectors and retry mechanisms |

---

## 📦 Data You Can Extract

### Tweet Data
```json
{
  "url": "https://twitter.com/elonmusk",
  "scrapedAt": "2026-02-16T10:30:00.000Z",
  "text": "The future of AI is incredibly exciting...",
  "username": "elonmusk",
  "displayName": "Elon Musk",
  "timestamp": "2026-02-15T18:45:00.000Z",
  "tweetUrl": "https://twitter.com/elonmusk/status/1234567890",
  "replies": 4200,
  "retweets": 15000,
  "likes": 120000,
  "views": 5000000,
  "media": [
    {
      "type": "image",
      "url": "https://pbs.twimg.com/media/example.jpg"
    }
  ],
  "pageType": "profile"
}
```

### Profile Data
```json
{
  "url": "https://twitter.com/elonmusk",
  "scrapedAt": "2026-02-16T10:30:00.000Z",
  "type": "profile",
  "username": "elonmusk",
  "bio": "Mars & Cars, Chips & Dips",
  "stats": "Following 800 · Followers 175M"
}
```

---

## 🎯 Supported URL Types

| URL Type | Example | Description |
|----------|---------|-------------|
| **Profile** | `https://twitter.com/username` | Scrapes tweets from a user's timeline |
| **Media Tab** | `https://twitter.com/username/media` | Auto-navigated; scrapes media tweets sorted by date |
| **Single Tweet** | `https://twitter.com/user/status/123` | Extracts data from a specific tweet |
| **Search** | `https://twitter.com/search?q=AI` | Scrapes search result tweets |
| **X.com** | `https://x.com/username` | Full support for the new X.com domain |

---

## ⚙️ Input Configuration

### Required Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `startUrls` | `array` | Array of Twitter/X URLs to scrape |

### Optional Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `maxRequestsPerCrawl` | `integer` | `50` | Maximum pages to crawl |
| `maxConcurrency` | `integer` | `50` | Concurrent browser pages |
| `maxTweets` | `integer` | `0` (unlimited) | Maximum tweets to extract |
| `scrollCount` | `integer` | `10` | Number of scroll iterations |
| `scrollDelay` | `integer` | `2000` | Delay between scrolls (ms) |
| `scrapeMediaTab` | `boolean` | `true` | Auto-navigate to Media tab |
| `startDate` | `string` | — | Filter: tweets from this date (`YYYY-MM-DD`) |
| `endDate` | `string` | — | Filter: tweets until this date (`YYYY-MM-DD`) |
| `twitterUsername` | `string` | — | Twitter login username/email |
| `twitterPassword` | `string` | — | Twitter login password |
| `waitForTimeout` | `integer` | `2000` | Wait time for content to load (ms) |
| `proxyConfiguration` | `object` | — | Apify Proxy settings |

---

## 📋 Usage Examples

### Basic Profile Scrape
```json
{
  "startUrls": [{ "url": "https://twitter.com/elonmusk" }],
  "maxRequestsPerCrawl": 20,
  "maxConcurrency": 1,
  "waitForTimeout": 3000
}
```

### Multi-Profile Scrape
```json
{
  "startUrls": [
    { "url": "https://twitter.com/elonmusk" },
    { "url": "https://twitter.com/OpenAI" },
    { "url": "https://x.com/Google" }
  ],
  "maxRequestsPerCrawl": 100,
  "scrollCount": 20
}
```

### Date-Filtered Extraction
```json
{
  "startUrls": [{ "url": "https://twitter.com/elonmusk" }],
  "startDate": "2025-01-01",
  "endDate": "2025-12-31",
  "maxRequestsPerCrawl": 200
}
```

### Search Results
```json
{
  "startUrls": [
    { "url": "https://twitter.com/search?q=artificial%20intelligence" }
  ],
  "maxRequestsPerCrawl": 50,
  "maxConcurrency": 1
}
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  Apify Platform                  │
│  ┌───────────────────────────────────────────┐  │
│  │           Twitter Scraper Actor            │  │
│  │                                           │  │
│  │  ┌─────────┐  ┌──────────┐  ┌─────────┐  │  │
│  │  │  Input   │→ │Playwright│→ │ Extract │  │  │
│  │  │ Parser   │  │ Crawler  │  │  Data   │  │  │
│  │  └─────────┘  └──────────┘  └─────────┘  │  │
│  │       │            │             │        │  │
│  │       ▼            ▼             ▼        │  │
│  │  ┌─────────┐  ┌──────────┐  ┌─────────┐  │  │
│  │  │  Date   │  │  Auto    │  │  Date   │  │  │
│  │  │ Filter  │  │ Scroll   │  │ Filter  │  │  │
│  │  │ Config  │  │ Engine   │  │ Apply   │  │  │
│  │  └─────────┘  └──────────┘  └─────────┘  │  │
│  │                     │                     │  │
│  │                     ▼                     │  │
│  │            ┌────────────────┐             │  │
│  │            │  Apify Dataset │             │  │
│  │            │  (JSON Output) │             │  │
│  │            └────────────────┘             │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
│  ┌──────────┐  ┌───────────┐  ┌─────────────┐  │
│  │  Proxy   │  │  Docker   │  │  Chromium   │  │
│  │  Pool    │  │ Container │  │  Browser    │  │
│  └──────────┘  └───────────┘  └─────────────┘  │
└─────────────────────────────────────────────────┘
```

---

## 🔧 How It Works

1. **Input Parsing** — Reads Twitter URLs and configuration from Apify input
2. **Optional Login** — Authenticates with Twitter if credentials are provided (handles multi-step login flow)
3. **Page Navigation** — Opens each URL in a Playwright-controlled Chromium browser
4. **Media Tab Detection** — Automatically navigates to the Media tab for profile URLs
5. **Infinite Scroll** — Scrolls through Twitter's timeline with configurable depth and smart stopping logic
6. **Data Extraction** — Parses tweet elements using Twitter's `data-testid` selectors with multiple fallbacks
7. **Date Filtering** — Applies start/end date filters to extracted tweets
8. **Deduplication** — Tracks tweet URLs to ensure no duplicate entries
9. **Memory Management** — Periodically removes old DOM elements during long scroll sessions
10. **Output** — Saves structured JSON data to Apify Dataset

---

## 📅 Smart Date Filtering

The scraper features an intelligent date filtering system:

- **Unlimited scrolling** when date filters are active — scrolls until all tweets in range are found
- **Smart exit detection** — stops when scrolled past the target date range
- **Tolerance for gaps** — continues scrolling even if temporary gaps appear in the timeline
- **UTC-based comparison** — consistent timezone handling across all date operations

```
Timeline: ←── Older ─────────────── Newer ──→
                    │                    │
              startDate              endDate
                    │◄── Extracted ──►│
```

---

## 🚀 Deployment

### Deploy to Apify

```bash
# Install Apify CLI
npm install -g apify-cli

# Login to Apify
apify login

# Push actor to Apify
apify push
```

### Run with Docker

```bash
docker build -t twitter-scraper .
docker run -e APIFY_INPUT_JSON='{"startUrls":[{"url":"https://twitter.com/elonmusk"}]}' twitter-scraper
```

### Local Development

```bash
# Install dependencies
npm install
npx playwright install chromium

# Run with test input
APIFY_INPUT_JSON="$(cat test_input.json)" node main.js
```

---

## ⚠️ Important Notes

### Rate Limiting
- Use `maxConcurrency: 1` and `waitForTimeout: 2000-3000` for safe scraping
- Enable **Apify Proxy** to distribute requests across IPs
- Start with small `maxRequestsPerCrawl` values and scale gradually

### Authentication
- Works with **public content** without login
- Login support available for accessing restricted content
- Store credentials securely using **Apify Secrets**

### Domain Support
- Full support for both `twitter.com` and `x.com` domains
- URLs are automatically normalized regardless of domain

---

## 🛠️ Tech Stack

- **Runtime**: Node.js (ES Modules)
- **Browser Automation**: Playwright
- **Crawler Framework**: Crawlee
- **Platform**: Apify
- **Container**: Docker (apify/actor-node-playwright-chrome)

---

## 📄 License

ISC

---

<p align="center">
  Built with ❤️ for the data extraction community<br/>
  <strong>⭐ Star this repo if you find it useful!</strong>
</p>

