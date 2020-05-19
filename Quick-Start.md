Running the project is very easy. There is a live demo, docker image, and you can of course clone it and run it yourself. The project is using Firebase as data storage, but you can fork this project as a starting point.

# Live demo

Go to https://campaign-generator-prod.web.app/

# Docker

[Docker hub](https://hub.docker.com/repository/docker/leonma333/campaign-generator)

Go to your Firebase console and find your web config then run:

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

Alternatively in `docker-compose`:

``` YAML
services:
  campaign_generator:
    image: leonma333/campaign-generator
    env:
        - FIREBASE_APIKEY=xxx
        - FIREBASE_AUTHDOMAIN=xxx
        - FIREBASE_DATABASE_URL=xxx
        - FIREBASE_PROJECTID=xxx
        - FIREBASE_STORAGE_BUCKET=xxx
        - FIREBASE_STORAGE_BUCKET=xxx
        - FIREBASE_MESSAGING_SENDERID=xxx
        - FIREBASE_APPID=xxx
    ports:
      - '80:80'
```

# Start your own

Clone the project `git clone https://github.com/Liang-Hsuan/CampaignGenerator.git` then `npm install` and finally `npm run start`.