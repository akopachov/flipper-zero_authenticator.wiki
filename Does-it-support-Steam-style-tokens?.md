## **YES!**

### TL;DR

Use this CLI command to add Steam tokens: `totp add token_name -a steam -d 5 -e base64`

### Details

Steam has special token format which contains 5 alpha-numeric characters.

Flipper Authenticator support this type of tokens. To add such a token it is necessary to pick `Steam` algorithm and `5`-character length whenever you are adding new token.

Keep in mind that by default Flipper Authenticator expects you to provide any secret as Base-32 encoded string, while Steam token typically Base64-encoded. Just in case if you are using CLI to add new token, there is no need to manually convert it, instead just add `-e base64` option to your CLI command, it will force Authenticator app to read your token as Base64-encoded string.