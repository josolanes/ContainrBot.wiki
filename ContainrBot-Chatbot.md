# What Is The ContainrBot Chatbot?

The ContainrBot chatbot is how users interact with ContainrBot via the configured chat service (Discord, Slack, etc.).

# Discord Setup

## Retrieving a Bot Token

To retrieve a Discord bot token, please follow the directions from the Discord .NET library we use, NetCord. [Step 1: Setting Up Your Discord Bot on the Discord Developer Portal](https://netcord.dev/guides/getting-started/making-a-bot.html?tabs=generic-host#step-1-setting-up-your-discord-bot-on-the-discord-developer-portal) provides guidance for retrieving a Discord bot token to be used in the `bot-token` secret

## ContainrBot Configuration

The following environment variables are supported by the Discord integration:

| Name | Required | Description |
|------|----------|-------------|
| CHATBOT | Yes | The chat service the chatbot should use (`Discord`, `Slack`, etc.) |
| CONTAINRBOTAPI_BASEURL | Yes | The internal address to your ContainrBotApi instance (`http://containrbotapi:8080/` or otherwise) |

The following secret is required:

| Name | Required | Description |
|------|----------|-------------|
| bot-token | Yes | The token the ContainrBot chatbot will use to access the chat service |

## Example docker-compose.yaml:
```yaml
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

# Slack Setup

## Chatbot setup
1. Create a [Slack App](https://api.slack.com/apps) from scratch
    1. Go to Settings -> Basic Information -> App-Level Tokens
    2. Generate a token with scope `connections:write` to enable WebSocket support
2. Enable Socket Mode
    1. Go to Settings -> Socket Mode
    2. Toggle `Enable Socket Mode` to On
3. Configure Permissions and Subscriptions
    1. Go to Features -> OAuth & Permissions
    2. Add the following Bot Token Scopes:
        1. `app_mentions:read` to receive mentions
        2. `channels:join` to join channels
        3. `chat:write` to send messages
    3. Go to Features -> Slash Commands
        1. Create New Command with Name of `/containr` or what you'd like to use to activate the bot
4. Install App and Get Tokens
    1. Go to OAuth & Permissions and click Install to Workspace. Select your workspace
    2. Copy the Bot User OAuth Token (`xorb-...`) to be used in the `bot-token` secret

## ContainrBot Configuration

The following environment variables are supported by the Slack integration:

| Name | Required | Description |
|------|----------|-------------|
| CHATBOT | Yes | The chat service the chatbot should use (`Discord`, `Slack`, etc.) |
| CONTAINRBOTAPI_BASEURL | Yes | The internal address to your ContainrBotApi instance (`http://containrbotapi:8080/` or otherwise) |

The following secret is required:

| Name | Required | Description |
|------|----------|-------------|
| bot-token | Yes | The token the ContainrBot chatbot will use to access the chat service |

## Example docker-compose.yaml:
```yaml
services:
  containrbot:
    image: ghcr.io/josolanes/containrbot/containrbot:latest
    environment:
      CHATBOT: slack
      CONTAINRBOTAPI_BASEURL: containerbotapi
    secrets:
      - bot-token

secrets:
  bot-token:
    file: ./bot-token.txt
# ./bot-token.txt will contain your chat platform token
# In this example, it would be in the same path as your docker-compose.yaml
```

# Haven Setup

## Chatbot setup
To setup your chatbot in Haven, follow the directions in the [Haven.DotNet](https://github.com/josolanes/Haven.DotNet#haven-bot-setup), the library used in `ContainrBot` for interacting with Haven.

NOTE: Haven also requires a callback url to function so you will also need to expose your ContainrBot instance. This is detailed in the Haven directions linked above

## ContainrBot Configuration

The following environment variables are supported by the Haven integration:

| Name | Required | Description |
|------|----------|-------------|
| CHATBOT | Yes | The chat service the chatbot should use (`Discord`, `Slack`, etc.) |
| CONTAINRBOTAPI_BASEURL | Yes | The internal address to your ContainrBotApi instance (`http://containrbotapi:8080/` or otherwise) |
| CHAT_SERVICE_URL | Yes | Your Haven instance's URL |

The following secrets are supported:

| Name | Required | Description |
|------|----------|-------------|
| bot-token | Yes | The token the ContainrBot chatbot will use to access the chat service |
| bot-webhook-secret | No | A webhook secret to support HMAC verification for Haven callback requests. This must match the value in Haven -> Settings -> Admin -> Bots -> Manage Bots -> [Your Bot] -> Callback Secret |

## Example docker-compose.yaml:
```yaml
services:
  containrbot:
    image: ghcr.io/josolanes/containrbot/containrbot:latest
    environment:
      CHATBOT: haven
      CONTAINRBOTAPI_BASEURL: "http://containrbotapi:8080/"
      CHAT_SERVICE_URL: "https://for-testing-change.me"
    secrets:
      - bot-token
      - bot-webhook-secret

secrets:
  bot-token:
    file: ./bot-token.txt
  bot-webhook-secret:
    file: ./bot-webhook-secret.txt
# ./bot-token.txt will contain your chat platform token
# ./bot-webhook-secret.txt will contain your webhook secret for secure callback support
# In this example, they would be in the same path as your docker-compose.yaml
```