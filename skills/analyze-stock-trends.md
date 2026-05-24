# Skill: Analyze Stock Trends

## Description
Analyzes historical stock price trends, identifies patterns, and provides technical analysis insights.

## Purpose
Help users understand stock price movements, support/resistance levels, and trend direction.

## Input Parameters
- **symbol** (required): Stock ticker symbol (e.g., "AAPL")
- **timeframe** (required): Analysis period (e.g., "1M", "3M", "1Y", "5Y")
- **indicators** (optional): Technical indicators to include (SMA, RSI, MACD)

## Analysis Framework

### Trend Identification
1. Identify primary trend (uptrend, downtrend, sideways)
2. Support and resistance levels
3. Breakout/breakdown points
4. Volume analysis

### Technical Indicators
- **Moving Averages**: 50-day, 200-day trends
- **Momentum**: RSI, MACD signals
- **Volatility**: Bollinger Bands, ATR
- **Volume**: Price-volume correlation

## Output
```json
{
  "symbol": "AAPL",
  "timeframe": "1Y",
  "trend": "uptrend",
  "support_level": 150.00,
  "resistance_level": 180.00,
  "key_indicators": {
    "moving_average_50": 165.50,
    "rsi": 62,
    "trend_strength": "strong"
  },
  "analysis": "Description of findings"
}
```

## Example Usage
```
User: Analyze TSLA trends over the last 3 months
Agent: Retrieves TSLA price data for past 3 months
Agent: Calculates technical indicators
Agent: Generates analysis with chart suggestions
```

## Important Notes
- Always include confidence level for predictions
- Note: Technical analysis is not guaranteed
- Consider fundamental factors alongside technical analysis
