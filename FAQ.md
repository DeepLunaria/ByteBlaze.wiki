# If you see this page, your answer is here. Read carefully before asking, or we have rights to completely ignore you, don't blame us for why this is so.

## 1. How can I config my bot's database completely? / Why I have `Invalid config [MissingKey]` error log?

Please follow this form (tested)

MongoDB
```yml
features:
  DATABASE:
    driver: "mongodb"
    config: 
      uri: "mongodb://127.0.0.1:27017/byteblaze"
```

MySQL
```yml
features:
  DATABASE:
    driver: "mysql"
    config: 
      host: "localhost"
      user: "me"
      password: "secret"
      database: "my_db"
```

JSON
```yml
features:
  DATABASE:
    driver: "json"
    config: 
      path: "./byteblaze.database.json"
```

PostgresSQL
```yml
features:
  DATABASE:
    driver: "postgres"
    config: 
      host: "localhost"
      user: "me"
      password: "secret"
      database: "my_db"
```

## 2: Why I have `Error: Used disallowed intents` error log?

Because you have message_content enabled on bot, you have 2 ways:

1: Disable message_content on the bot:
```yml
features:
  MESSAGE_CONTENT:
    enable: false
    commands: 
      enable: false
      prefix: "d!" # The prefix you want
```

2: Enable message_content on discord portal like this:
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/da3b26d8-8b37-4338-84a4-8de99dbcb5eb)

## 3: How can I invite bot to my server?
Go to discord developer portal
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/fb718506-0355-427d-9bc2-562b14078977)

Click on the bot that you want to invite, you will see something like this:
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/acb6dfda-ae0c-4f61-ad4f-03919ce8fcbc)

Click on Oauth2 tab, you will see something like this:
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/94c81187-d8b4-4a91-a4c3-572ea5b1dd3f)

Scroll down and tick all check box that same like this example:
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/ee11e933-9811-457e-93f6-cc5b0c7e12ec)
![image](https://github.com/RainyXeon/ByteBlaze/assets/86668725/47a2ab24-36e6-4c7c-9d99-d88b3ec91c41)

Click on copy button below and use that link to invite your bot to your server.

## 4: How can I use the dev version of ByteBlaze? [NOT RECOMMENDED]

The only official way to use dev version is through `git`. If you have installed git, follow all the step below:

1: Type `git reset --hard HEAD` to restore to default source

2: Type `git switch dev` to switch to dev branch

3: Remove `node_modules` folder

4: Reinstall / Rebuild the bot and enjoy.

## 5. How can I turn back to normal version of ByteBlaze?

If you have installed git, follow all the step below:

1: Type `git reset --hard HEAD` to restore to default source

2: Type `git switch main` to switch to main branch

3: Remove `node_modules` folder

4: Reinstall / Rebuild the bot and enjoy.

If you don't use git, you will have to delete all the ByteBlaze folder and install latest one

## 6. Why sometimes Spotify not working properly?

Spotify have stream restrictions, so the audio that you heard is actually from YouTube. So if the track is not available in YouTube but exist in Spotify, it can't play. This is from lavalink side