This page will help you create a Discord bot and configure Discord Integration to use it.

Please enable the server with this plugin at least once before following the rest of this tutorial, so the config.yml and messages.yml are created. You can also configure the plugin when it's enabled and the server is on, just remember to run `/di reload`.

**Note:** Do not use tabs in **config.yml** or **messages.yml** and use spaces instead. Otherwise the config won't load

# Creating the bot
1. Go to https://discord.com/developers/applications
2. Click **New application**, choose a fitting name and click **Create**

![Create an application dialog](https://i.imgur.com/ym5dw2f.png)

3. Open the **Bot** tab. Click **Add Bot**. Confirm, when asked if you want to add a bot

![Add a bot to this app? dialog](https://i.imgur.com/Q1YNxNw.png)

4. Set the icon and name of the bot. Members of your server will be able to see them

![Build-A-Bot](https://i.imgur.com/7xoT8vZ.png)

5. Enable **Server members intent** and **Message content intent** below:

![Configuring intents](https://user-images.githubusercontent.com/29484605/177774756-812e81c2-6551-46db-a76e-05aca9e875e2.png)

6. Copy the bot token from this page and paste it in the config.yml file as the `discord-token` field, like so:
```yaml
# (...)
discord-token: PASTE.YOUR.TOKEN.HERE
# (...)
```
## Inviting the bot to your server
1. Open the **OAuth2**/**URL Genrator** tab
2. Pick `bot` and `applications.commands` in scopes

![Scopes selection](https://i.imgur.com/hVgSCKq.png)

3. In the **Bot Permissions** box, select `Administrator`. You can also manually select all the scopes the bot should have, but this might prevent the bot from working

![Bot Permissions box](https://i.imgur.com/XgBFIho.png)

4. Copy the authorization URL

![Authorization URL](https://user-images.githubusercontent.com/29484605/177810022-0d354b3f-a177-4e06-ba40-886f22da062e.png)

5. Open the URL in your browser. Pick a server to add the bot to and click **Continue**

![Connect with Discord](https://i.imgur.com/J7kZnmT.png)\
(pretend this is in English)

6. Confirm the scopes and click **Authorize**

7. Open **Server Setting**/**Roles**

8. Move the bot role to the top

![Managing roles](https://user-images.githubusercontent.com/29484605/177819031-48e2de7f-16ed-4d07-992d-197322bb5457.png)


## Configuring synced channels
1. Right click on the channel you want to sync
2. Click **Copy Link** (you can also click **Copy ID**, if you have Developer Mode enabled)
3. Paste the ID or link in the ``chat.channels`` list
```yml
# (...)
chat:
  channels:
    - PASTE_YOUR_CHANNEL_ID_OR_LINK_HERE
# (...)
```
4. Repeat for every channel you want to sync

## Configuring Webhooks
You need to create webhooks in order for the Minecraft chat messages to be shown on Discord
1. Click **Edit channel** on the channel you want to receive Minecraft messages on
2. Click on the **Integrations** tab and click **View Webhooks**

![View Webhooks](https://i.imgur.com/0paN2Wq.png)

3. Click **New Webhook**
4. Pick the channel
5. Pick a name and icon

![Capitan Hook](https://i.imgur.com/onTB5fY.png)

6. Click **Copy Webhook URL**
7. Paste the webook in the `chat.webhooks` list
```yaml
# (...)
chat:
  channels:
    - 814059044134322189
  webhooks:
    - https://discord.com/api/webhooks/839784039262191627/IYYJo-lXjiyNopEYUwuBAFThIsiSfaKeUTLCgsechCy-31bpkItTeNSSab7iEsA7xDD
# (...)
```
8. Repeat for every channel you want to add
9. If your server is set to offline mode (cracked), set `chat.avatar.offline-mode` to `true`

***
Finally you can type `/di reload`. You should see this message: **Discord Integration connected**

