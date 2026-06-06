# Personal Assistant Agent

An AI-powered personal assistant built on n8n, accessible via Telegram.

## Stack
- **Interface**: Telegram
- **LLM**: GPT-4o-mini (n8n free OpenAI credits)
- **Memory**: Window Buffer (20 messages per chat, keyed by chat_id)

## Tools (all free)
| Tool | Capability | Credential |
|------|-----------|------------|
| Get Recent Emails | Read last 5 Gmail messages, supports search queries | Gmail OAuth2 |
| Send Email | Send email via Gmail (AI fills to/subject/body) | Gmail OAuth2 |
| Calculator | Math and arithmetic | None |
| Wikipedia Search | Fact and concept lookup | None |

## Coming Soon
- Google Calendar (read + create events) — needs Google Calendar OAuth2 credential
- Supabase vector memory — persistent long-term memory across sessions

## Workflow
- **n8n Workflow ID**: BzggI1A7Do7QArcG
- **n8n Instance**: https://melchizedek.app.n8n.cloud

## Setup
1. Import workflow-telegram-assistant.json into your n8n instance
2. Configure credentials:
   - Telegram Bot (BotFather token)
   - Gmail OAuth2
   - OpenAI API (or use n8n free credits)
3. Activate the workflow
4. Message your Telegram bot

## Credential Setup in n8n
| Credential | Type | Notes |
|-----------|------|-------|
| Telegram Bot | telegramApi | Create bot via @BotFather |
| Gmail account | gmailOAuth2 | Google OAuth2 |
| n8n free OpenAI API credits | openAiApi | Provided by n8n |

## Sample Interactions
- "Check my inbox" — fetches last 5 emails
- "Any unread emails from Google?" — searches is:unread from:google.com
- "Send an email to john@example.com about the meeting tomorrow"
- "What is the capital of Nigeria?" — Wikipedia lookup
- "What is 15% of 42500?" — Calculator