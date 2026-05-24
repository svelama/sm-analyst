# Skill: Generate Investment Insights

## Description
Generates investment recommendations and insights based on comprehensive stock analysis.

## Purpose
Provide actionable investment intelligence combining technical and fundamental analysis.

## Input Parameters
- **stock_symbol** (required): Ticker symbol
- **analysis_type** (required): "bullish", "bearish", or "neutral"
- **risk_tolerance** (optional): "conservative", "moderate", "aggressive"

## Analysis Components

### Fundamental Analysis
- Earnings growth rate
- Price-to-Earnings (P/E) ratio
- Debt-to-Equity ratio
- Return on Equity (ROE)
- Free cash flow

### Technical Analysis
- Current price vs 52-week range
- Momentum indicators
- Trend strength
- Volume patterns

### Market Context
- Sector performance
- Competitive positioning
- Industry trends
- Economic sensitivity

## Output Template
```markdown
## Investment Insight: [SYMBOL]

### Current Assessment
- **Outlook**: [Bullish/Bearish/Neutral]
- **Confidence**: [High/Medium/Low]
- **Time Horizon**: [Short-term/Medium-term/Long-term]

### Key Drivers
- [Driver 1]: Impact description
- [Driver 2]: Impact description
- [Driver 3]: Impact description

### Risk Factors
- [Risk 1]: Mitigation strategies
- [Risk 2]: Monitoring points

### Recommendation
- **Position**: [Buy/Hold/Sell]
- **Target Entry**: $XX.XX
- **Target Exit**: $XX.XX
- **Stop Loss**: $XX.XX

⚠️ **Disclaimer**: This analysis is for educational purposes. Not financial advice.
```

## Example Output
```
## Investment Insight: NVDA

### Current Assessment
- Outlook: Bullish
- Confidence: High
- Time Horizon: Medium-term (3-6 months)

### Key Drivers
- AI boom: Sustained demand for GPU processing
- Strong earnings growth: 40%+ YoY expansion
- Market leadership: Dominant in AI chip market

### Risk Factors
- Valuation risk: High P/E multiple
- Competition: AMD and Intel investing in AI
- Regulatory risk: China restrictions on chip exports

### Recommendation
- Position: Buy on dips
- Target Entry: $850
- Target Exit: $950
- Stop Loss: $750
```
