# @miiraheart's config

## Prerequisites

- [ ] [Raycast](https://www.raycast.com/)
- [ ] [Keyboard Maestro](https://www.keyboardmaestro.com/)
- [ ] [Bartender](https://www.macbartender.com/) or [Barbee](https://apps.apple.com/us/app/barbee-hide-menu-bar-items/id1548711022?mt=12)
- [ ] LeaderKey

## Leader Key
I have ZSA Voyager keyboard and I have set up a dedicated key to launch LeaderKey, if you want to check out my layout here is the [link](https://configure.zsa.io/voyager/layouts/DRoX7/latest/0), but otherwise you can setup up a trigger key with Karabiner Elements like mentioned in the other configs. 

<img width="540" alt="image" src="https://github.com/user-attachments/assets/f6f1919c-7aff-484e-8294-ef80ec5409ff" />

And on LeaderKey : 

<img  width="300" height="auto" alt="image" src="https://github.com/user-attachments/assets/7096d40a-4971-4d3c-b4c0-98e70fba597d" />


## LeaderKey Config
I use a lot of keyboard shortcuts so I managed to use LeaderKey to be the trigger for those too using Raycast and [Keyboard Shortcut Sequences](https://www.raycast.com/HelloImSteven/keyboard-shortcut-sequences) extension. You just create the keyboard shortcut with the extension :


<img  width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/5e4f343c-ab79-4ae1-8cd9-417cf3dc00e9" />


and since there is no copy deeplink in the menu, you can try to create a quicklink for it and it will give you the deeplink and then you can `esc` and delete the draft. 


<img  width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/a5ec65be-e589-4b87-b388-1462e6e5b2ce" />


<img  width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/a8e7c33b-68ce-42bf-9b3e-9d5b94dd4965" />



I have also made, through Keyboard Maestro, a macro that triggers opening LeaderKey Settings, using Bartender or Barbee and assign a shortcut for Leaderkey and then simulate opening the Preferences with `cmd+,`. Then trigger the macro with Raycast's extension [Keyboard Maestro - List Macros](https://www.raycast.com/eluce2/list-keyboard-maestro-macros). 


On Bartender : 


<img  width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/3f51a1cb-71df-4bdc-83ad-109d0f53163b" />


And on Keyboard Maestro : 


<img  width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/0f8f745a-4cf4-4449-8748-47c40750de1d" />

Through Create Script Command on Raycast, I have created the following script : 

```
osascript -e 'do shell script "open \"raycast://extensions/eluce2/list-keyboard-maestro-macros/list?arguments=%7B%22name%22%3A%22Open%20LeaderKey%20Settings%22%7D\""' -e 'delay 0.5' -e 'tell application "System Events" to keystroke return'
```
 
and that's it, when I do `[leader][x]`, it opens LeaderKey settings and I can quickly add a new action. 

I use it also to open Settings preferences like Displays, Keyboards, or trigger a script to use my iPad's screen. I use it to manage yabai and my skhdrc file.

Here is my config file : 


```
{
  "type" : "group",
  "actions" : [
    {
      "type" : "application",
      "value" : "/Applications/Ghostty.app",
      "key" : "t"
    },
    {
      "key" : "b",
      "actions" : [
        {
          "value" : "/Applications/Brave Browser.app",
          "type" : "application",
          "key" : "b"
        },
        {
          "value" : "raycast://extensions/ron-myers/brave/new-tab",
          "key" : "n",
          "type" : "url"
        },
        {
          "type" : "url",
          "value" : "raycast://extensions/ron-myers/brave/search-tab",
          "key" : "t"
        },
        {
          "type" : "url",
          "key" : "h",
          "value" : "raycast://extensions/ron-myers/brave/search-history"
        }
      ],
      "type" : "group"
    },
    {
      "key" : "v",
      "actions" : [
        {
          "type" : "application",
          "value" : "/Applications/Oryx.app",
          "key" : "o"
        },
        {
          "value" : "/Applications/keymapp.app",
          "type" : "application",
          "key" : "k"
        }
      ],
      "type" : "group"
    },
    {
      "actions" : [
        {
          "key" : "f",
          "type" : "application",
          "value" : "/System/Library/CoreServices/Finder.app"
        },
        {
          "value" : "/System/Applications/App Store.app",
          "type" : "application",
          "key" : "a"
        },
        {
          "value" : "/Applications/Bitwarden.app",
          "type" : "application",
          "key" : "b"
        },
        {
          "key" : "c",
          "type" : "application",
          "value" : "/Applications/Setapp/Calendars.app"
        },
        {
          "type" : "application",
          "value" : "/Applications/ClickUp.app",
          "key" : "u"
        },
        {
          "key" : "d",
          "value" : "/Applications/Discord.app",
          "type" : "application"
        },
        {
          "value" : "/System/Applications/Messages.app",
          "key" : "i",
          "type" : "application"
        },
        {
          "key" : "n",
          "type" : "application",
          "value" : "/Applications/Notion.app"
        },
        {
          "key" : "m",
          "value" : "/Applications/Proton Mail.app",
          "type" : "application"
        },
        {
          "type" : "application",
          "value" : "/Applications/ProtonVPN.app",
          "key" : "v"
        },
        {
          "key" : "t",
          "value" : "/Applications/Setapp/TypingMind.app",
          "type" : "application"
        },
        {
          "key" : "s",
          "actions" : [
            {
              "key" : "a",
              "type" : "application",
              "value" : "/Applications/Setapp.app"
            },
            {
              "type" : "application",
              "key" : "s",
              "value" : "/Applications/Spotify.app"
            },
            {
              "key" : "t",
              "value" : "/Applications/Setapp/Session.app",
              "type" : "application"
            }
          ],
          "type" : "group"
        },
        {
          "key" : "r",
          "type" : "application",
          "value" : "/Applications/Raycast.app"
        },
        {
          "value" : "/Applications/Keyboard Maestro.app",
          "type" : "application",
          "key" : "k"
        },
        {
          "type" : "application",
          "key" : "x",
          "value" : "/Applications/Visual Studio Code.app"
        }
      ],
      "key" : "a",
      "type" : "group"
    },
    {
      "actions" : [
        {
          "value" : "raycast://extensions/raycast/navigation/switch-windows",
          "key" : "w",
          "type" : "url"
        },
        {
          "type" : "url",
          "value" : "raycast://extensions/mackopes/quit-applications/index",
          "key" : "q"
        },
        {
          "key" : "a",
          "value" : "raycast://extensions/raycast/system/toggle-system-appearance",
          "type" : "url"
        },
        {
          "type" : "application",
          "key" : "m",
          "value" : "/System/Applications/Mission Control.app"
        },
        {
          "value" : "/System/Applications/System Settings.app",
          "key" : "x",
          "type" : "application"
        },
        {
          "type" : "command",
          "value" : "open x-apple.systempreferences:com.apple.Displays-Settings.extension",
          "key" : "d"
        },
        {
          "key" : "e",
          "value" : "raycast://script-commands/toggle-ipad-screen",
          "type" : "url"
        },
        {
          "value" : "open \"x-apple.systempreferences:com.apple.preference.keyboard?Shortcuts\"",
          "key" : "k",
          "type" : "command"
        }
      ],
      "type" : "group",
      "key" : "s"
    },
    {
      "actions" : [
        {
          "type" : "url",
          "value" : "raycast://extensions/HelloImSteven/keyboard-shortcut-sequences/run-shortcut-sequence?arguments=%7B%22sequenceName%22%3A%221piece%20-%20Window%20List%22%7D",
          "key" : "l"
        },
        {
          "value" : "raycast://extensions/HelloImSteven/keyboard-shortcut-sequences/run-shortcut-sequence?arguments=%7B%22sequenceName%22%3A%221piece%20-%20Desktop%20Windows%20list%22%7D",
          "key" : "d",
          "type" : "url"
        },
        {
          "type" : "url",
          "key" : "m",
          "value" : "raycast://extensions/HelloImSteven/keyboard-shortcut-sequences/run-shortcut-sequence?arguments=%7B%22sequenceName%22%3A%221piece%20-%20Window%20Manager%20Menu%22%7D"
        }
      ],
      "key" : "w",
      "type" : "group"
    },
    {
      "key" : "o",
      "type" : "group",
      "actions" : [
        {
          "type" : "folder",
          "value" : "/Users/miira/Documents",
          "key" : "d"
        },
        {
          "type" : "folder",
          "value" : "/Users/miira/Downloads",
          "key" : "w"
        },
        {
          "key" : "k",
          "type" : "folder",
          "value" : "/Users/miira/Desktop"
        },
        {
          "value" : "/Applications",
          "key" : "a",
          "type" : "folder"
        },
        {
          "type" : "folder",
          "value" : "/Users/miira/.config",
          "key" : "c"
        },
        {
          "type" : "folder",
          "value" : "/Users/miira",
          "key" : "h"
        },
        {
          "key" : "s",
          "type" : "url",
          "value" : "raycast://extensions/asubbotin/shell/index?arguments=%7B%22command%22%3A%22vim%20%7E%2F.config%2Fskhd%2Fskhdrc%22%7D"
        }
      ]
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%221%22%7D",
      "key" : "1",
      "type" : "url"
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%222%22%7D",
      "key" : "2",
      "type" : "url"
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%223%22%7D",
      "type" : "url",
      "key" : "3"
    },
    {
      "type" : "url",
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%224%22%7D",
      "key" : "4"
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%225%22%7D",
      "type" : "url",
      "key" : "5"
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/focus-space?arguments=%7B%22spaceIndex%22%3A%226%22%7D",
      "type" : "url",
      "key" : "6"
    },
    {
      "type" : "url",
      "key" : "l",
      "value" : "raycast://extensions/krzysztoff1/yabai/windows-list-current-space"
    },
    {
      "type" : "url",
      "value" : "raycast://extensions/krzysztoff1/yabai/create-space-and-focus",
      "key" : "c"
    },
    {
      "value" : "raycast://extensions/krzysztoff1/yabai/destroy-space",
      "key" : "d",
      "type" : "url"
    },
    {
      "key" : "x",
      "type" : "url",
      "value" : "raycast://script-commands/show-leaderkey-settings"
    },
    {
      "key" : "y",
      "type" : "group",
      "actions" : [
        {
          "key" : "s",
          "type" : "url",
          "value" : "raycast://extensions/HelloImSteven/keyboard-shortcut-sequences/run-shortcut-sequence?arguments=%7B%22sequenceName%22%3A%22Enable%20Stackline%22%7D"
        }
      ]
    }
  ]
}
```