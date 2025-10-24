# External Configurations

GammaLedger supports integration with external services to enhance your trading analytics experience.

## Overview

This guide covers configuration for:
- **Finnhub API** – Real-time market data and pricing
- **Gemini AI Agent** – AI-powered trade insights and analysis

## Finnhub Integration

Finnhub provides real-time stock and options market data to enrich your trade analytics.

### Features Enabled by Finnhub

- Real-time price updates for underlying securities
- Historical price data for backtesting
- Company fundamentals and earnings data
- Market news and sentiment analysis

### Setup Instructions

#### Step 1: Get Your API Key

1. Visit [Finnhub.io](https://finnhub.io)
2. Sign up for a free account
3. Navigate to **Dashboard** → **API Keys**
4. Copy your API key

#### Step 2: Add API Key to GammaLedger

**Via Settings UI:**
1. Open GammaLedger
2. Navigate to **Settings** → **External Services**
3. Find **Finnhub Configuration**
4. Paste your API key
5. Click **Save** and **Test Connection**

**Via Environment Variables (Self-Hosted):**
```bash
# .env file
FINNHUB_API_KEY=your_api_key_here
```

#### Step 3: Configure Rate Limiting

Finnhub has API rate limits based on your subscription tier:

| Plan | Requests/Minute |
|------|-----------------|
| Free | 60 |
| Basic | 300 |
| Professional | 600 |

**Configure in GammaLedger:**
1. Go to **Settings** → **External Services** → **Finnhub**
2. Set **Max Requests Per Minute** based on your plan
3. Recommended: Set buffer to `-5` to avoid throttling
4. Example calculation: `Math.min(60, maxRequestsPerMinute - 5)`

### Troubleshooting Finnhub

**Issue**: "API Rate Limit Exceeded" error
**Solution**: 
- Reduce request frequency in settings
- Upgrade to a higher Finnhub tier
- Implement request caching (enabled by default)

**Issue**: "Invalid API Key" error
**Solution**:
- Verify API key is correctly copied (no extra spaces)
- Check API key hasn't expired
- Regenerate key in Finnhub dashboard

**Issue**: Data not updating
**Solution**:
- Check API key is active
- Verify internet connection
- Check Finnhub service status at [status.finnhub.io](https://status.finnhub.io)

---

## Gemini AI Agent Integration

Gemini AI provides intelligent trade analysis, pattern recognition, and strategic insights.

### Features Enabled by Gemini AI

- **Trade Analysis** – AI-powered insights on trade performance
- **Pattern Recognition** – Identify winning and losing patterns
- **Strategy Recommendations** – Suggestions for optimizing strategies
- **Risk Assessment** – AI-driven risk analysis
- **Natural Language Queries** – Ask questions about your portfolio

### Setup Instructions

#### Step 1: Get Your Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click **Create API Key**
4. Copy the generated API key

#### Step 2: Add API Key to GammaLedger

**Via Settings UI:**
1. Open GammaLedger
2. Navigate to **Settings** → **External Services**
3. Find **Gemini AI Configuration**
4. Paste your API key
5. Select your preferred model (default: `gemini-pro`)
6. Click **Save** and **Test Connection**

**Via Environment Variables (Self-Hosted):**
```bash
# .env file
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-pro
```

#### Step 3: Configure AI Features

**Enable/Disable AI Features:**
- Navigate to **Settings** → **AI Features**
- Toggle individual features on/off:
  - ✓ Trade Insights
  - ✓ Pattern Recognition
  - ✓ Strategy Suggestions
  - ✓ Risk Analysis
  - ✓ Natural Language Queries

**Configure Analysis Frequency:**
- **Real-time**: Analysis on every trade update (higher API usage)
- **On-demand**: Manual triggering (recommended)
- **Scheduled**: Daily/weekly automated analysis

### Using Gemini AI Features

#### Trade Insights
1. Navigate to a specific trade
2. Click **Get AI Insights**
3. View AI-generated analysis including:
   - Entry/exit timing assessment
   - Risk/reward evaluation
   - Similar historical trades comparison

#### Natural Language Queries
1. Open **AI Assistant** panel
2. Type questions like:
   - "What's my best performing strategy this month?"
   - "Show me trades with theta decay issues"
   - "Analyze my Iron Condor win rate"
3. Receive AI-generated responses with data visualization

#### Pattern Recognition
1. Navigate to **Analytics** → **AI Patterns**
2. Click **Run Pattern Analysis**
3. Review identified patterns:
   - Winning setups
   - Common losing scenarios
   - Timing patterns
   - Strategy correlations

### Privacy Considerations

⚠️ **Important**: When using Gemini AI:
- Trade data is sent to Google's AI services for analysis
- Data is processed according to Google's privacy policy
- For maximum privacy, use AI features selectively
- Consider aggregating data before sending to AI
- Review Google AI's [data usage policy](https://ai.google.dev/terms)

**Privacy-Preserving Options:**
- Enable **Anonymize Data** in AI settings (removes account identifiers)
- Use **Summary-Only Mode** (sends aggregated metrics, not individual trades)
- Disable AI features entirely for complete local-only operation

### Troubleshooting Gemini AI

**Issue**: "AI service unavailable" error
**Solution**:
- Check Gemini API key is valid
- Verify API quota hasn't been exceeded
- Check [Google AI status page](https://status.cloud.google.com/)

**Issue**: Slow AI responses
**Solution**:
- Switch to faster model variant (e.g., `gemini-pro` instead of `gemini-ultra`)
- Reduce analysis scope (fewer trades analyzed)
- Use on-demand instead of real-time analysis

**Issue**: Inaccurate insights
**Solution**:
- Ensure sufficient trade history (minimum 20 trades recommended)
- Verify trade data quality (complete fields, accurate dates)
- Provide feedback via **Rate This Insight** to improve future results

### API Usage and Costs

**Gemini AI Pricing (as of Oct 2025):**
| Model | Input | Output |
|-------|--------|--------|
| gemini-pro | Free tier: 60 requests/min | Free tier available |
| gemini-ultra | Pay-as-you-go | Higher cost, better quality |

**Monitor Usage:**
- View API usage in **Settings** → **External Services** → **Gemini AI** → **Usage Stats**
- Set monthly usage limits to control costs
- Enable alerts for approaching limits

---

## General Configuration Best Practices

### API Key Security

🔒 **Security Recommendations:**
- Never commit API keys to version control
- Use environment variables for self-hosted deployments
- Rotate API keys periodically (every 90 days recommended)
- Use read-only API keys when possible
- Monitor API usage for unusual activity

### Environment Variables Template

For self-hosted deployments, create a `.env` file:

```bash
# Finnhub Configuration
FINNHUB_API_KEY=your_finnhub_key_here
FINNHUB_MAX_REQUESTS_PER_MINUTE=55
FINNHUB_ENABLE_CACHING=true

# Gemini AI Configuration
GEMINI_API_KEY=your_gemini_key_here
GEMINI_MODEL=gemini-pro
GEMINI_ENABLE_ANONYMIZATION=true
GEMINI_ANALYSIS_MODE=on-demand

# Application Settings
APP_TIMEZONE=America/New_York
APP_CURRENCY=USD
APP_THEME=dark
```

### Testing Your Configuration

After configuring external services:

1. **Test Finnhub Connection:**
   - Settings → External Services → Finnhub → **Test Connection**
   - Should return: "✓ Connected successfully"

2. **Test Gemini AI:**
   - Settings → External Services → Gemini AI → **Test Connection**
   - Try sample query: "Analyze portfolio performance"

3. **Verify Data Flow:**
   - Import a test trade
   - Check if real-time prices load (Finnhub)
   - Run AI insights on test trade (Gemini)

### Disabling External Services

To use GammaLedger entirely offline:
1. Navigate to **Settings** → **External Services**
2. Disable all integrations
3. Clear stored API keys
4. GammaLedger will operate in local-only mode
