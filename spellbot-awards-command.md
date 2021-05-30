# `!spellbot awards` - Configure Awards

> **Note:** This command can only be used by:
> - Server owners
> - Or users with administrative permissions on the server
> - Or users with the role `SpellBot Admin` (capitalization matters)

You must include a CSV file attachment when running this command. This is used to configure awards levels on your server. Awards are given out based on the number of games that a user has played on your server. When they reach a configured number of games, SpellBot will give them a role as an award. You can then use that role on your server to give users access to special channels or simply as bragging rights.

Users can see how many games they have played on your server by running the [`!plays` command](https://github.com/lexicalunit/spellbot/wiki/plays-command).

## Example

Let's create awards for 10, 20, and 30 repeating. So a user will get one role when they've played 10 games. Another when they've played 20. And then they'll be given a role every 30 games they play from then on. So at 30 games, 60 games, 90 games, etc. Here is what the CSV file should look like for this example.

```csv
10,First Role,Congrats! You have played 10 games!
20,Second Role,Congrats! You have played 20 games!
%30,Third Role,Congrats! You have played a multiple of 30 games!
```

**Columns**
- The first column is the number of games. If it starts with a `%` then it sets it up as a repeating awards.
- The second column is the role name on your server. **Make sure that the `@SpellBot` role is HIGHER in your server's list of roles than any role you want it to assign to people.** Bots can only assign roles that are lower on the list of roles than its own role.
- And the third column is the content of the message that you want SpellBot to DM to users when they achieve the award.

## Demo

This demo uses the CSV configuration from the example, above.

<video src="https://user-images.githubusercontent.com/1903876/120115249-afb26c00-c137-11eb-9527-a125defc34e8.mov" data-canonical-src="https://user-images.githubusercontent.com/1903876/120115249-afb26c00-c137-11eb-9527-a125defc34e8.mov" controls="controls" muted="muted" class="d-block rounded-bottom-2 width-fit" style="max-height:640px;">
</video>

