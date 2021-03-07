# `!game` - Create a Game

> **Note:** This command can only be used by:
> - Server owners
> - Or users with administrative permissions on the server
> - Or users with the role `SpellBot Admin` (capitalization matters)

This command can be use by event runners to spin up ad-hoc games for users on their server. If you want, you can run this command from a channel that only event runners have access to.

For example, let's say you wanted to create a two player game for the users `@lexicalagain` and `@lexicalunit-discord-2`. As an admin, such as `@lexicalunit`, could run the following command.

![game-command](https://user-images.githubusercontent.com/1903876/110254189-f3377880-7f42-11eb-91ac-2c0a911c9b00.png)

Here we see that the game's reference identifier is shown (`82534`) as well as the link to the SpellTable game, the link for spectators, and the players who have been placed into the game.

The game is created immediately without any queuing. You must list **all** the players that you want to be in the game. The default size is four, but you can create games of different sizes using the `size:` option, as shown in the example screenshot.

You can also use [tags](lfg-command#tags) to assign tags to the game.

Finally you can optionally add a message from the admin to the players. At the end of the `!game` command use `msg:` to add your message. For example maybe we're starting round two of an event:

![game-msg-cmd](https://user-images.githubusercontent.com/1903876/110254488-36deb200-7f44-11eb-85c0-97c2f4b020bd.png)

The players will then see a Direct Message from SpellBot that looks like this:

![game-msg-dm](https://user-images.githubusercontent.com/1903876/110254486-36461b80-7f44-11eb-919a-fe1750c887ed.png)

