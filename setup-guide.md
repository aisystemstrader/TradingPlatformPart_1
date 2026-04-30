# AI Systems Trader — Setup Guide

## Claude Desktop + Alpaca MCP Stock Analyser

### Complete Beginner Setup — YouTube Demo Version

---

## WHAT YOU ARE BUILDING

By the end of this guide you will be able to type the name of any stock or crypto into Claude Desktop and receive a professional chart and analysis — without writing a single line of code.

**Time to complete:** 15-20 minutes **Cost:** Free (Alpaca paper account is free, Claude Desktop has a free tier) **Technical skill required:** None

---

## WHAT YOU NEED BEFORE YOU START

- A computer running Windows or Mac
- An internet connection
- A free Alpaca account (set up in Step 2)
- Node.js installed (set up in Step 3)

---

## STEP 1 — INSTALL CLAUDE DESKTOP

1. Go to **claude.ai/download**
2. Download Claude Desktop for your operating system
3. Install and open it
4. Sign in with your Anthropic account — or create a free one at claude.ai

---

## STEP 2 — CREATE A FREE ALPACA ACCOUNT

Alpaca provides the live market data. The paper trading account is completely free and gives full API access.

1. Go to **alpaca.markets**
2. Click **Sign Up**
3. Select **Trading API** when prompted
4. Complete registration — you land in a paper trading account automatically
5. Once inside scroll down to **API Keys**
6. Copy these three things:
    - **API Key**
    - **Secret Key**
    - **Base URL** — for paper trading this is `https://paper-api.alpaca.markets`

**Important:** Keep these private. Never share them with anyone.

---

## STEP 3 — INSTALL NODE.JS

The Alpaca MCP package runs on Node.js. If you already have it installed skip this step.

1. Go to **nodejs.org**
2. Download the **LTS version** (the recommended one — left button)
3. Install it — click through the installer, all defaults are fine
4. Verify it worked: open Terminal (Mac) or Command Prompt (Windows) and type:
    
    ```
    node --version
    ```
    
    You should see a version number like `v20.11.0`

---

## STEP 4 — INSTALL THE ALPACA MCP AND FILESYSTEM ACCESS

Two installs. Both use the same one-command pattern. Run them in order.

### Part 1 — Alpaca MCP (live market data)

This connects Claude Desktop to Alpaca's live market data.

---

### Option A — One Command Install (Recommended)

The simplest way. One command does everything including configuring Claude Desktop automatically.

Open Terminal (Mac) or Command Prompt (Windows) and paste this:

```
npx -y @smithery/cli install @cesarvarela/alpaca-mcp --client claude
```

When prompted enter your Alpaca API key and secret key from Step 2.

Restart Claude Desktop after it completes.

---

### Option B — Manual Config (If Option A does not work)

Open your Claude Desktop config file in a text editor:

**Mac location:**

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows location:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

The file may not exist yet — create it if needed.

Paste this exactly (replace the placeholder values with your actual keys from Step 2):

```json
{
  "mcpServers": {
    "alpaca-mcp": {
      "command": "npx",
      "args": ["-y", "alpaca-mcp"],
      "env": {
        "ALPACA_ENDPOINT": "https://data.alpaca.markets",
        "ALPACA_BROKER_ENDPOINT": "https://broker-api.alpaca.markets",
        "ALPACA_API_KEY": "YOUR_API_KEY_HERE",
        "ALPACA_SECRET_KEY": "YOUR_SECRET_KEY_HERE"
      }
    }
  }
}
```

Save the file and restart Claude Desktop.

---

### Part 2 — Filesystem MCP (so Claude can write the HTML file to your Desktop)

Without this, Claude generates the HTML but cannot save it automatically. With it, the file appears on your Desktop and you just open it.

Open Terminal (Mac) or Command Prompt (Windows) and paste this:

```
npx -y @smithery/cli install @modelcontextprotocol/server-filesystem --client claude
```

When prompted, enter the path to allow access. Enter your Desktop path:

**Mac:** `/Users/[your-username]/Desktop`
**Windows:** `C:\Users\[your-username]\Desktop`

Restart Claude Desktop after it completes.

**Note:** If this step fails, the demo still works — Claude will output the HTML in the chat and you copy-paste it into Notepad and save as `AAPL_analysis.html`. See troubleshooting below.

---

## STEP 5 — VERIFY THE MCP IS CONNECTED

After restarting Claude Desktop:

1. Open a new conversation
2. Look for a tools or plug icon — this shows MCP servers are active
3. Type: **what market data tools do you have access to?**
4. Claude should list Alpaca tools including get-stock-bars, get-assets and get-news

If Claude does not mention Alpaca tools check the config file is saved correctly and Claude Desktop has been fully restarted.

---

## STEP 6 — ADD THE SYSTEM PROMPT

The system prompt turns Claude into a focused stock analysis assistant. It also acts as the safety ringfence — Claude will only analyse markets and will never give trading advice or place orders.

1. In Claude Desktop go to **Settings**
2. Find **System Prompt** or **Custom Instructions**
3. Open the file **system_prompt.md** from this folder
4. Copy everything between the two dividing lines
5. Paste into the System Prompt field
6. Save

---

## STEP 7 — TEST IT

1. Open a new conversation in Claude Desktop
2. Type exactly: **analyze AAPL**
3. Wait 15-20 seconds while Claude fetches live data from Alpaca
4. Claude generates a complete HTML analysis file
5. Open it in Chrome
6. You should see a professional candlestick chart with full analysis panel

**If it worked:** You have a live stock analysis dashboard generated from seven words of plain English. No code written.

---

## WHAT YOU CAN ANALYSE

**US Stocks:**

- **analyze AAPL** — Apple
- **analyze MSFT** — Microsoft
- **analyze NVDA** — Nvidia
- **analyze TSLA** — Tesla
- **analyze SPY** — S&P 500 ETF

**Crypto:**

- **analyze BTC/USD** — Bitcoin
- **analyze ETH/USD** — Ethereum
- **analyze SOL/USD** — Solana

---

## WHAT CLAUDE WILL NOT DO

The system prompt restricts Claude to analysis only. This is deliberate and important.

Claude will NOT:

- Tell you to buy or sell anything
- Predict future prices
- Give financial advice of any kind
- Place any orders
- Discuss anything outside of market analysis

If you ask anything outside market analysis Claude will redirect you back to its purpose.

---

## WHY THIS IS SAFE

This setup uses the community Alpaca MCP package which exposes **market data only**. It has no access to order placement, account management or any trading functions whatsoever.

The system prompt adds a second layer — Claude is explicitly instructed never to recommend trades or take any action beyond analysis.

A beginner using this setup cannot accidentally place a live trade. The disclaimer is also baked into every single analysis output.

---

## TROUBLESHOOTING

**Smithery command fails:** Use Option B — the manual config file approach. Make sure Node.js is installed first.

**Claude does not show Alpaca tools after restart:**

- Check the config file is valid JSON — one missing comma breaks the whole file
- Make sure you fully closed and reopened Claude Desktop — not just minimised it
- On Windows try running Command Prompt as Administrator when running the Smithery command

**The HTML file is not saving to Desktop:** Claude Desktop needs filesystem permissions to write files. If it cannot write automatically ask Claude to output the HTML directly in the chat instead — copy it, paste into Notepad and save as AAPL_analysis.html. Open that file in Chrome. Works identically.

**Chart shows LOADING CHART and stays there:** The charting library loads from the internet. Make sure Chrome has internet access and refresh the page. If it still does not load check if a firewall or corporate network is blocking external scripts.

**Markets are closed:** Alpaca still provides full historical data when markets are closed. Analysis works completely outside market hours. The current price shown will be the last available closing price.

**API key errors from Claude:** Double check there are no extra spaces before or after your keys in the config file. Copy-paste spacing issues cause almost every API authentication failure.

---

## WHAT COMES NEXT

This is the YouTube demo version — the simplest possible setup to get you started.

Inside AI Systems Trader the full setup includes all seven features:

✅ Multi-stock comparison — analyse multiple tickers side by side ✅ Sector scanning — find momentum across an entire sector automatically ✅ Alert system — get notified when specific conditions are met ✅ Persistent watchlist dashboard — all your stocks live in one view ✅ Custom analysis templates — shape the output to match your style ✅ News integration — price context plus recent news in one report ✅ Complete prompt library for all seven features

**Join at:** [skool.com/aisystemstrader](https://www.skool.com/ai-systems-trader-2580/about)

---

_AI Systems Trader — Setup Guide v1.1_ _Updated: Correct Alpaca MCP installation — Smithery one-liner (Option A) and manual JSON config (Option B)_ _This is the YouTube demo version. Full feature guides for all seven features are inside the community._
