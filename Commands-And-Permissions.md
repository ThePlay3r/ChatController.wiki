# Overview

----
- [Player Commands](#player-commands)
  - [`/msg <player> <message>`](#msg-player-message)
  - [`/msgignore [player]`](#msgignore-player)
  - [`/chatconroller`](#chatcontroller)

- [Admin Commands](#admin-commands)
  - [`/amsg <player> <message>`](#amsg-player-message)
  - [`/achacontroller help`](#achatcontroller-help)
  - [`/achatconroller spy`](#achatcontroller-spy)
  - [`/achat [message]`](#achat-message)
  - [`/bc [message]`](#bc-message)

----
# Player Commands
These commands are intedned to be used by players.

----
#### `/msg <player> <message>`
**Permission**: <br>
chatcontroller.msg.use

**Description**: <br>
Sends message to player.

**Arguments**: <br>
`<player>` - Name of the player, that will receive the message. <br>
`<message>` - Message, that will be sent to player.

**Example**: <br>
`/msg 9hx Hi!`

----
#### `/msgignore [player]`
**Permission**: <br>
chatcontroller.msgignore.use <br>
chatcontroller.msgignore.use.fullignore <br>
chatcontroller.msgignore.use.player

**Description**: <br>
Adds/Removes player from ignore list or enables/disables ignoring everyone.

**Arguments**: <br>
`[player]` - Player that will be added/removed from ignore list.

**Example**: <br>
`/msgignore`
`/msgignore 9hx`

----
#### `/chatcontroller`
**Permission**: <br>
chatcontroller.help

**Description**: <br>
Sends player help to player.

**Example**: <br>
`/chatcontroller`

----
# Admin Commands
These commands are intended to be used by admins.

----
#### `/amsg <player> <message>`
**Permission**: <br>
chatcontroller.amsg.use

**Description**: <br>
Sends message to player, does bypass ignore list.

**Arguments**: <br>
`<player>` - Player that will receive the message.
`<message>` - Message, that will be sent to player.

**Example**: <br>
`/amsg 9hx Hi!`

---
#### `/achatcontroller help`
**Permission**: <br>
achatcontroller.use
achatcontroller.help

**Description**: <br>
Sends admin help to player.

**Example**: <br>
`/achatcontroller help`

----
#### `/achatcontroller spy`
**Permission**: <br>
achatcontroller.use
achatcontroller.spy

**Description**: <br>
Enables/Disables spying on player's commands.

**Example**: <br>
`/achatcontroller spy`

----
#### `/achat [message]`
**Permission**: <br>
chatcontroller.adminchat.use <br>
chatcontroller.adminchat.see *(To actually see the chat)*

**Description**: <br>
Sends message to admin chat.

**Arguments**: <br>
`[message]` - Message, that will be sent to admin chat.

**Example**: <br>
`/achat Hi guys!`

----
#### `/bc [message]`
**Permission**: <br>
chatcontroller.bc.use

**Description**: <br>
Broadcasts message to players.

**Arguments**: <br>
`[message]` - Message, that will be broadcasted.

**Example**: <br>
`/bc Good morning!`