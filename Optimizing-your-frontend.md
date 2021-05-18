I spend a good amount of time optimizing my frontend and making sure everything looks good, so I'd like to share my experience on that topic here. Obviously, everything I say is super subjective and everyone will feel different about it.

Just so we're on the same page here: When I'm talking about >frontend< I'm mainly talking about Discord messages and a map. I have no idea how Telegram works.

# Tools

For Discord notifications I highly recommend [Poracle](https://github.com/KartulUdus/PoracleJS) - it's very actively maintained by very competent and cool people. It has every single feature you'd ever want and even more. There's also [PoracleWeb](https://github.com/bbdoc/PoracleWeb) that gives you and your users an interface to set up alarms.

Alternatively, you could use [PokeAlarm](https://github.com/pokealarm/pokealarm), [WhMgr (RDM only)](https://github.com/versx/WhMgr) or [WDR (also just RDM)](https://github.com/PartTimeJS/WDR)

As a map I use [PMSF](https://github.com/pmsf/pmsf), but [RocketMAD (mad only)](https://github.com/cecpk/RocketMAD) and [MapJS (rdm only)](https://github.com/WatWowMap/MapJS) are also great options.

There's also [ReactMap](https://github.com/WatWowMap/ReactMap) coming up which looks very promising.

# Webhook DTS

The single most important part of your frontend: Good looking Discord notifications. Most of the time, this is the main form of "connection" between your users and MAD data, so having informative and good looking templates is very important.

## Understanding Discord messages

There are two ways messages can be sent on Discord: Through webhooks and bot accounts. The main difference is that webhooks can have unique avatars and usernames. Since webhooks offer more styling options, I recommend using this form of message.

## Embeds

I'm sure you already know what embeds are. They allow a bunch of styling options you wouldn't be able to use in a normal message.

#### Helpful links
- [Embed Visualizer](https://leovoel.github.io/embed-visualizer/) (not very maintained but gets the job done)
- [Webhook message limits](https://birdie0.github.io/discord-webhooks-guide/other/field_limits.html)
- [Official Embed documentation](https://discord.com/developers/docs/resources/channel#embed-object)

