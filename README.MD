# Telegram AI MCP Assistant

Telegram AI MCP Assistant is a Spring Boot application that connects a Telegram bot to an AI assistant powered by Spring AI and OpenAI. The bot receives messages from Telegram, sends them to the AI agent, and returns the generated answer directly to the Telegram chat.

The project also includes a separate MCP server. This server exposes simple business tools, such as employee information lookup. The main application connects to this MCP server so the AI assistant can use external tools and contextual data when answering user questions.

## Architecture

- `telegram-ai-mcp-assistant`: the main Spring Boot application.
- `TelegramBot`: listens to Telegram messages and sends back AI responses.
- `AIAgent`: Spring AI agent that calls the OpenAI model and uses available MCP tools.
- `ChatController`: HTTP test endpoint for chatting with the agent through `/chat`.
- `ai-tools-mcp-server`: separate Spring Boot module that exposes MCP tools.
- `McpTools`: sample MCP tools around employee data.

![Architecture](screens/arch.jpg)

## Features

- Telegram bot integration using `telegram.api.key`.
- AI assistant configured with the `gpt-4o` model.
- Conversation memory through Spring AI Chat Memory.
- Streamable HTTP MCP connection to `http://localhost:8989/mcp`.
- REST test endpoint: `GET /chat?query=Your question`.
- Local MCP server running on port `8989`.
- Main application running on port `8087`.

## Configuration

In `src/main/resources/application.properties`, set your credentials:

```properties
spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
telegram.api.key=YOUR_TELEGRAM_BOT_TOKEN
```

The MCP connection is already configured for the local MCP server:

```properties
spring.ai.mcp.client.streamable-http.connections.aitoolsmcp.url=http://localhost:8989/mcp
```

## How To Run

Start the MCP server first:

```bash
cd mcp-server
./mvnw spring-boot:run
```

Then start the main application in another terminal:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

## Quick Test

Once both applications are running, test the AI agent from a browser or Postman:

```text
http://localhost:8087/chat?query=Hello
```

The Telegram bot should also respond to messages sent to the bot configured with your Telegram token.

## Technologies

- Java 21
- Spring Boot 3.5.7
- Spring AI 1.1.0-M4
- OpenAI
- Telegram Bots Java API
- Spring AI MCP