# Docker Compose Example

A fully functional example using ContainrBot in a `docker-compose.yaml` file in Docker is:

```
services:
  containrbot:
    image: ghcr.io/josolanes/containrbot/containrbot:latest
    environment:
      CHATBOT: discord
      CONTAINRBOTAPI_BASEURL: "http://containrbotapi:8080/"
    secrets:
      - bot-token
          
  containrbotapi:
    image: ghcr.io/josolanes/containrbot/containrbotapi:latest
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      ORCHESTRATOR: docker
      CONTAINER_LIST: "[{\"FriendlyName\": \"hello\", \"ContainerName\": \"hello-world\", \"Namespace\": \"\"}]"
      
  hello-world:
    container_name: hello-world
    image: nginx

secrets:
  bot-token:
    file: ./bot-token.txt
# ./bot-token.txt will contain your chat platform token
# In this example, it would be in the same path as your docker-compose.yaml
```

This will deploy:
* ContainrBot
* ContainrBotApi
* nginx as a hello-world app that ContainrBotApi will interact with by name `hello`

### Configuration Explained
#### ContainrBot
* `CHATBOT` indicates discord will be the chat service used
* `CONTAINRBOTAPI_BASEURL` value means ContainrBot will use Docker service name for ContainrBotApi for network routing through Docker
* Secret `bot-token` points to a file `bot-token.txt` with the Discord token for the chat bot
 
#### ContainrBotApi
* `ORCHESTRATOR` indicates docker will be the container orchestrator used
* `CONTAINER_LIST` value is a JSON array with single item to interact with the hello-world nginx container:
  * `hello` is the FriendlyName, or what would be used in the ContainrBot chatbot
  * `hello-world` is the ContainerName, or how ContainrBotApi knows how to find the container in Docker
  * Namespace is left empty (can also be omitted completely) as Namespace isn't required for Docker