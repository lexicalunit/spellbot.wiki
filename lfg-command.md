# `!lfg` - Looking For Game

This is the main command for SpellBot. When run it will either create a new pending game or put you into an available pending game. Once a pending game is full, SpellBot will start the game. Once started the players will be given a brand new [SpellTable](https://www.spelltable.com/) link to join.

<img width="586" alt="lfg" src="https://user-images.githubusercontent.com/1903876/110232714-42929000-7ed4-11eb-8792-cc56b6db7bc9.png">

Anyone who sees this pending game post will be able to join your game by reacting with a ✋ emoji. Or they can just run `!lfg` themselves and have SpellBot automatically put them into an available game.

SpellBot will only look for available games within the channel and server where you run the command. A common way to organize a Discord server is to create multiple rooms for different gaming experiences. For example you could have a channel for #casual games and a different one for #competitive games. Users who were looking to play a casual game would run their `!lfg` command in the #casual channel, and thus would never be paired up against competitive players.

Once all players have joined a pending game, SpellBot will start the game, and the game post will be updated. Players will no longer be able to join this game.

![game-started](https://user-images.githubusercontent.com/1903876/110248690-3edc2900-7f27-11eb-9785-136c2a752d2d.png)

On some servers you may also get a Discord voice channel invite that you can use to speak with your opponents. See the [`!spellbot voice` command](spellbot-voice-command) for more details.

## Troubleshooting

On some servers SpellTable links are set to private, meaning they're not shown in the publicly viewable game posts in the channel where you run you `!lfg` commands. In this case, you should look for a Direct Message from SpellBot for such details. If you do not see a message, check that you can receive Direct Messages from SpellBot. In your Discord settings for `Privacy & Safety` check that you have `Allow direct message from server members` enabled. For more details on private links, see the [`!spellbot links` command](spellbot-links-command).

![dm-settings](https://user-images.githubusercontent.com/1903876/110248949-6e3f6580-7f28-11eb-82d7-eb84d3f605e8.png)

**If many or most of SpellBot's messages look empty to you,** you will need to enable Embeds to properly view SpellBot messages. To do this go to your Discord settings for `Text & Images` and ensure that `Show website preview info from links pasted into chat` is enabled.

![link-settings](https://user-images.githubusercontent.com/1903876/110249095-3ab10b00-7f29-11eb-938f-2547049f396a.png)

**If SpellBot does not seem to react to your commands at all,** check your server and your channel permissions to ensure that SpellBot has the ability to read messages. Also check that the [active channels](spellbot-channels-command) for SpellBot is set to `All` or includes the channel you are trying to use. If your permissions look good and your active channels are configured correctly, you may have been banned by an administrator.

## Options

There are many options you can use with this command to tailor your experience.

### Joining With Friends

You can easily join a game with your friends by including them in the command. Just @mention your friends with the `!lfg` command. You can include multiple friends in one command.

<img width="646" alt="lfg-mention" src="https://user-images.githubusercontent.com/1903876/110232919-b719fe80-7ed5-11eb-8c87-718b51f17a9a.png">

### Looking for More Players

Sometimes you want to bring attention to your pending game. Maybe you just need one more person to join. You can advertise your game by just running the `!lfg` command again.

<img width="461" alt="lfg-1-more" src="https://user-images.githubusercontent.com/1903876/110233153-04e33680-7ed7-11eb-866d-2a16ec9c623c.png">

Anyone who sees this update will be able to jump to your pending game post and join it there.

### Game Size

The default game size is four. Think of game size as the number of chairs at the table. Once all the chairs have been filled with players, SpellBot will start your game. No more players will be able to join your game once all the available chairs have been taken. Use `size:2` to create a two-player game, for example. Currently SpellBot supports four, three, and two player game sizes.

<img width="621" alt="lfg-size" src="https://user-images.githubusercontent.com/1903876/110233087-85edfe00-7ed6-11eb-9846-34b5e2e46f0c.png">

### Tags

Tags start with a `~` (tilde) character. You can include up to 5 tags in your `!lfg` command. Tags are powerful and flexible. A tag can be anything you want up to 50 characters long. When you use a tag for your game, you are saying that you only want to play with others who are also looking for a similar game. For example, you could use the tag `~casual` if you were looking for a casual game. If you use a tag, then **only other players who also use the same tag in their `!lfg` command will be put into a game with you.**

One very common use for tags is picking your [Magic: The Gathering format](https://magic.wizards.com/en/game-info/gameplay/rules-and-formats/formats). SpellBot automatically knows, for example, that `~modern` games are two player games. So you don't need to tell it `size:2` when you use the `~modern` tag.

<img width="663" alt="lfg-modern" src="https://user-images.githubusercontent.com/1903876/110233402-ad45ca80-7ed8-11eb-895c-060cc0a75978.png">

### Game Note

A game note is just that, a note that you can add when you create a game. This will only be used if your `!lfg` command results in a new game post being created. If the `!lfg` command just puts you into an existing game, your note will be ignored entirely. To include a note just type it at the end of your `!lfg` command.

Unlike tags, notes provide absolutely no enforcement. Users will be able to see your note in the game post that SpellBot makes. This will help them know if they want to join your game or not.

<img width="636" alt="lfg-note" src="https://user-images.githubusercontent.com/1903876/110233629-f9453f00-7ed9-11eb-81ee-ecd2f0633588.png">

### Power Level

On some servers where the [`!power` command](power-command) is enabled, a user can set their power to a number from 1 to 10. SpellBot tries to put people into games with other players of a similar power level. The power levels of the players will be displayed on the game post.

![lfg-power](https://user-images.githubusercontent.com/1903876/110248387-a4c7b100-7f25-11eb-83b2-d11aa9058ebb.png)

### Blocked Users

If for whatever reason you do not want to be put into a game with another player, you can [`!block`](block-command) them. When you do this SpellBot will not allow you to be put into a game that they are in. Nor will it let them join a game that you are in.

### Game Expiration

Each server can configure the inactivity expiration time for a pending game. By default it is set to 30 minutes. If no activity has happened on a game for that long (no users have joined or left the game), then SpellBot will eventually delete the game automatically.

![game-expired](https://user-images.githubusercontent.com/1903876/110248576-b6f61f00-7f26-11eb-9873-b7a9fb7e971e.png)

### Queue Time

SpellBot can calculate, on average, how long you may have to wait for a game to start. This is specific to the server and the channel you are in. It is also only calculated using recent data to ensure that queue times are as relevant as possible. This means that if there is not enough recent data to calculate an average, none will be shown.

![queue-time](https://user-images.githubusercontent.com/1903876/110248551-9fb73180-7f26-11eb-9c35-5e9bafbdbacf.png)

