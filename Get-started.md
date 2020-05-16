# Live demo

Go to https://campaign-generator-prod.web.app/

# Docker

[Docker hub](https://hub.docker.com/repository/docker/leonma333/campaign-generator)

``` Bash
docker run \
-e FIREBASE_APIKEY=xxx \
-e FIREBASE_AUTHDOMAIN=xxx \
-e FIREBASE_DATABASE_URL=xxx \
-e FIREBASE_PROJECTID=xxx \
-e FIREBASE_STORAGE_BUCKET=xxx \
-e FIREBASE_MESSAGING_SENDERID=xxx \
-e FIREBASE_APPID=xxx \
-p 80:80 leonma333/campaign-generator
```

# Start your own

Clone the project `git clone https://github.com/Liang-Hsuan/CampaignGenerator.git` then `npm install` and finally `npm run start`.