[SpellBot](https://spellbot.io/) is the [Discord](https://discord.com/) bot that helps you find other players looking to play [Magic: The Gathering](https://magic.wizards.com/en) on [SpellTable](https://www.spelltable.com/). It can also be used by event runners to help organize online events on SpellTable. To get started, just invite the bot to your server and send the message `!spellbot help`.

You can easily **[invite SpellBot to your server](https://discordapp.com/api/oauth2/authorize?client_id=725510263251402832&permissions=93265&scope=bot)** by clicking the link.

If you need help or have any issues with SpellBot please feel free to reach out to me on Twitter [@SpellBotIO](https://twitter.com/SpellBotIO), by [submitting issues or bug reports](https://github.com/lexicalunit/spellbot/issues) on GitHub, or by finding me [on the SpellTable Discord server](https://discord.gg/zXzgqMN).

# SpellBot Commands

Once you've invited the bot to your server, admins, event runners, and player will interface with the bot by running commands.

- [✋ Commands for Players](commands-for-players)
- [🎟️ Commands for Event Runners](commands-for-event-runners)
- [👑 Commands for Admins](commands-for-admins)

# Troubleshooting

On some servers SpellTable links are set to private, meaning they're not shown in the publicly viewable game posts in the channel where you run you `!lfg` commands. In this case, you should look for a Direct Message from SpellBot for such details. If you do not see a message, check that you can receive Direct Messages from SpellBot. In your Discord settings for `Privacy & Safety` check that you have `Allow direct message from server members` enabled. For more details on private links, see the [`!spellbot links` command](spellbot-links-command).

![dm-settings](https://user-images.githubusercontent.com/1903876/110248949-6e3f6580-7f28-11eb-82d7-eb84d3f605e8.png)

**If many or most of SpellBot's messages look empty to you,** you will need to enable Embeds to properly view SpellBot messages. To do this go to your Discord settings for `Text & Images` and ensure that `Show website preview info from links pasted into chat` is enabled.

![link-settings](https://user-images.githubusercontent.com/1903876/110249095-3ab10b00-7f29-11eb-938f-2547049f396a.png)

**If SpellBot does not seem to react to your commands at all,** check your server and your channel permissions to ensure that SpellBot has the ability to read messages. Also check that the [active channels](spellbot-channels-command) for SpellBot is set to `All` or includes the channel you are trying to use. If your permissions look good and your active channels are configured correctly, you may have been banned by an administrator.


