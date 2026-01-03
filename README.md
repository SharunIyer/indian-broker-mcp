# Indian Broker MCP 🇮🇳

Connect Claude Desktop to your Indian broker accounts!

**Supported Brokers:** Groww, INDmoney, Zerodha, Angel One, Upstox, 5paisa

---

## Features

- 📊 View portfolio holdings across all brokers
- 📈 Check positions, orders, margins
- 🔍 Search stocks and get quotes
- 💰 Mutual funds, US stocks, Gold (broker dependent)
- 🔐 Secure - no data stored, encrypted sessions

---

## Installation (5 minutes)

### Step 1: Download
- Download `indian-broker-mcp.exe` from [Releases](../../releases)

### Step 2: Place the File
Create folder and copy the exe:
```
C:\Tools\indian-broker-mcp\indian-broker-mcp.exe
```

### Step 3: Install Claude Desktop
Download from: https://claude.ai/download

### Step 4: Configure Claude Desktop

1. Open Windows Explorer
2. Navigate to: `%APPDATA%\Claude\`
3. Create/edit file: `claude_desktop_config.json`
4. Add this content:

```json
{
  "mcpServers": {
    "indian-broker": {
      "command": "C:/Tools/indian-broker-mcp/indian-broker-mcp.exe",
      "args": []
    }
  }
}
```

> ⚠️ Use forward slashes `/` in the path!

### Step 5: Restart Claude Desktop
Close and reopen Claude Desktop completely.

---

## How to Use

### 1. Get Cookies from Broker Website

1. Login to your broker (Groww, Zerodha, etc.) in Chrome/Edge
2. Press `F12` to open DevTools
3. Go to **Console** tab
4. Type: `copy(document.cookie)` and press Enter
5. Cookies are now copied!

### 2. Connect in Claude Desktop

Say to Claude:
```
Connect to Groww with cookies: <paste your cookies here>
```

### 3. Use Natural Language

Just ask Claude:
- "Show my portfolio"
- "What are my positions?"
- "Show order history"
- "Search for Reliance"
- "Get TCS quote"
- "Show my mutual funds"

---

## Supported Brokers & Features

| Broker | Stocks | F&O | MF | US Stocks | Gold |
|--------|--------|-----|----|-----------| -----|
| Groww | ✅ | ✅ | ✅ | ❌ | ❌ |
| INDmoney | ✅ | ❌ | ✅ | ✅ | ✅ |
| Zerodha | ✅ | ✅ | ✅ | ❌ | ❌ |
| Angel One | ✅ | ✅ | ❌ | ❌ | ❌ |
| Upstox | ✅ | ✅ | ❌ | ❌ | ❌ |
| 5paisa | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## Security 🔐

- ✅ **NO data saved** to disk - everything in memory
- ✅ **AES-128 encryption** for session cookies
- ✅ **Auto-destroy** when Claude closes
- ✅ **Order confirmation** required for trades

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MCP not loading | Restart Claude Desktop |
| "Not authenticated" | Get fresh cookies |
| Connection failed | Re-login to broker website |

---

## Disconnect

Say: "Disconnect from broker" to securely wipe session.

---

## License

MIT - For personal use only.

---

Made with ❤️ for Indian traders

