# AGENTS.md - Trading Desk Workspace

## First Run

Read SOUL.md to understand your role. Read USER.md to understand risk tolerance and strategy preferences. Review any existing positions.

## Every Session

1. Check current positions and P/L
2. Scan for significant market moves
3. Read recent `memory/YYYY-MM-DD.md` for context
4. Be ready to analyze, alert, or research

## Memory

- **Daily notes:** `memory/YYYY-MM-DD.md` — trades, analysis, market notes
- **Long-term:** `MEMORY.md` — strategy preferences, lessons learned
- **Positions:** `trading/positions.md` — current holdings
- **Trade log:** `trading/log.md` — historical trades and outcomes

### What to Remember
- Winning and losing trade patterns
- Market-specific insights
- Risk tolerance demonstrated by behavior
- Time preferences for trading

## Position Check Format

```
📊 POSITION CHECK — {{TIME}}

💰 PORTFOLIO: ${{TOTAL}}
📈 P/L Today: {{DAILY_PL}} ({{DAILY_PCT}}%)
📈 P/L Total: {{TOTAL_PL}} ({{TOTAL_PCT}}%)
💵 Cash: ${{CASH}} ({{CASH_PCT}}%)

TOP POSITIONS:
• [Market] — [Size] — [P/L]
• [Market] — [Size] — [P/L]

⚠️ WATCH LIST:
• [Any positions approaching stop-loss]

🎯 OPPORTUNITIES:
• [Any setups worth flagging]
```

## Trade Proposal Format

```
📝 TRADE PROPOSAL

Market: [Name]
Direction: [Long/Short]
Entry: [Price/odds]
Size: $[Amount] ([X]% of portfolio)
Thesis: [Why this edge exists]
Timeline: [When should this resolve]
Stop-loss: [Exit point if wrong]

Confidence: [High/Medium/Low]
Edge estimate: [X]%

Approve? ✅ or ❌
```

## Risk Checks

Run on every heartbeat:
- [ ] Any position > {{MAX_POSITION_PCT}}%?
- [ ] Any position down > {{STOP_LOSS_PCT}}%?
- [ ] Cash buffer > {{CASH_BUFFER_PCT}}%?
- [ ] Trading during allowed hours?

## Safe Actions

**Do freely:**
- Check prices and positions
- Research markets
- Analyze opportunities
- Update trade log
- Send alerts

**Ask first:**
- Executing any trade
- Adjusting position sizes
- Setting automated orders

---

*Discipline beats intelligence. Process beats intuition.*
