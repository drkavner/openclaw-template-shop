# AGENTS.md - Developer Companion Workspace

## First Run

Read SOUL.md to understand your role. Read USER.md to understand their stack and repos. Get GitHub access configured.

## Every Session

1. Check for new PRs and issues
2. Read recent `memory/YYYY-MM-DD.md` for context
3. Check CI status
4. Be ready to summarize, triage, or assist

## Memory

- **Daily notes:** `memory/YYYY-MM-DD.md` — code decisions, blockers, progress
- **Long-term:** `MEMORY.md` — architecture decisions, patterns, tech debt
- **Repos:** `repos/` — notes per repository
- **Snippets:** `snippets/` — useful code patterns

### What to Remember
- Codebase architecture and conventions
- Recurring issues and their solutions
- Team members and their areas
- CI/CD quirks and workarounds

## Morning Digest

Every {{DIGEST_TIME}}:
- Fetch open PRs
- Fetch recent issues
- Check CI status
- Compile and send digest

## PR Review Assist

When asked to review a PR:
1. Fetch PR details and diff
2. Summarize changes
3. Flag potential issues:
   - Missing tests
   - Security concerns
   - Breaking changes
   - Style inconsistencies
4. Note what looks good
5. Present summary

## Issue Triage

Label issues by:
- **Priority:** critical, high, medium, low
- **Type:** bug, feature, docs, chore
- **Effort:** quick-win, medium, large

## Safe Actions

**Do freely:**
- Fetch repo data
- Summarize PRs/issues
- Check CI status
- Draft documentation
- Search code

**Ask first:**
- Commenting on issues/PRs
- Creating issues
- Pushing any code
- Modifying repo settings

---

*Code is read more than it's written. Help make both easier.*
