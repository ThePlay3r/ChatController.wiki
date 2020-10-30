# Configuration Usage
###### Here you can find examples of formating stuff in configuration.
<details>
 <summary> Navigation</summary>

**|** [`Groups`](#groups) <br>
**|** [`Broadcasts`](#broadcasts)
</details>

----
### Groups
```yaml
groups:
 # Here you can setup chat formats, assign permission "chatcontroller.groups.<name of group>" for players to have access to it.
 # You can use Minimessage Components and PlaceholderAPI Placeholders
 # Minimessage: https://docs.adventure.kyori.net/minimessage.html#the-components
 # PlaceholderAPI: https://www.spigotmc.org/resources/placeholderapi.6245/
 default: "<hover:show_text:'Click to send private message.'><click:suggest_command:'/msg %player_name% '>%vault_prefix% §f%player_name% %vault_suffix%</click></hover> §8> §7%message"
 # In this example, when player hovers over the message, text to click will show up, on click he will be suggested with /msg <message sender> command.
```

----
### Broadcasts
```yaml
broadcasts:
  1:
    perm: "" # Permission needed to see the broadcast, leave blank for everyone.
    sound: "CLICK" # Sound, that will be played to players, when the broadcast starts.
    message:
      enabled: true # Should we send messages to chat?
      text: # List of messages to be broadcasted.
        - ""
        - "§aBroadcast"
        - "This broadcast can see everyone!"
        - ""
    title:
      enabled: true # Should we display message on screen?
      title: ... # PLJRApi's Configuration
    actionbar:
      enabled: true # Should we display message in action bar?
      actionbar: ... # PLJRApi's Configuration```