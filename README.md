# Agent Skills

A collection of skills for AI coding agents. Skills are packaged instructions and scripts that extend agent capabilities.

Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available Skills

### telegram-bot-development

Develops and deploys Telegram bots using grammY, Vercel, Vercel Postgres, and Drizzle ORM. Handles commands, middleware, reactions, and hybrid deployment (Long Polling for local, Webhooks for Vercel).

**Use when:**
- Setting up a new Telegram bot project
- Adding bot features like commands, reactions, or file handling
- Configuring deployment for Vercel (Webhooks) while keeping local development easy (Long Polling)
- Structuring a large codebase using grammY Composers
- Integrating Vercel Postgres with Drizzle ORM for bot persistence

**Categories covered:**
- Project Structure & Scaling (Modular architecture with Composers)
- Database Integration (Drizzle ORM & Vercel Postgres)
- Deployment Strategy (Hybrid: Long Polling vs Webhooks)
- Message Handling (Filtering, Formatting, Quoting)
- Command Management (Arguments, Deep Linking, Scopes)
- Middleware Architecture (Global vs Specific handlers)
- File & Media Handling (InputFile, file_id optimization, downloads)
- Error Handling (Error boundaries, BotError, GrammyError)
- Message Reactions (Sending/Receiving, Inspection & Diffing)

## Installation

```bash
npx add-skill kpripper/telegram-grammy-vercel-skills
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Create a new Telegram bot with grammY and Vercel
```
```
Add a persistent session using Vercel Postgres to my bot
```
```
Configure webhooks for Vercel deployment
```

## License

MIT
