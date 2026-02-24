# OpenClaw Templates

Pre-built Clawdbot configurations for common use cases.

## Templates

| Template | Description | Skills Required |
|----------|-------------|-----------------|
| `executive-assistant` | AI Chief of Staff | gog, weather, rememberall |
| `content-creator` | AI Writing Partner | wordpress, bird, web_search, youtube-transcript |
| `trading-desk` | AI Market Analyst | polymarket, web_search, simmer |
| `research-assistant` | AI Literature Partner | web_search, web_fetch, memory-tiering |
| `home-manager` | AI Household Coordinator | gog, weather, rememberall |
| `developer-companion` | AI Coding Partner | github, coding-agent |

## Template Structure

Each template folder contains:

```
template-name/
├── SOUL.md          # Personality and identity
├── AGENTS.md        # Workspace rules and behaviors
├── HEARTBEAT.md     # Proactive check routines
├── USER.md          # User profile template
├── IDENTITY.md      # Bot identity template
├── TOOLS.md         # Required integrations
├── crons.json       # Scheduled jobs
├── skills.txt       # Required skills list
└── variables.json   # Customization options
```

## Variables

Templates use `{{VARIABLE}}` placeholders that get replaced during setup:

| Variable | Description | Example |
|----------|-------------|---------|
| `{{NAME}}` | Bot's name | "Atlas" |
| `{{USER_NAME}}` | User's name | "Dr. Kavner" |
| `{{CHANNEL}}` | Messaging channel | "whatsapp" |
| `{{TIMEZONE}}` | User's timezone | "America/New_York" |
| `{{LOCATION}}` | Location for weather | "New York, NY" |
| `{{MORNING_TIME}}` | Briefing time | "06:00" |
| `{{EVENING_TIME}}` | EOD summary time | "18:00" |
| `{{QUIET_START}}` | Quiet hours start | "22:00" |
| `{{QUIET_END}}` | Quiet hours end | "07:00" |
| `{{PERSONALITY_*}}` | Personality flags | PROFESSIONAL, FRIENDLY, WITTY |

## Setup Flow

1. Customer selects template
2. Customer fills customization form (name, personality, times, integrations)
3. System replaces variables in template files
4. System generates cron jobs from crons.json
5. System installs required skills
6. Customer connects messaging channel
7. Bot introduces itself and confirms setup

## Pricing Tiers (Managed Hosting)

| Tier | Price | Support |
|------|-------|---------|
| Starter | $97/mo | Community Discord |
| Pro | $197/mo | Email (48h) |
| Business | $497/mo | Priority Email + Onboarding Call |
| Enterprise | $1,500+/mo | Premium Support |

**Need hands-on help?** Strategy calls with Dr. Kavner starting at $300

## Landing Page

See `landing-page/copy.md` for website copy.

## TODO

- [ ] Complete all 6 template configs
- [ ] Build customization form
- [ ] Create setup scripts
- [ ] Build landing page
- [ ] Set up Stripe checkout
- [ ] Create setup guide documentation
