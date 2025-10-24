# Frequently Asked Questions (FAQ)

Find answers to common questions about GammaLedger.

## General Questions

### What is GammaLedger?

GammaLedger is a professional-grade options trading analytics platform designed for sophisticated traders. It provides comprehensive tracking, analysis, and reporting for complex options strategies with complete privacy through local-first architecture.

### Is GammaLedger free?

[Specify your pricing model here - e.g., "Yes, GammaLedger is open-source and free to use" or "GammaLedger offers free and premium tiers"]

### What makes GammaLedger different from other trading journals?

Key differentiators:
- **Complete Privacy**: Local-first architecture, data never leaves your device
- **Advanced Options Focus**: Built specifically for complex multi-leg strategies
- **Professional Analytics**: Greeks tracking, risk-adjusted returns, strategy attribution
- **No Subscription Required**: Self-hosted option available
- **Modern Tech Stack**: Fast, responsive, offline-capable

### Do I need to install anything?

No installation required for the hosted version at [gammaledger.com](https://gammaledger.com). For self-hosting, you'll need Node.js and a modern browser.

---

## Privacy & Security

### Where is my trading data stored?

All data is stored locally in your browser's IndexedDB. **Your data never leaves your device** unless you explicitly enable external integrations (Finnhub, Gemini AI).

### Can you see my trading data?

**No.** GammaLedger uses client-side only architecture. There are no servers collecting or storing your data. Even the developers cannot access your trading information.

### What about external integrations (Finnhub, Gemini AI)?

When you enable external integrations:
- **Finnhub**: Only ticker symbols are sent to fetch price data
- **Gemini AI**: Trade data is sent to Google's AI services for analysis
- You can disable these at any time in Settings

For maximum privacy, use GammaLedger without external integrations.

### How do I backup my data?

**Manual Backup:**
1. Navigate to **Settings** → **Data Management**
2. Click **Export All Data**
3. Save the JSON file securely

**Automatic Backup:**
- Enable auto-backup in Settings
- Choose backup frequency (daily, weekly, monthly)
- Data is exported to your Downloads folder

### What if I lose my data?

Since data is stored locally:
- Clearing browser data will delete your trades
- Always maintain regular backups
- Consider exporting data periodically
- No cloud backup means no recovery from GammaLedger servers

---

## Getting Started

### How do I import trades from my broker?

**Supported Import Methods:**
1. **CSV Import** (Most common):
   - Export trade history from your broker
   - Navigate to Trades → Import
   - Select CSV file and map columns
   
2. **Manual Entry**:
   - Trades → Add New Trade
   - Fill in all fields manually

3. **Broker API** (If configured):
   - Set up broker integration in Settings
   - Use auto-sync feature

See [Import Formats](Import-Formats) for detailed CSV specifications.

### Which brokers are supported?

CSV export is supported from any broker. Specific broker integrations:
- Interactive Brokers (IBKR)
- TD Ameritrade / thinkorswim
- Tastytrade
- Robinhood
- Charles Schwab
- [Add others as implemented]

### What options strategies can I track?

GammaLedger supports all major strategies:
- **Single-leg**: Calls, Puts
- **Spreads**: Vertical, Calendar, Diagonal
- **Advanced**: Iron Condor, Butterfly, Straddle, Strangle
- **Income**: Covered Call, Cash-Secured Put, Wheel
- **Synthetic**: Poor Man's Covered Call (PMCC), Synthetic Long/Short
- **Custom**: Define your own multi-leg strategies

### I'm new to options. Can I still use GammaLedger?

While GammaLedger is built for sophisticated traders, beginners can benefit too. Recommended approach:
1. Start with simple strategies (covered calls, cash-secured puts)
2. Use the analytics to learn from your trades
3. Gradually explore advanced features as you learn

Consider pairing with educational resources on options trading fundamentals.

---

## Features & Usage

### How do I track Greeks (Delta, Gamma, Theta, Vega)?

Greeks are calculated automatically for each position:
1. Navigate to **Dashboard** or **Positions**
2. View Greeks in the position details
3. Set up alerts for Greek thresholds in Settings

**Requirements:**
- Enable Finnhub integration for real-time Greeks
- Or manually enter Greeks for offline tracking

### Can I track multiple accounts?

Yes! Create separate portfolios for different accounts:
1. Settings → Account Management
2. Add New Account
3. Import trades separately for each account
4. Switch between accounts in the dashboard

### How do I set profit targets and stop losses?

When creating or editing a trade:
1. Navigate to trade details
2. Set **Profit Target** (e.g., 50% of max profit)
3. Set **Stop Loss** (e.g., 2x credit received)
4. Enable **Alerts** to get notified when targets are hit

### Can I export my data for tax purposes?

Yes, comprehensive export options:
1. Navigate to **Reports** → **Tax Reports**
2. Select date range and account
3. Choose format (CSV, Excel, PDF)
4. Export includes all required tax information

### How accurate are the performance metrics?

Metrics are calculated based on your trade data:
- **P&L**: Calculated from entry/exit prices
- **Win Rate**: Based on closed trades
- **Risk-Adjusted Returns**: Uses standard deviation of returns
- **Greeks**: Calculated using Black-Scholes model or live data (Finnhub)

Accuracy depends on data quality. Ensure all fields are complete.

---

## Technical Questions

### What browsers are supported?

**Recommended:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

**Required Browser Features:**
- JavaScript enabled
- IndexedDB support
- LocalStorage enabled

### Can I use GammaLedger on mobile?

The web interface is responsive and works on mobile browsers. Native mobile apps are planned for future release.

**Current mobile experience:**
- ✓ View dashboard and positions
- ✓ Check P&L and metrics
- ⚠ Limited editing capabilities
- ⚠ Import/export more difficult

### Can I use GammaLedger offline?

Yes! GammaLedger works completely offline:
- All core features available without internet
- Data stored locally in IndexedDB
- External integrations (Finnhub, AI) require internet
- Progressive Web App (PWA) support for offline access

### How do I update GammaLedger?

**Hosted Version:**
- Updates automatically
- Refresh browser to get latest version
- Check Settings → About for version info

**Self-Hosted:**
```bash
git pull origin main
npm install
npm run build
```

### What if I find a bug?

Please report bugs:
1. Check [existing issues](https://github.com/[your-username]/GammaLedger/issues)
2. If not found, [create new issue](https://github.com/[your-username]/GammaLedger/issues/new)
3. Include:
   - Browser and version
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable

---

## Data Management

### How do I delete a trade?

1. Navigate to **Trades** list
2. Find the trade to delete
3. Click **⋮ (more options)** → **Delete**
4. Confirm deletion

**Note:** Deletion is permanent and cannot be undone (unless you have a backup).

### Can I edit trades after closing them?

Yes, you can edit any trade at any time:
1. Click on the trade to view details
2. Click **Edit**
3. Modify any field
4. Save changes

Historical metrics will recalculate based on changes.

### How do I clear all data and start over?

⚠️ **Warning:** This action is irreversible!

1. Export your data as backup first
2. Navigate to **Settings** → **Data Management**
3. Click **Clear All Data**
4. Confirm action
5. Browser storage will be wiped clean

---

## Troubleshooting

### My trades are not showing up after import

**Possible causes:**
1. **Import failed silently** – Check browser console for errors
2. **Wrong CSV format** – Verify format matches [Import Formats](Import-Formats)
3. **Data filtered out** – Check filter settings on Trades page
4. **Browser storage full** – Check storage quota in Settings

**Solutions:**
- Try importing again
- Check Settings → Data Management → Import History
- Clear filters
- Free up browser storage space

### Performance is slow with many trades

For large portfolios (1000+ trades):
1. Enable **Performance Mode** in Settings
2. Archive old trades (Settings → Data Management → Archive)
3. Use date filters to display fewer trades at once
4. Clear browser cache
5. Consider using pagination

### External integrations not working

**Finnhub issues:**
- Verify API key is correct
- Check rate limits not exceeded
- Ensure internet connection active
- See [External Configurations](External-Configurations)

**Gemini AI issues:**
- Verify API key valid
- Check quota not exceeded
- Try simpler queries first
- Disable anonymization if causing issues

### Data export fails

**Common solutions:**
1. **File too large**: 
   - Export smaller date ranges
   - Use JSON format instead of Excel
2. **Browser blocking download**:
   - Check browser download settings
   - Allow pop-ups for GammaLedger
3. **Corrupt data**:
   - Try Settings → Data Management → Repair Database

---

## Advanced Questions

### Can I customize the analytics dashboard?

Yes! Dashboard is fully customizable:
1. Navigate to Dashboard
2. Click **Customize Layout**
3. Drag-and-drop widgets
4. Add/remove metric cards
5. Save custom layouts

### Is there an API for programmatic access?

For self-hosted deployments, you can access the IndexedDB directly via JavaScript console. Formal API is planned for future release.

**Current workaround:**
- Export data to CSV/JSON
- Process programmatically
- Re-import if needed

### Can I contribute to GammaLedger development?

Absolutely! See the [Contributing Guide](Contributing) for:
- How to set up development environment
- Code style guidelines
- Pull request process
- Feature request procedures

### How do I request a new feature?

1. Check [existing feature requests](https://github.com/[your-username]/GammaLedger/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
2. If not found, [create new feature request](https://github.com/[your-username]/GammaLedger/issues/new)
3. Describe the feature and use case
4. Community will vote and discuss

---

## Monetization & Licensing

### How does GammaLedger make money?

[Specify your monetization approach, e.g.:]
- Open-source with optional paid features
- Freemium model (basic free, advanced paid)
- Completely free, supported by donations
- Dual licensing (free for personal, paid for commercial)

### Can I use GammaLedger commercially?

[Specify license terms, e.g.:]
- Personal use: Free under open-source license
- Commercial use: Requires commercial license
- See [LICENSE](LICENSE) for full details

### Can I white-label GammaLedger for my business?

[Specify if white-labeling is available and under what terms]

---

## Getting Help

### Still have questions?

**Resources:**
- 📚 [Full Documentation](Home)
- 🐛 [Report Bug](https://github.com/[your-username]/GammaLedger/issues)
- 💡 [Request Feature](https://github.com/[your-username]/GammaLedger/issues)
- 💬 [Community Discussions](https://github.com/[your-username]/GammaLedger/discussions)
- 📧 [Contact Support](mailto:your-email@example.com)

**Community:**
- Join our Discord/Slack
- Follow development updates
- Participate in beta testing

---

*Can't find your answer? [Ask the community](https://github.com/[your-username]/GammaLedger/discussions) or [open an issue](https://github.com/[your-username]/GammaLedger/issues)*
