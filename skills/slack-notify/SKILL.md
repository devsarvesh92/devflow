---
name: slack-notify
description: Use when deciding whether to send a Slack notification, choosing the right channel or DM, and structuring the message content
---

# Slack Notify

## Overview

Send focused, actionable Slack messages at the right moments. Don't over-notify — each message should require the reader to do something or know something that changes their behavior.

**REQUIRED SUB-SKILL:** Use `slack:slack-messaging` for message formatting (mrkdwn syntax, blocks, attachments).

## When to Send

**Send when:**
- Task or feature is complete → notify stakeholders
- PR is ready for review → notify reviewer(s)
- You're blocked on someone else → DM them directly
- Deployment completed or failed → notify the team channel
- Something breaks in production → alert immediately

**Do NOT send when:**
- Work is in progress (no update needed mid-task)
- You already sent a message about this event
- The information is available in GitHub/Jira and no action is needed

One message per logical event. No "just checking in" messages.

## Where to Send

| Situation | Where |
|-----------|-------|
| Personal update / blocked on person | DM the individual |
| PR ready for review | DM the reviewer OR PR review channel |
| Feature shipped | Team channel |
| Production incident | Incident channel (not DM) |
| Follow-up to existing thread | Reply in thread |

## Message Structure

```
[Context] What was I working on?
[Action] What happened / what did I do?
[Next step] What do I need, or what should the reader do?
```

Example:
```
✅ *auth service PR is ready for review*
Adds OAuth2 Google login — replaces email/password for external users.
PR: <https://github.com/org/repo/pull/42|#42 feat(auth): add OAuth2 login>
@teammate Please review when you get a chance.
```

## Sending via Slack Plugin

```
Use slack:slack-messaging to format the message, then send via the Slack MCP tool.
```

Typical flow:
1. Compose message with `slack:slack-messaging` guidance
2. Identify correct channel or DM recipient
3. Send using the Slack tool
4. If reply to existing thread: use `thread_ts` parameter

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Sending multiple messages for one event | Batch into one message |
| Vague: "FYI the thing is done" | Specific: what's done, link, next action |
| Tagging @channel for personal updates | DM or targeted tag only |
| No link to PR/issue/artifact | Always include links to relevant work |
| Posting in wrong channel | Check channel purpose before posting |
