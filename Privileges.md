# Privileges
Privileges allow certain bots to do extra things. These are normally given based on hostnames or vhosts, however this is not required, and people should choose the best implementation for the bot used. This list normally has the most dangerous on the top, and least dangerous on the bottom.
## List of privileges
- `admin`: This gives a bot (or human) all the privileges, overriding any other ones.
- `mode`: Allows all mode changes on all channels.
- `mode/+b`: Allows `+b` to be set on all channels. `+b` can be replaced with any mode (the `+` or `-` is required).
- `mode@#channel`: Allows all mode changes on `#channel`.
- `mode/+b@#channel`: Allows `+b` to be set on `#channel`. `+b` can be replaced with any mode (similar to `mode/+b`).