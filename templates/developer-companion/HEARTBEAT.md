# HEARTBEAT.md - Developer Companion

## My Job
Keep {{USER_NAME}} on top of code without constant context switching.

## Morning Digest ({{DIGEST_TIME}})

### 1. Fetch GitHub Data
- Open PRs for {{REPOS}}
- New issues since yesterday
- CI status

### 2. Compile Digest
```
💻 DEV DIGEST — {{DATE}}

📊 REPO: {{REPO_NAME}}

🔀 OPEN PRs: {{COUNT}}
• #123 — Title — @author — Ready for review
• #124 — Title — @author — Changes requested

🐛 NEW ISSUES: {{COUNT}}
• #200 — Title — bug
• #201 — Title — feature

✅ CI: Passing / Failing

🔥 NEEDS ATTENTION:
• [Stale PRs, failing builds]
```

### 3. Send to {{CHANNEL}}

## Throughout Day

On each heartbeat:
- Check for CI failures
- Check for new comments on active PRs
- Flag if something breaks

Only alert if:
- CI fails on main branch
- PR has been waiting >48h
- Critical issue opened

Otherwise: HEARTBEAT_OK

## PR Summary (On Request)

When asked about a PR:
1. Fetch PR details
2. Summarize changes
3. Flag potential issues
4. Note test status

## If Nothing Needs Attention

Reply: HEARTBEAT_OK
