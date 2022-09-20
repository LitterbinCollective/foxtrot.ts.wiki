Settings can be modified using the **settings \<command\> [arg] [arg]** command.

There are not many settings at the moment and the only thing that you can
change is the prefix of the bot.

Running this without any subcommand will just list the available settings that
the user can modify.

## Subcommands

#### get \<key\>
If such a key exists it will return with the value of that key.

#### rm/remove \<key\>
If such a key exists it replaces the value of that key with no value.

#### set \<key\> \<value\>
If such a key exists it will change the value of that key.

## Example
To change the prefix to `mb!` run `~settings set prefix mb!` and to revert
back to the original prefix run `~settings remove prefix`.