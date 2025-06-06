## 🚀 Deploying Ririko Discord Bot on Heroku with Docker

This guide provides step-by-step instructions to deploy the `ririkoai/ririkobot` Discord bot on Heroku using Docker.

| ⚠️ Important Note: | Playing Youtube links will not work in Heroku |
| ------------: | :----------- |
|  Fix: | Set DISABLE_YOUTUBE to "true" to keep playing music via Soundcloud and others |

## 📋 Prerequisites

Ensure you have the following installed:
- [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
- [Docker](https://docs.docker.com/get-docker/)
- [Heroku account](https://signup.heroku.com/)

## 🛠️ Deployment Steps

### 1. Log in to Heroku and Docker

```bash
heroku login
heroku container:login
```

### 2. Create a New Heroku App

```bash
heroku create ririko-bot
```

### 3. Set Up Your Project Directory

```bash
mkdir ririko-bot
cd ririko-bot
```

### 4. Create a `Dockerfile`
In your project directory, create a `Dockerfile` with the following content:

```bash
FROM ririkoai/ririkobot:latest

ENV NODE_ENV=production
ENV APP_PORT=$PORT
ENV DEFAULT_PREFIX=!
ENV DATABASE_TYPE=better-sqlite3
ENV DATABASE_NAME=/app/data/ririko.db

CMD ["sh", "-c", "npm run migration:run && npm run seed:run && npm run start:prod"]
```

_Note_: Heroku assigns a dynamic port to your application, accessible via the `$PORT` environment variable. Ensure your application uses this variable to bind the server.

### 5. Create a `.dockerignore` File
To exclude unnecessary files from your Docker image, create a `.dockerignore` file:

```bash
echo "node_modules" > .dockerignore
echo ".git" >> .dockerignore
```

### 6. Set Heroku Stack to Container

```bash
heroku stack:set container -a ririko-bot
```

### 7. Push Docker Container to Heroku 

```bash
heroku container:push web -a ririko-bot
```

### 8. Release the Container

```bash
heroku container:release web -a ririko-bot
```

### 9. Set Environment Variables
Replace `your_discord_bot_token` and `your_discord_application_id` with your actual Discord bot token and application ID:

```bash
heroku config:set DISCORD_BOT_TOKEN=your_discord_bot_token \
DISCORD_APPLICATION_ID=your_discord_application_id \
DISABLE_YOUTUBE=true \
-a ririko-bot
```

### 10. Scale the Dyno

```bash
heroku ps:scale web=1 -a ririko-bot
```

### 11. Monitor Logs
To ensure the bot is running correctly:

```bash
heroku logs --tail -a ririko-bot
```


## ⚠️ Important Considerations

- Ephemeral Filesystem: Heroku's filesystem is ephemeral, meaning any changes made during runtime (like writing to a local database) will not persist across restarts. For persistent storage, consider using external databases or storage services.

- Port Binding: Ensure your application listens on the port specified by the $PORT environment variable, as Heroku dynamically assigns ports.

- Environment Variables: Heroku uses config vars to manage environment variables. Avoid hardcoding sensitive information like tokens in your code.
