A Discord bot token is used to connect to the Discord Gateway and make requests to the API without the need for a user account, more information on the use of bot accounts and user accounts in the [Discord TOS page][TOS].

## Create a Discord app

Go to [Applications Section][APPS] on the Discord Developers portal and create a new Application.

![Application Section][APPS_IMAGE]

- - -

Once you have created your application, go to the ** Bot ** section within your application and create one.

![Application Add Bot][APPS_ADD_BOT]

- - -

### Gateway Intents
Once you have the bot created it is necessary that for the correct functioning of this bot you activate the two privileged Gateway Intents.

![Application Bot Privileges][APPS_BOT_PRIVILEGES]

- - -

### You can now get the Discord bot token.

![Apps Bot Token][APPS_BOT_TOKEN]

- - - 

Now to run the bot you just have to enter the token in the JVM environment variables or by passing it as a parameter in the startup script.

```shell
$ java -jar target/AmongUsES-jar-with-dependencies.jar [DISCORD_TOKEN] [GUILD_ID]
```

[TOS]: https://discord.com/developers/docs/legal
[APPS]: https://discord.com/developers/applications

[APPS_IMAGE]: https://i.gyazo.com/22451ae71af6a679d46e9d068f7adf85.jpg
[APPS_ADD_BOT]: https://i.gyazo.com/bc7606601c6b7af58436b959e96deca9.png
[APPS_BOT_PRIVILEGES]: https://i.gyazo.com/bd2091a46d146c901ed4cc4f47d7ef67.png
[APPS_BOT_TOKEN]: https://i.gyazo.com/c6e78485a300c1e7ab9696a25ad33c48.png