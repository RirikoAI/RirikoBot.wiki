## Deploying to Render
Render is a cloud platform that simplifies application deployment, that includes deploying Ririko AI. They have made it so easy to deploy that all it takes is you clicking the button below and inserting into few text fields and you'll be up in no time.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https%3A%2F%2Fgithub.com%2FRirikoAI%2FRirikoBot)

## Configurations needed:
![image](https://github.com/user-attachments/assets/eddcc6e9-1927-4be8-b039-d8811d741acf)
1. Blueprint Name: Your own app name
2. Branch: Keep it to Master
3. DISCORD_BOT_TOKEN: Get it from Discord developers portal, Settings > Bot > Token
4. DISCORD_APPLICATION_ID: Get it from Settings > General Information > Application ID
5. BOT_OWNER_ID: Your Discord user ID, so the bot knows you're the owner
6. AI_SERVICE_TYPE (Optional): Insert `google_ai`. We recommend trying Google AI since they offer free AI models
7. AI_SERVICE_API_KEY (Optional): Get the api key here: https://aistudio.google.com/apikey
8. AI_SERVICE_DEFAULT_MODEL (Optional): For google_ai, use gemini-2.0-flash

That's it! Click on the "Deploy Blueprint" to deploy Ririko AI on Render. The build process will take some time. Be patience, relax and get a cup of tea or something.

## Estimated Cost:
![image](https://github.com/user-attachments/assets/0d891ff8-8729-48a8-93a1-4cfbfc227721)

Breakdowns:
1. Services: the Ririko AI application itself, it will run 24/7 as a "service", so we have to use the **_Starter_** plan that costs $7
2. Disks: we'll use 1GB persistent disk for the sqlite database so we don't lose our data on every upgrades in the future, costs about $0.25

## Note about AI
You can sign up for Google AI here and get the API key: https://aistudio.google.com/apikey. Then you can use the `gemini-2.0-flash` for free, and it requires no billing information too.

If you want to use some other AI providers, [read more here](https://github.com/RirikoAI/RirikoBot/blob/master/src/ai/README.md).