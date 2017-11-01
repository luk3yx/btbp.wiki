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
- `000` (`PING`): A `ping` request. Clients are required to reply with a `1xx PONG`, with parameters (if any are supplied).
- `001` (`PRIVS`): This asks a bot what special privileges it has. The bot should return it in an array format (`['admin', 'mode/+o']`)
- `002` (`MODE`): This allows bots to set modes on behalf of other bots. This requires a special permission to use.
- `003` (`WHOAMI`): This returns a hostmask. It will probably be changed or removed in the future.
- `004` (`PREFIX`): This returns the bot's prefix.
- `005` (`VERSION`): Returns the bot's version in a bot-readable format.

## Response codes
Response codes normally use the same number as the commands, replacing the first `0` with a `2`.

## List of known errors
- `100`: Protocol mismatch.
- `101`: Command not found.