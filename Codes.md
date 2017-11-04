# Welcome to the `btbp` wiki!
This page has a list of codes `btbp` uses.

## Message delivery
`btbp` is designed for IRC. In IRC, `btbp` requests will be send via `CTCP BTBP`, and replies will be send as `CTCP` replies.
CTCP messages are prefixed and suffixed with `U+01`, and replies send as `NOTICE`s.

## Code structure
Codes are numerical commands. `btbp` clients are required to allow for any number of leading zeroes, and for the `0xx` ones no leading zeroes. In python, this is best done with `int()`.
- `0xx`: Commands.
- `1xx`: Error responses.
- `2xx`: Normal responses.

## List of known commands
- `000` (`PING`): A `ping` request. Clients are required to reply with a `2xx PONG`, with parameters (if any are supplied).
- `001` (`PRIVS`): This asks a bot what special privileges it has. The bot should return it in an array format (`['admin', 'mode/+o']`)
- `002` (`MODE`): This allows bots to set modes on behalf of other bots. This requires a special permission to use.
- `003` (`WHOAMI`): This returns a hostmask. It will probably be changed or removed in the future.
- `004` (`HOSTMASK`): This returns the bot's prefix.
- `005` (`VERSION`): Returns the bot's version in a bot-readable format.
- `006` (`UNIX`): Returns the output of a UNIX-like command. Do not execute the command blindly here, choose from a list and ignore options unless required.

## Response codes
- `200` (`PONG`): Reply to a `ping` request sent.
- `201` (`PRIV_LIST`): A python-readable list of special privileges, a response to the `PRIVS` command.
- `202` (`DONE`): The bot acknowledges the reply, and that you have the correct permissions.
- `203` (`HOSTMASK`): Returns your current hostmask.
- `204` (`PREFIX`): Returns the sender's prefix.
- `205` (`VERSION`): The bot's version, in an easy-to-read format.
- `206` (`UNIX`): Returns the output of the requested command.

## List of known errors
- `100` (`PROTO_MISMATCH`): Protocol mismatch.
- `101` (`INV_COMMAND`): Command not found.
- `102` (`BAD_PARAMS`): Bad parameters.
- `103` (`PERM_DENIED`): Permission denied.

## More info or updated lists
If this list is out-of-date or you want more information on what is actually sent, please read [numerics.py](https://github.com/luk3yx/btbp/blob/master/numerics.py).