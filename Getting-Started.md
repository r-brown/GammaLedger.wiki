# Getting Started with GammaLedger

This guide will help you set up GammaLedger and start tracking your options trades.

## Prerequisites

Before you begin, ensure you have:
- A modern web browser (Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+)
- Basic understanding of options trading concepts
- Trade data ready for import (CSV format recommended)

## Installation Options

### Option 1: Hosted Version (Recommended)

Visit [https://gammaledger.com](https://gammaledger.com) to use the hosted version immediately with no installation required.

**Advantages:**
- Instant access
- Automatic updates
- No setup required

### Option 2: Self-Hosted (Advanced Users)

Clone and run GammaLedger locally for maximum control and privacy.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/[your-username]/GammaLedger.git
cd GammaLedger
```

#### Step 2: Install Dependencies

```bash
npm install
# or
yarn install
```

#### Step 3: Run Development Server

```bash
npm run dev
# or
yarn dev
```

The application will be available at `http://localhost:3000`

#### Step 4: Build for Production

```bash
npm run build
# or
yarn build
```

## First-Time Setup

### 1. Initial Configuration

When you first launch GammaLedger:

1. **Review Privacy Settings** – Confirm local storage preferences
2. **Set Your Timezone** – Ensure accurate timestamps
3. **Configure Display Preferences** – Dark/light theme, currency format

### 2. Import Your First Trades

GammaLedger supports multiple import methods:

#### Manual Entry
1. Navigate to **Trades** → **Add New Trade**
2. Fill in trade details (symbol, strategy, entry/exit dates, etc.)
3. Click **Save**

#### CSV Import
1. Prepare your CSV file (see [Import Formats](Import-Formats))
2. Navigate to **Trades** → **Import**
3. Select your CSV file
4. Map columns to GammaLedger fields
5. Review and confirm import

#### Broker Integration
1. Configure broker API credentials (see [External Configurations](External-Configurations))
2. Navigate to **Trades** → **Sync from Broker**
3. Authorize connection
4. Select trades to import

### 3. Explore the Dashboard

After importing trades, visit the **Dashboard** to see:
- **Portfolio Overview** – Current positions and total P&L
- **Performance Metrics** – Win rate, average return, risk metrics
- **Strategy Breakdown** – Performance by strategy type
- **Greeks Summary** – Delta, gamma, theta, vega exposure

## Quick Start Checklist

- [ ] Access GammaLedger (hosted or self-hosted)
- [ ] Complete initial configuration
- [ ] Import or manually enter first trades
- [ ] Review dashboard metrics
- [ ] Set up external integrations (optional)
- [ ] Explore analytics features

## Next Steps

- **[Configuration Guide](Configuration)** – Set up Finnhub and Gemini AI integrations
- **[Usage Guide](Usage-Guide)** – Learn all features in depth
- **[Import Formats](Import-Formats)** – Detailed CSV specifications

## Troubleshooting Initial Setup

### Browser Compatibility Issues
**Problem**: Application doesn't load properly
**Solution**: Ensure you're using a supported modern browser with JavaScript enabled

### Data Not Persisting
**Problem**: Trades disappear after closing browser
**Solution**: Check browser settings to ensure IndexedDB is not blocked. Clear browser cache and try again.

### Import Errors
**Problem**: CSV import fails
**Solution**: Verify CSV format matches specifications in [Import Formats](Import-Formats)
