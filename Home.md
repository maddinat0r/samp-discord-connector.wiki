Welcome to the samp-discord-connector wiki!

## Addressing a few common misconceptions:

- Discord IDs are too large to fit inside pawn's 32-bit integers. Discord IDs must be provided as strings and converted to DCC integers through the DCC_Get* functions. The plugin stores the real IDs internally, your script will only contain the indexes for each of those.
- There is no need for a separate private message function. You can use DCC_User tagged IDs in place of DCC_Channel when sending a message in order to send a private message to a user, long as the given user and server settings allow it.

## Reference
* [Natives](Natives)
* [Callbacks](Callbacks)

(( Work in progress ))