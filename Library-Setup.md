First of all, this library requires LuaSec, I will instructions on how to add it later.

### Configuring the library:

1. Create a new app at [Discord Developer Dashboard](https://discordapp.com/developers/applications/me)
2. Create a bot user in the created app.
3. In the library, Create `Discord/config.lua`.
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