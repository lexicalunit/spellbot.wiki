# SpellBot Commands

## ✋ Commands for Players

- [`!lfg`: Find or start up a game of Magic: The Gathering!](lfg-command)
- [`!leave`: Leave any games that you've signed up for.](leave-command)
- [`!power`: Set your current power level.](power-command)
- [`!report`: Report the results of the game you just played.](report-command)
- [`!team`: Join one of the teams available on your server.](team-command)
- [`!points`: Find out how many points you currently have.](points-command)
- [`!block`: Block other users from joining your games.](block-command)
- [`!unblock`: Unblock previously blocked users.](unblock-command)

## 🎟️ Commands for Event Runners

- [`!game`: Directly create games for the mentioned users.](game-command)
- [`!event`: Create a bunch of games all at once based on some uploaded data.](event-command)
- [`!begin`: Start an event that you previously created with `!event`.](begin-command)
- [`!export`: Export historical game data for your server.](export-command)

## 👑 Commands for Admins

These commands will help you configure SpellBot for your server.

- [`!spellbot`: This command allows admins to configure SpellBot for their server. It supports the following subcommands](spellbot-command):
  - `config`: Just show the current configuration for this server.
  - `channels`: Set the channels SpellBot is allowed to operate within.
  - `prefix`: Set the command prefix for SpellBot in text channels.
  - `links`: Set the privacy level for generated SpellTable links.
  - `spectate`: Add a spectator link to the posts SpellBot makes.
  - `expire`: Set how many minutes before games are expired due to inactivity.
  - `teams`: Sets the teams available on this server.
  - `power`: Turns the power command on or off for this server.
  - `voice`: When on, SpellBot will automatically create voice channels.
  - `tags`: Turn on or off the ability to use tags. Optionally mention specific channels.
  - `queue-time`: Turn on or off average queue time details. Optionally mention specific channels.
  - `smotd`: Set the server message of the day.
  - `cmotd`: Set the message of the day for the channel where you run it.
  - `motd`: Set the privacy level for messages of the day.
  - `size`: Sets the default game size for a specific channel.
  - `toggle-verify`: Toggles requirement of verification for a specific channel.
  - `auto-verify`: Set the channels that will trigger user auto verification.
  - `unverified-only`: Set the channels that are only for unverified users.
  - `verify-message`: Set the verification message for a specific channel.
  - `voice-category`: Set category for voice channels created by !game.
  - `stats`: Gets some statistics about SpellBot usage on your server.
  - `help`: Get detailed usage help for SpellBot.
- `!verify`: Allows moderators to verify a user on their server.
- `!unverify`: Un-verifies a user for this server.
- `!watch`: Allows moderators to watch a user on their server.
- `!unwatch`: Un-watches a user for this server.
