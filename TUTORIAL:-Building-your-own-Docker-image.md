### Using docker-compose.yml
This is only meant for development tasks. It is recommended to use the prebuilt image [here](https://github.com/RirikoAI/RirikoBot)

Copy the `docker-compose.example.yml` into `docker-compose.yml`. Edit the `docker-compose.yml` file to set your environment variables:

```yaml
environment:
  - NODE_ENV=production
  - APP_PORT=3000
  - DISCORD_BOT_TOKEN=your_discord_bot_token  # Replace with your actual token
  - DISCORD_APPLICATION_ID=your_discord_application_id  # Replace with your actual ID
  - DEFAULT_PREFIX=!
  - DATABASE_TYPE=better-sqlite3
  - DATABASE_NAME=/app/data/ririko.db
```

Then run the commands below to install and start Ririko AI:

```bash
# Build and start the container
$ docker compose up -d

# View logs
$ docker compose logs -f

# To stop the Ririko AI container
$ docker compose down
```

### Publishing the Docker Image

When publishing the Docker image to a registry (like Docker Hub, GitHub Container Registry, etc.), it's important to ensure that no sensitive information is included in the image. The Dockerfile and .dockerignore have been configured to exclude .env files from the build context.

To publish the image:

1. Build the image:
```bash
$ docker build -t your-username/ririko-bot:latest .
```

2. Push the image to a registry:
```bash
$ docker login
$ docker push your-username/ririko-bot:latest
```

3. When deploying the image, provide the environment variables as shown in Option 2 above.

This approach ensures that sensitive information like your Discord bot token is never stored in the image itself, making it safe to publish and share.
