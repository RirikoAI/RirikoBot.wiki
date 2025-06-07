## Deploying to Render
Render is a cloud platform that simplifies application deployment, that includes deploying Ririko AI. They have made it so easy to deploy that all it takes is you clicking the button below and set 2 configurations and you'll be up in no time.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https%3A%2F%2Fgithub.com%2FRirikoAI%2FRirikoBot)

## Configurations needed:
![image](https://github.com/user-attachments/assets/eddcc6e9-1927-4be8-b039-d8811d741acf)
1. Blueprint Name: Your own app name
2. Branch: Keep it to Master
3. DISCORD_BOT_TOKEN: Get it from Discord developers portal, Settings > Bot > Token
4. DISCORD_APPLICATION_ID: Get it from Settings > General Information > Application ID

That's it! Click on the "Deploy Blueprint" to deploy Ririko AI on Render. The build process will take some time. Be patience, relax and get a cup of tea or something.

## Estimated Cost:
![image](https://github.com/user-attachments/assets/0d891ff8-8729-48a8-93a1-4cfbfc227721)

Breakdowns:
1. Services: the Ririko AI application itself, it will run 24/7 as a "service", so we have to use the **_Starter_** plan that costs $7
2. Disks: we'll use 1GB persistent disk for the sqlite database (so we don't lose our data on every upgrades in the future), costs about $0.25
