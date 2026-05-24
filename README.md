# Stock Market Research Assistant - Setup Guide

A complete stock market research application with custom AI agents, skills, and integrations.

## 📁 Project Structure

```
ai/
├── .instructions.md                    # Global AI instructions
├── AGENTS.md                          # Custom AI agents definition
├── .vscode/
│   └── settings.json                  # VS Code configuration
├── skills/
│   ├── analyze-stock-trends.md        # Skill: trend analysis
│   └── generate-investment-insights.md # Skill: insights generation
├── prompts/
│   └── stock-research-template.md     # Reusable prompt templates
├── mcp-config.json                    # MCP server configuration
├── hooks-config.md                    # Automation hooks
├── language-models-plugins.md         # Models & plugins setup
└── README.md                          # This file
```

## 🚀 Quick Start

### 1. Copy Configuration Files
The files are already created in your workspace. Start using them:

**In VS Code Chat:**
- Reference `.instructions.md` - Guides AI behavior
- Use prompts from `prompts/stock-research-template.md` for common queries

### 2. Set Environment Variables
```bash
export OPENAI_API_KEY="your-key"
export FINANCIAL_API_KEY="your-key"
export NEWS_API_KEY="your-key"
```

### 3. Install Plugins (Optional)
```bash
code --install-extension ms-toolsai.jupyter
code --install-extension ms-python.python
code --install-extension ms-vscode.datawrangler
```

### 4. Configure VS Code Settings
Create `.vscode/settings.json`:
```json
{
  "stockResearch.defaultModel": "gpt-4",
  "python.linting.enabled": true,
  "[csv]": {
    "editor.defaultFormatter": "janisdd.vscode-edit-csv"
  }
}
```

---

## 📚 File Reference

### `.instructions.md`
**What**: Global AI behavior guidelines
**Use**: Automatically applied to all Copilot interactions
**Contains**: Analysis framework, guidelines, important constraints

**Example**:
```
User: Analyze Apple stock
AI: (Uses framework from .instructions.md + Stock Analyst agent)
→ Fundamental analysis + technical analysis + risk assessment
```

### `AGENTS.md`
**What**: Defines 3 specialized agents
**Agents**:
1. **Stock Analyst** - Individual stock analysis
2. **Market Researcher** - Sector and market trends  
3. **Risk Analyst** - Portfolio risk assessment

**Use**: Mention agent name to trigger specific behavior
```
User: @Stock Analyst - Analyze TSLA
User: @Risk Analyst - Assess my portfolio
```

### `skills/` Directory
**What**: Modular capabilities for agents

**Available Skills**:
- `analyze-stock-trends.md` - Technical analysis framework
- `generate-investment-insights.md` - Investment recommendations

**How to Add More Skills**:
1. Create new `.md` file in `skills/`
2. Define input parameters, analysis framework, output format
3. Add skill name to agent in `AGENTS.md`

### `prompts/` Directory  
**What**: Reusable prompt templates
**Use**: Save time on repetitive research

**Available Templates**:
- Stock Research Analysis Template
- Quick reference prompts (earnings, sector comparison, etc.)

**How to Use**:
```
Copy from prompts/stock-research-template.md
Paste into chat
Customize with specific stock symbols
```

### `mcp-config.json`
**What**: Connects to external financial data APIs
**Servers Configured**:
- Financial data (prices, fundamentals, technical data)
- Financial news (market sentiment, company news)
- External APIs (Alpha Vantage, IEX Cloud, Finnhub)

**Setup**:
1. Get API key from financial data provider
2. Set environment variable: `export FINANCIAL_API_KEY="..."`
3. AI can now query live market data

### `hooks-config.md`
**What**: Automation triggers for your workflow
**Examples**:
- Pre-research hook: Update market data
- Data collection hook: Cache stock data when saving analysis
- Validation hook: Check for disclaimers before publishing

**Implementation**: Add scripts in `scripts/` directory and configure in VS Code

### `language-models-plugins.md`
**What**: AI model selection and plugin recommendations

**Key Sections**:
- **Models**: GPT-4 (best), Claude, Gemini (budget-friendly)
- **Plugins**: Jupyter, Python, Todo Tree, CSV Editor, etc.
- **Cost Optimization**: Which model for different tasks

---

## 💡 Common Use Cases

### Use Case 1: Analyze a Stock
```
1. Open stock-research-template.md
2. Customize with stock symbol
3. Paste into Copilot chat
4. AI analyzes using Stock Analyst agent
```

### Use Case 2: Compare Multiple Stocks  
```
User: "Compare AAPL, MSFT, GOOGL for investment"
AI uses: Stock Analyst agent + analyze-stock-trends skill
Output: Side-by-side comparison with risks
```

### Use Case 3: Assess Portfolio Risk
```
User: "@Risk Analyst - Assess my portfolio: AAPL, MSFT, TSLA"
AI uses: Risk Analyst agent
Output: Volatility, correlation, concentration risk
```

### Use Case 4: Market Trend Research
```
User: "@Market Researcher - What's driving tech sector?"
AI uses: Market Researcher agent + market data (via MCP)
Output: Sector trends, economic indicators, top performers
```

---

## 🔧 Advanced Setup

### Add API Integration
Edit `mcp-config.json` with your API keys:
```json
{
  "environment": {
    "FINANCIAL_API_KEY": "your-alpha-vantage-key",
    "NEWS_API_KEY": "your-news-api-key"
  }
}
```

### Create New Skill
1. Create `skills/your-skill-name.md`
2. Follow template from existing skills:
   - Description
   - Input parameters
   - Analysis framework
   - Output format
3. Add to agents in `AGENTS.md`

### Customize Instructions
Edit `.instructions.md` to:
- Add company-specific guidelines
- Change analysis frameworks
- Add custom risk assessments
- Modify tone/style

---

## 📊 Example Workflow

```
Day 1: Research Tech Sector
├─ Use Market Researcher agent
├─ Identify top 5 candidates
└─ Generate brief on each

Day 2: Deep Dive Analysis
├─ Use Stock Analyst for top pick
├─ analyze-stock-trends skill
└─ generate-investment-insights skill

Day 3: Portfolio Review
├─ Use Risk Analyst agent  
├─ Review concentration risk
├─ Rebalance recommendations
└─ Document findings

Day 4: Monitor & Update
├─ Automated hooks fetch new data
├─ Alert if significant moves
└─ Update analysis if needed
```

---

## ✅ Checklists

### Initial Setup
- [ ] Review `.instructions.md` 
- [ ] Understand 3 agents in `AGENTS.md`
- [ ] Try a stock analysis using template
- [ ] Set environment variables for APIs

### Regular Use
- [ ] Use appropriate agent for each query
- [ ] Reference prompt templates to save time
- [ ] Document important findings
- [ ] Review recommendations periodically

### Advanced
- [ ] Set up API integrations (MCP)
- [ ] Create custom hooks for automation
- [ ] Add new skills as needed
- [ ] Optimize model selection by use case

---

## 📝 Important Disclaimers

⚠️ **This is for Educational Purposes**

- **Not financial advice** - Consult a professional advisor
- **Past performance ≠ Future results**
- **Always include risk assessment** with any recommendation
- **Verify data sources** before making decisions
- **Combine with other analysis** - Don't rely solely on AI

---

## 🤔 FAQ

**Q: How do I make the AI give better analysis?**
A: Edit `.instructions.md` to add more specific frameworks and constraints.

**Q: Can I use a different AI model?**
A: Yes, change model in `language-models-plugins.md` or in chat settings.

**Q: How do I get real-time stock data?**
A: Configure MCP with a financial API in `mcp-config.json`.

**Q: Can I add more agents?**
A: Yes, add new agents to `AGENTS.md` with their own skills.

---

## 📚 Next Steps

1. **Try the Stock Analyst**: Use the research template for a real stock
2. **Explore Market Data**: Configure MCP for live data access  
3. **Build Custom Skills**: Create skills for your specific analysis needs
4. **Set Up Automation**: Configure hooks for routine tasks
5. **Iterate & Improve**: Refine based on results and feedback

---

**Ready to start researching?** Pick a stock and use the Stock Analyst agent! 📈
