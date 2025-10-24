# Getting OFX Exports from Brokers

This guide explains how to export your trade data from major brokers for import into GammaLedger. While GammaLedger primarily uses CSV format, understanding OFX (Open Financial Exchange) export options is valuable for integration with financial software.

---

## Understanding File Formats

### CSV (Comma-Separated Values)
- **Recommended format** for GammaLedger
- Universally supported across all brokers
- Easy to review and edit in Excel/text editors
- Flexible import mapping

### OFX (Open Financial Exchange)
- Standardized financial data format (XML-based)
- Used by Quicken, Microsoft Money, and similar software
- Not all brokers support OFX anymore
- Can be converted to CSV if needed

### QFX (Quicken Financial Exchange)
- Variant of OFX specifically for Quicken
- Includes financial institution ID (INTU.BID)
- Limited broker support

---

## Interactive Brokers (IBKR)

### Export via Flex Queries (Recommended)

**Step 1: Create Activity Flex Query**

1. Log in to [IBKR Client Portal](https://www.interactivebrokers.com)
2. Navigate to **Performance & Reports** → **Flex Queries**
3. Click **+ (Plus)** next to **Activity Flex Query**
4. Name your query (e.g., "GammaLedger Export")
5. Under **Sections**, select **Trades**
6. In the popup, select **Executions**
7. Click **SELECT ALL** to include all trade fields
8. Click **Save**

**Step 2: Configure General Settings**

1. Under **General Configuration**, set **Date Format** to `mm/dd/yyyy`
2. If you have multiple accounts, select all relevant accounts
3. Click **Create**

**Step 3: Run and Download**

1. Click the **▶ (Play)** icon next to your query
2. Under **Period**, select **Custom Date Range**
3. Set date range to cover all trades you want to import
4. Set **Format** to **CSV** (recommended for GammaLedger)
5. Click **Run** and download the file

**Important Notes:**
- You can only export **one year at a time**
- For longer histories, run multiple exports with different date ranges
- Non-advisor accounts can also download OFX format for individual accounts
- Advisor accounts: Request "Fund Manager Software feed" from `reportingintegration@interactivebrokers.com`

### OFX Format (Individual Accounts Only)

Interactive Brokers offers OFX downloads for **non-advisor individual accounts**:

1. Navigate to **Reports** → **Statements**
2. Select your account
3. Choose date range
4. Download in **OFX format** (if available)
5. Convert to CSV using third-party tools if needed

**Limitations:**
- OFX format not available for advisor accounts
- Generic format or PortfolioCenter format required for multi-account setups
- Files may be PGP encrypted for security

---

## TD Ameritrade

### CSV Export (Standard Method)

**Step 1: Access Transaction History**

1. Log in to [TD Ameritrade](https://www.tdameritrade.com)
2. Click **My Account** → **History & Statements** → **Transactions**
3. Set **Type** to **"All transaction types"**
4. Select date range (**maximum 1 year** at a time)
5. Click **Download**

**Step 2: Save the File**

1. Wait for **File Download** dialog
2. Click **Save** (not Open)
3. Save to a known location for import into GammaLedger

**Important Notes:**
- TD Ameritrade limits exports to **365 days maximum**
- For multi-year history, export each year separately
- File saves as CSV format by default

### OFX Server Access (Tax Software)

TD Ameritrade hosts an OFX server for retrieving 1099-B tax data:

**Requirements:**
- **Account Number** (9 digits)
- **Document ID** (11 characters from top-right of Form 1099)

**Usage:**
- Primarily for tax software integration (TurboTax, TaxAct, H&R Block)
- Not ideal for full trade history exports
- Use CSV method for comprehensive trade tracking

### TXF Format (Tax Exchange Format)

For tax reporting integration:

1. Go to **My Account** → **Tax Center**
2. Scroll to **"Cost basis reporting provided by GAINSKEEPER"**
3. Select year with wash sale adjustments (8949)
4. Export as **TXF** format
5. Save to your computer

**Note:** TXF is specific to tax software and not recommended for GammaLedger imports.

---

## Charles Schwab

### CSV Export (Primary Method)

**Step 1: Navigate to Account History**

1. Log in to [Charles Schwab](https://www.schwab.com)
2. Click **Accounts** tab → **History** tab
3. If multiple accounts exist, select the desired account from dropdown
4. Ensure **Transactions** is selected as the history type

**Step 2: Filter and Sort**

1. Click **Edit Filter**
2. Select **All Transactions** (includes expirations, exercises, assignments)
3. Click **Apply**
4. Choose date range: **Previous Year**, **Current Year**, or **Custom Date Range**
5. Click **Search**
6. **Tip:** Sort by **Date** in **ascending order** (oldest first) for proper import sequencing

**Step 3: Export**

1. Click **Export** button
2. Click **OK** on "Export Transactions Data" dialog
3. Select file format: **CSV (comma separated values)**
4. Click **Save** on File Download dialog
5. Note the file location for upload to GammaLedger

**Important Limitations:**
- CSV downloads limited to **1,500 records maximum**
- If limit exceeded, file contains no records
- **Solution:** Break exports into quarterly chunks
- No way to know beforehand if range exceeds limit

### OFX Direct Connect (Discontinued)

⚠️ **Important:** Charles Schwab **discontinued OFX/Direct Connect support in 2020**.

**Alternative Solutions:**

1. **CSV Export** (recommended - see above)

2. **Schwab2OFX Converter Tool** (for legacy software):
   - Download JSON transaction history from Schwab
   - Convert to OFX using open-source tool: [Schwab2ofx on GitHub](https://github.com/ewmailing/Schwab2ofx)
   - Compatible with GnuCash, Banktivity, MoneyDance, etc.

3. **Third-Party APIs** (advanced):
   - Use Schwab's new Trader API
   - Requires programming knowledge (Python, R, etc.)
   - See [Schwab API documentation](https://developer.schwab.com)

**Historical Context:**
- Schwab removed OFX support ~4 years ago (circa 2020)
- TD Ameritrade accounts migrated to Schwab lost Direct Connect/OFX features
- Direct Access via modern APIs is the new standard

---

## Other Brokers

### Tastytrade

**CSV Export:**
1. Log in to [Tastytrade](https://www.tastytrade.com)
2. Navigate to **Account** → **History**
3. Select **Transaction History**
4. Choose date range
5. Click **Export** and select **CSV**
6. Download and save file

### Robinhood

**Export Process:**
1. Log in to [Robinhood Web](https://robinhood.com)
2. Click **Account** → **Documents**
3. Download **Account Statements** (monthly)
4. Extract trade data from PDF (manual process)
5. Alternatively, use third-party scrapers (use with caution)

**Note:** Robinhood does not offer native CSV export. Consider using third-party portfolio tracking services that support Robinhood API integration.

### E*TRADE

**CSV Export:**
1. Log in to [E*TRADE](https://us.etrade.com)
2. Navigate to **Accounts** → **Complete View**
3. Select **Download** → **Portfolio**
4. Choose **CSV format**
5. Set date range and download

### Fidelity

**CSV Export:**
1. Log in to [Fidelity](https://www.fidelity.com)
2. Go to **Accounts & Trade** → **Portfolio**
3. Select **Download Positions**
4. Choose **CSV** format
5. For full trade history: **Accounts & Trade** → **History** → **Export**

---

## Best Practices for Data Export

### Export Frequency
- **Weekly/Monthly**: For active traders tracking recent performance
- **Quarterly**: For periodic portfolio reviews
- **Annually**: For tax preparation and year-end reporting
- **Ad-hoc**: When switching brokers or setting up GammaLedger

### Data Organization
1. **Create folder structure** by broker and year:
   ```
   Exports/
   ├── InteractiveBrokers/
   │   ├── 2024/
   │   └── 2025/
   ├── TDAmeritrade/
   │   └── 2024/
   └── Schwab/
       └── 2025/
   ```

2. **Label files clearly** with date range:
   - `IBKR_Trades_2024_Q1.csv`
   - `Schwab_Options_Jan2025.csv`

3. **Keep original exports** as backup before editing

### Data Verification
Before importing into GammaLedger:
- ✓ Open CSV in Excel/text editor
- ✓ Verify all trades are present (check count)
- ✓ Ensure dates are formatted correctly
- ✓ Check for missing fields (price, quantity, etc.)
- ✓ Remove header rows if necessary
- ✓ Validate options data includes strike, expiry, type

### Common Export Issues

**Issue: File contains no data**
- **Cause:** Date range too large (exceeds broker limit)
- **Solution:** Reduce date range, export in smaller chunks

**Issue: Options data incomplete**
- **Cause:** Broker CSV doesn't include strike/expiry
- **Solution:** Use broker's specialized options export format or API

**Issue: Duplicate transactions**
- **Cause:** Overlapping date ranges in multiple exports
- **Solution:** Carefully define non-overlapping date ranges

**Issue: Encoding errors (special characters)**
- **Cause:** CSV encoding mismatch
- **Solution:** Open in Excel, save as UTF-8 CSV

---

## GammaLedger Import Process

Once you've exported from your broker:

1. **Navigate to GammaLedger** → **Trades** → **Import**
2. **Select CSV file** from your downloads
3. **Map columns** to GammaLedger fields:
   - Trade Date → Date
   - Symbol → Ticker
   - Buy/Sell → Action
   - Quantity → Contracts/Shares
   - Price → Entry Price
   - Strike, Expiry, Type (for options)
4. **Preview import** - review first 10 trades
5. **Confirm and Import**
6. **Verify in Dashboard** - check trade count and P&L

For detailed field mapping specifications, see [Import Formats](Import-Formats).

---

## API Integration (Advanced)

For automated, real-time sync without manual exports:

### Interactive Brokers API
- Use **TWS API** or **IB Gateway**
- Python, Java, C++ libraries available
- Real-time position tracking
- See [IBKR API Documentation](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/)

### TD Ameritrade API
- RESTful API with OAuth authentication
- Historical and real-time data
- Order placement capabilities
- See [TD Ameritrade API docs](https://developer.tdameritrade.com/)

### Charles Schwab API
- New Trader API (replaces legacy OFX)
- OAuth 2.0 authentication
- Options chains, quotes, and trade history
- See [Schwab Developer Portal](https://developer.schwab.com)

**Note:** API integrations require programming knowledge and are beyond the scope of standard GammaLedger usage. Consider using manual exports unless you have development resources.

---

## Troubleshooting Export Issues

### Broker Website Not Loading Export Dialog
- Clear browser cache and cookies
- Try different browser (Chrome, Firefox, Edge)
- Disable browser extensions temporarily
- Check pop-up blocker settings

### Export Button Grayed Out
- Ensure date range is within broker limits
- Verify you have trades in selected period
- Check account permissions (some accounts restrict exports)

### File Downloads as HTML Instead of CSV
- Right-click export link → "Save Link As"
- Choose "Save As" and manually add `.csv` extension
- Check browser download settings

### Incomplete Trade Data in Export
- Broker may require multiple export types (trades, dividends, fees separately)
- Check if options require separate export format
- Verify filter settings include all transaction types

---

## Privacy and Security Considerations

When exporting financial data:

🔒 **Security Best Practices:**
- Only download on trusted, secure networks (avoid public WiFi)
- Store exported files in encrypted folders
- Delete old exports after successful import
- Use strong passwords for broker accounts
- Enable two-factor authentication (2FA)
- Never share CSV files containing account numbers

⚠️ **Data Retention:**
- Keep exports for at least **7 years** for tax purposes
- Maintain separate backups of critical tax year data
- Consider encrypted cloud storage (Dropbox, Google Drive with encryption)
- Use password-protected zip files for archival

---

## Support and Additional Resources

### Broker-Specific Support
- **IBKR:** [IBKR Client Services](https://www.interactivebrokers.com/en/support.php) | 877-442-2757
- **TD Ameritrade:** [Support Center](https://www.tdameritrade.com/support.html) | 800-669-3900
- **Schwab:** [Help & Support](https://www.schwab.com/customer-service) | 800-435-4000

### GammaLedger Import Help
- [Import Formats Guide](Import-Formats) - Detailed CSV specifications
- [FAQ](FAQ) - Common import questions
- [Troubleshooting](Troubleshooting) - Resolve import errors
- [GitHub Issues](https://github.com/[your-username]/GammaLedger/issues) - Report bugs

### Third-Party Tools
- **ofxparse** (Python) - OFX file parsing: [GitHub](https://github.com/jseutter/ofxparse)
- **Schwab2ofx** - Schwab JSON to OFX: [GitHub](https://github.com/ewmailing/Schwab2ofx)
- **EasyTXF** - Online CSV/TXF converter: [easytxf.com](http://www.easytxf.com)

---

## Summary Table: Broker Export Comparison

| Broker | Format | Export Limit | OFX Support | Best Method |
|--------|--------|--------------|-------------|-------------|
| **Interactive Brokers** | CSV, XML, OFX* | 1 year/export | Individual accounts only | Flex Query (CSV) |
| **TD Ameritrade** | CSV, TXF | 365 days | OFX server (1099 only) | CSV Transaction History |
| **Charles Schwab** | CSV | 1,500 records | Discontinued (2020) | CSV History Export |
| **Tastytrade** | CSV | No stated limit | Not available | CSV Transaction Export |
| **Robinhood** | PDF statements | Monthly | Not available | Manual extraction |
| **E*TRADE** | CSV | Varies | Limited | CSV Portfolio Download |
| **Fidelity** | CSV | Varies | Limited | CSV History Export |

*OFX = non-advisor individual accounts only

---

**Need additional help with broker exports?** Check the [FAQ](FAQ) or [open an issue](https://github.com/[your-username]/GammaLedger/issues) with your specific broker and export challenge.
