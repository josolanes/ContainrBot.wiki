# What Is The ContainrBot Chatbot?

The ContainrBot chatbot is how users interact with ContainrBot via the configured chat service (Discord, etc.).

# Configuration

The following environment variables are supported by the ContainrBot chatbot:

| Name | Required | Description |
|------|----------|-------------|
| CHATBOT | Yes | The chat service the chatbot should use (Discord, etc.) |
| CONTAINRBOTAPI_BASEURL | Yes | The internal address to your ContainrBotApi instance |

The following secret is required:

| Name | Required | Description |
|------|----------|-------------|
| bot-token | Yes | The token the ContainrBot chatbot will use to access the chat service |

## Retrieving a Discord Bot Token

To retrieve a Discord bot token, please follow the directions from the Discord .NET library we use, NetCord. [Step 1: Setting Up Your Discord Bot on the Discord Developer Portal](https://netcord.dev/guides/getting-started/making-a-bot.html?tabs=generic-host#step-1-setting-up-your-discord-bot-on-the-discord-developer-portal) provides guidance for retrieving a Discord bot token.

# Example docker-compose.yaml:
```
services:
  containrbot:
    image: ghcr.io/josolanes/containrbot/containrbot:latest
    environment:
      CHATBOT: discord
      CONTAINRBOTAPI_BASEURL: containerbotapi
    secrets:
      - bot-token

secrets:
  bot-token:
    file: ./bot-token.txt
# ./bot-token.txt will contain your chat platform token
# In this example, it would be in the same path as your docker-compose.yaml
```