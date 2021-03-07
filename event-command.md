# `!event` - Create an Event

> **Note:** This command can only be used by:
> - Server owners
> - Or users with administrative permissions on the server
> - Or users with the role `SpellBot Admin` (capitalization matters)

This command will help you create online events for your players. If you want, you can run this command from a channel that only event runners have access to.

Events are created from a list of player pairings such as from a pairings sheet. A pairings sheet is usually a csv (comma separated values) file stored on your computer. For example:

```csv
player1discord, player2discord
amy, adam
jonathan, jacob
bryan, maggie
jaq, kelly
```

The first line is the header line. In this example there's two columns. The column names don't matter. You could also have three columns if you wanted to create three player games, or four columns if you wanted to create four player games.

Each row after that lists the players who should be paired against each other. The names here **must be their Discord usernames**. The players will need to be on your server to participate in the event. SpellBot will warn you if they are not.

Now for example I am going to create an event with just one pairing in it. Not a very exciting event, I know! I've created a csv file called `example pairings.csv` on my desktop. To upload it to SpellBot I will drag and drop it into the Discord window. You should see a dialog popup like this:

![upload](https://user-images.githubusercontent.com/1903876/110255360-1add0f80-7f48-11eb-9374-12e8cd33240c.png)

In the space where Discord says that you can add a comment you will now type your SpellBot `!event` command. In this command you will tell SpellBot what the column names are for your pairing sheet. You can also add [tags](lfg-command#tags) as well as an optional message to players in the same manner as done in the [`!game` command](game-command).

For my example, here is the command I will enter:

![begin-command](https://user-images.githubusercontent.com/1903876/110255504-fc2b4880-7f48-11eb-827d-bc35ebd6b8b1.png)

Then hit the `Upload` button. Don't worry, the event won't start immediately. You'll have a chance to review things and make sure everything looks good before the games start. If everything is good, SpellBot will respond with a message like this:

![event-ready](https://user-images.githubusercontent.com/1903876/110255547-309f0480-7f49-11eb-9777-cc2f14bcade4.png)

You'll notice that each event has an identifier just like games do. In my example we created event `238`. You'll need this identifier to start the event. The message SpellBot sends you will tell you exactly how to start the event. In this example I just need to run `!begin 238`. Let's do that now.

![event-begin](https://user-images.githubusercontent.com/1903876/110255650-a7d49880-7f49-11eb-8a35-2c725f8a1f29.png)

SpellBot will go through each pairing and create the SpellTable games for those players. In this case there's just one pairing so only one game was created. Notice that the messages that SpellBot sends here are very similar (actually they're exactly the same!) as the responses you'd get from using the [`!game` command](game-command). You'll see the game identifier, SpellTable link, spectator link, and a list of players who have been notified.

Your players will be notified by Direct Message and will see a post from SpellBot like this:

![event-begin-dm](https://user-images.githubusercontent.com/1903876/110255730-0f8ae380-7f4a-11eb-9674-c820a5e2086b.png)






