First of all, this library requires LuaSec, I will instructions on how to add it later.

### Configuring the library:

1. Create a new app at [Discord Developer Dashboard](https://discordapp.com/developers/applications/me)
2. Create a bot user in the created app.
3. In the sourcecode, Create `Discord/config.lua`.
4. Fill in the values from the bot/app page.
```lua
--LIKO-12 Discord Library Config

local conf = {}

--OAuth
conf.clientID = "Fill This"
conf.clientSecret = "Fill This"

--Bot
conf.bot_token = "Fill This"

--Other
conf.agent = "DiscordBot (https://love2d.org, 1)"

return conf
```

### Booting the bot:
To boot the bot start it like any love project, note that it doesn't have a window, so start it from a terminal to see the log.

### Adding the bot to your server:
1. Open the app/bot page.
2. Click the `Generate OAuth2 URL` button.
3. Press `copy`.
4. Paste the code into your browser and add select a server to add the bot to.
5. Click done
6. that's it !