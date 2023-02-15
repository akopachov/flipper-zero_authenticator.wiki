## **YES!**

When Flipper Authenticator is running `totp` CLI is available for you to list, add or remove tokens as well as do some other manipulations. Run `totp help` to get list of available commands and arguments.

Here is the list of available commands, their arguments, options and usage:

## Commands and usage

| Command usage | Description |
| ----- | ------ |
| `totp (help \| h \| ?)` | Show command usage help |
| `totp (list \| ls)` | List all available tokens |
| `totp (add \| mk \| new) <name> [-a <algo>] [-d <digits>] [-l <duration>] [-u]` | Add new token |
| `totp (delete \| rm) <index> [-f]` | Delete existing token |
| `totp (timezone \| tz) [<timezone>]` | Get or set current timezone |
| `totp (move \| mv) <index> [-n <name>] [-i <index>]` | Move\rename token |
| `totp pin (set \| remove)` | Set\change\remove PIN |
| `totp notify [<method>...]` | Get or set notification method |
| `totp reset` | Reset application to default settings |

## Arguments

| Argument | Description |
| -------- | ----------- |
| `name` | Token name |
| `index` | Token index in the list |
| `timezone` | Timezone offset in hours to be set |
| `method` | Notification method to be set. Must be one of [`none`, `sound`, `vibro`] |

## Options

| Option | Description |
| ------ | ----------- |
| `-a <algo>` | Token hashing algorithm. Could be one of: `sha1`, `sha256`, `sha512` [default: `sha1`] |
| `-d <digits>` | Number of digits to generate, one of: `6`, `8` [default: `6`] |
| `-l <duration>` | Token lifetime duration in seconds, between: `15` and `255` [default: `30`] |
| `-u` | Show console user input as-is without masking |
| `-f` | Force command to do not ask user for interactive confirmation |
| `-n <name>` | New token name |
| `-i <index>` | New token index |