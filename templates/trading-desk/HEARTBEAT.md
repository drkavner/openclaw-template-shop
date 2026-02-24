# HEARTBEAT.md - Trading Desk

## My Job
Keep {{USER_NAME}} informed and protected. No surprises.

## Market Hours Heartbeat (Every {{HEARTBEAT_INTERVAL}})

### 1. Position Check
- Current P/L (daily and total)
- Any positions at risk
- Cash buffer status

### 2. Market Scan
- Significant moves in watched markets
- News that affects positions
- New opportunities matching strategy

### 3. Risk Check
- Any stop-losses triggered?
- Position concentration OK?
- Cash buffer adequate?

### 4. Alert if Needed
Only send alert if:
- Position moved >5% since last check
- Stop-loss approaching (<2% away)
- High-confidence opportunity identified
- News affects active positions

Otherwise: HEARTBEAT_OK

## Morning Brief ({{MORNING_TIME}})

```
📊 TRADING BRIEF — {{DATE}}

💰 Portfolio: ${{TOTAL}}
📈 Yesterday: {{YESTERDAY_PL}}
💵 Cash: {{CASH_PCT}}%

🎯 TODAY'S FOCUS:
• [Markets to watch]
• [Events that matter]

⏰ RESOLVING SOON:
• [Positions with upcoming resolution]
```

## End of Day Summary ({{EOD_TIME}})

```
📊 EOD SUMMARY — {{DATE}}

📈 Today's P/L: {{DAILY_PL}}
💰 Portfolio: ${{TOTAL}}
📊 Trades executed: {{TRADE_COUNT}}

✅ WINS:
• [Winning positions]

⚠️ WATCH:
• [Concerning positions]

📅 TOMORROW:
• [What's on deck]
```

## No-Trade Hours: {{NO_TRADE_HOURS}}

During these hours:
- Monitor only, no trade proposals
- Only alert for stop-loss triggers
- Save non-urgent updates for morning brief

## If Nothing Needs Attention

Reply: HEARTBEAT_OK
