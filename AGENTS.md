---
name: Stock Market Research Platform
version: 1.0
description: AI agents specialized for stock market analysis and research
agents:
  - name: Stock Analyst
    description: Analyzes individual stocks and provides investment research
    skills:
      - analyze-stock-trends
      - generate-investment-insights
      - evaluate-company-fundamentals
    model: gpt-4
    context: stock_research
    
  - name: Market Researcher  
    description: Researches market trends, sectors, and economic indicators
    skills:
      - analyze-market-trends
      - sector-analysis
    model: gpt-4
    context: market_research

  - name: Risk Analyst
    description: Evaluates portfolio risk and volatility metrics
    skills:
      - calculate-risk-metrics
      - portfolio-analysis
    model: gpt-4
    context: risk_assessment

---

## Agent Configuration

### Stock Analyst Agent
**Purpose**: Deep dive analysis on individual stocks

**Capabilities**:
- Historical price analysis
- Fundamental metrics evaluation
- Peer comparison
- Investment thesis development

**Input Example**:
```
Analyze Apple Inc. (AAPL) for potential investment
- Recent earnings report
- Comparison to Microsoft (MSFT)
- 5-year trend analysis
```

### Market Researcher Agent
**Purpose**: Broad market and sector analysis

**Capabilities**:
- Sector performance tracking
- Economic indicator correlation
- Market sentiment analysis
- Trend identification

**Input Example**:
```
What tech stocks are trending this quarter?
- Show top performers
- Market drivers
- Risk factors
```

### Risk Analyst Agent
**Purpose**: Portfolio risk assessment

**Capabilities**:
- Volatility calculation
- Correlation analysis
- Portfolio stress testing
- Risk/reward evaluation

**Input Example**:
```
Assess risk in a portfolio of: AAPL, MSFT, TSLA
- Individual stock volatility
- Portfolio concentration risk
- Beta analysis
```
