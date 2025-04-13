# Sequential Left + Right Command

I use left + right shift to replace caps lock for [superkey](https://superkey.app), so mikker's left + right command is the leader key for me. But I prefer ozkatz's implementation, where keys can be pressed sequentially rather than simultaneously. This JSON merges the two so that command keys can be pressed sequentially. See [ozkatz's Config](https://github.com/mikker/LeaderKey.app/wiki/@ozkatz's-Config) for a guide on using the JSON (note that I've used f12 though). All credit to mikker & ozkatz - I don't know JSON, I just copied them.

```json
{
    "description": "Left_Command + Right_Command -> F12",
    "manipulators": [
        {
            "from": {
                "key_code": "left_command",
                "modifiers": {
                  "mandatory": ["right_command"],
                  "optional": ["caps_lock"]
            }
            },
            "to": [
                {
                    "key_code": "f12",
                    "modifiers": ["fn"]
                }
            ],
            "type": "basic"
        },
        {
            "from": {
                "key_code": "right_command",
                "modifiers": {
                  "mandatory": ["left_command"],
                  "optional": ["caps_lock"]
            }
            },
            "to": [
                {
                    "key_code": "f12",
                    "modifiers": ["fn"]
                }
            ],
            "type": "basic"
        }
    ]
}
```