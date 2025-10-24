# Frequently Asked Questions (FAQ)

### 💾 Data & Privacy

**Does GammaLedger store my data online?**  
No. All data is stored locally in your browser via IndexedDB.  
You can export/import your data as JSON at any time.

**Is my data shared with the AI Agent?**  
Only if you explicitly enable AI analysis.  
Then, anonymized trade and summary data are temporarily sent for processing.

---

### ⚙️ Configuration

**Do I need Finnhub or Gemini keys?**  
No — they are optional.  
Without them, GammaLedger still works fully offline.

**Can I use another market data API?**  
Yes. The integration layer can be extended to support other APIs (e.g., Yahoo Finance).

---

### 🧩 Usage

**How do I import trades?**  
Go to *Settings → Import → Choose File* and select your broker export file (JSON, OFX, CSV).

**Can I track multiple portfolios?**  
Yes. You can export and reload different portfolio files as needed.

**Why do my charts not load locally?**  
When running from a file system (`file://`), some browsers block IndexedDB.  
Run a simple local server instead:
```bash
npx serve .