# 🕵️ Spy AI — Technology Detector

Detect which marketing & analytics platforms are running on any website. Similar to BuiltWith or Wappalyzer, but self-hosted and fully extensible.

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Install the headless browser (one-time)
npm run install-browser

# 3. Start the server
npm start
```

Then open **http://localhost:3000** in your browser.

---

## Detected Platforms

| Platform | Category |
|---|---|
| Insider | Marketing Automation & Personalization |
| Segmentify | Personalization & Recommendation |
| Salesforce Marketing Cloud | Marketing Automation |
| Braze | Customer Engagement |
| Klaviyo | Email & SMS Marketing |
| Emarsys | Marketing Automation |
| Adobe Experience Cloud | Marketing & Analytics Suite |
| MoEngage | Customer Engagement |
| CleverTap | Customer Engagement |
| Bloomreach | Personalization & Commerce |
| Mixpanel | Product Analytics |
| Amplitude | Product Analytics |
| Segment | Customer Data Platform |
| HubSpot | CRM & Marketing |
| Intercom | Customer Messaging |
| Drift | Live Chat & Chatbot |
| Tawk.to | Live Chat & Chatbot |
| Crisp | Live Chat & Chatbot |
| LiveChat | Live Chat & Chatbot |
| Zendesk Chat | Live Chat & Chatbot |
| Freshchat | Live Chat & Chatbot |
| Tidio | Live Chat & Chatbot |
| Zoho SalesIQ | Live Chat & Chatbot |
| Olark | Live Chat & Chatbot |
| LivePerson | Live Chat & Chatbot |
| Jetlink | Live Chat & Chatbot |
| Alotech | Live Chat & Chatbot |
| Cbot | Live Chat & Chatbot |
| Insider One (MindBehind) | Live Chat & Chatbot |

---

## Adding a New Platform

Edit **`config/fingerprints.json`** and add a new entry. No code changes needed.

```json
{
  "id": "my_platform",
  "name": "My Platform",
  "category": "Analytics",
  "icon": "https://myplatform.com/favicon.ico",
  "color": "#FF5733",
  "detectionRules": {
    "scriptPatterns": ["myplatform\\.com", "mp-sdk\\.js"],
    "jsVariables":    ["MyPlatform", "window._mp"],
    "cookieNames":    ["mp_session", "mp_user"],
    "domSelectors":   ["[id*='myplatform']", "[data-mp]"],
    "networkHosts":   ["myplatform.com", "cdn.myplatform.com"]
  }
}
```

### Detection Rules Reference

| Field | What it matches |
|---|---|
| `scriptPatterns` | Regex patterns matched against `<script src>` attributes and raw HTML |
| `jsVariables` | Global JS variables checked in `window` (dot notation supported) |
| `cookieNames` | Cookie names (prefix matching supported, e.g. `AMCV_` matches `AMCV_abc123`) |
| `domSelectors` | CSS selectors checked with `document.querySelector` |
| `networkHosts` | Hostnames intercepted from all network requests |

### Generic Chatbot Fallback (`Heuristic` method)

After the fingerprint pass, if **no** known chat/chatbot platform was identified (nothing in the `Live Chat & Chatbot` or `Customer Messaging` categories), the detector runs a conservative, vendor-neutral DOM scan for generic live-chat/chatbot widget signatures (chat-specific `iframe` titles and dar class/id tokens like `chat-widget`, `livechat`, `chatbot`). If it matches, a synthetic detection is reported:

```
name: "Chatbot (vendor unknown)"   category: "Live Chat & Chatbot"   detectedBy: "Heuristic"
```

This answers "is there a chatbot?" even when the vendor can't be named. It is intentionally narrow to limit false positives, so an unusual/obfuscated widget can still be missed.

### Feature-Level Detection (optional `features` field)

A fingerprint may declare a top-level `features` map (sibling of `detectionRules`) to identify **which product of a detected platform** is active on the page — e.g. that Segmentify powers the site's search:

```json
"features": {
  "Site Search (Searchbox)": ["[class*='sgm-searchbox']"],
  "Product Recommendations (Showcase)": ["[class*='segmentify-showcase']"]
}
```

Each key is a product/feature name; the value is a list of CSS selectors. Features are only checked when the platform itself was detected, and **every declared feature is always reported — detected or explicitly `detected: false`** — so a missing product is a clear answer, never a silent omission.

Limitation: selectors run against the DOM as it exists after page load. Widgets that mount only on user interaction (e.g. a search dialog opened by click) may report `detected: false` even though the product is installed.

---

## Environment Variables

Copy `.env.example` to `.env` to customize:

```
PORT=3000
HEADLESS=true
CRAWL_TIMEOUT_MS=30000
```

---

## Project Structure

```
spy-ai/
├── backend/
│   ├── server.js      # Express server & /analyze endpoint
│   └── detector.js    # Headless browser detection engine
├── config/
│   └── fingerprints.json  # Platform detection rules (the only file you need to edit)
├── frontend/
│   └── index.html     # Single-file UI
└── package.json
```
