# Using the plugin to add POIs to your Discord bot

This is a [Tampermonkey](https://www.tampermonkey.net/) script that was originally developed by [Forte](https://github.com/pkmngots/iitc-plugins) and subsequently modified by [Sunkast](https://gist.github.com/sunkast/f38961398f91b7a31e4d29e46dd1264a) for use with an IITC map. (If you are not familiar with using IITC map for mapping out PokeStops and Gyms, I highly recommend you check out [Alfonso's PoGo Tools script](https://gitlab.com/AlfonsoML/pogo-s2/-/wikis/How-to-add-new-PoI-to-your-city). You will need to install this script first.) The original script added two links into the portal info screen to quickly copy to the clipboard the command to add the selected portal to your PokeNav POI database.

This script took the original concept further by adding support for Meowth bot and for sending the PokeNav POI command directly to your #PokeNav channel, using a Discord webhook. Building on the original concept, [tehstone](https://github.com/tehstone) did a complete re-write of the script, adding additional features for POI management, particularly for PokeNav.


## Installation
### Prerequisites
1. Ingress account so you can access the Ingress Intel maps
2. Tampermonkey extension
3. Ingress Intel Total Conversion (IITC)
4. PoGo Tools script

You can find instructions for all of these steps [here](https://gitlab.com/AlfonsoML/pogo-s2).

### Installing the plug-in
Click [here](https://github.com/typographynerd/iitc-plugins/raw/master/webhookraidbotpoicommand.user.js) to install the script in Tampermonkey.

## POI Webhook Settings
Click on **POI Webhook Settings** to bring up the configuration dialog box.

![POI Webhook Settings link](https://i.imgur.com/CymRSyL.png)


### Configuration Options
1. If needed, change prefix used for your bot commands.
2. Paste in the webhook URL for your bot channel. Check out this [page](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks?page=1) if you need help making a webhook URL for your bot command channel. *Note that webhooks will only work for the PokeNav bot.* 
3. Customize the bot name/avatar, if desired.
4. Select the bot that you are using.

![POI Webhook Configuration](https://i.imgur.com/Vatkng2.png)


## Using the Plug-in
Adding a new POI to your bot is now just a click away.
1. Make sure you have labelled the portal as a PokéStop or Gym. Mark as EX gym, if applicable.
2. Click on **Create POI Command** and the command will be sent to your PokeNav channel as a webhook or copied to the clipboard for Meowth. You will need to manually paste this command into your bot command channel, as Meowth does not accept commands from webhooks.

![Using the Plug-in](https://i.imgur.com/UXlKjyd.png)

![Discord Command](https://i.imgur.com/0QxG0oU.png)
