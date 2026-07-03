<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip. Sorry if it take too long to finish, we are working on it.</p>

---
---
---

<img width="750" height="250" alt="1000014992" src="https://github.com/user-attachments/assets/915b43ef-444d-4594-93f7-2b8f6d2ca912" />

# About
- This section is entirely about the scripting feature of the engine. Highly modified from Psych Engine's system.

    As you may have seen, the engine supports scripting in `.lua` and `.hxc`. The paths are almost quite the same and essentially, works by the same.

# Scripting on Songs
- Scripting on songs is quite simple. You just need to add your LuaScript / Hscript at `<ModFolder>/songs/<songName>/`. Then, it should work normally.
- All the callbacks and functions work perfectly at song scripts.

- An example of a working Script for a song:

```haxe
function onMoveCamera(target:String)
{
    if (target == 'boyfriend' || target == 'player') {
        cameraZoom(0.83, 4, 'elasticInOut', 'nll');
    } else if (target == 'dad' || target == 'opponent') {
        cameraZoom(0.75, 4, 'elasticInOut', 'nll');
    }
}
```
> This script basically changes the camera zoom depending on who is focused.

# Scripting on Characters
- Scripting on Characters is almost the same thing. You just need to add your LuaScript / Hscript at `data/characters/<charName>.script`.
- Thankfully by a wonderful person on Psych Mint server, now the characters itself don't have the specific functions for it.
- What i mean is, instead of:

```haxe
    dad.alpha = 0.6;
    dad.color = 'RED';
    dad.x = var + 445;
```

- The characters scripts now work with:

```haxe
    alpha = 0.6;
    color = 'RED';
    x = var + 445;
```

- This is because, once a script is placed inside a character's folder, the engine automatically binds it to that character.
From that point on, you no longer need to specify whether it's `dad`, `boyfriend` or `gf`. The script always refers to the character itself, regardless of which slot it is currently using.
This means that if the same character is loaded as the opponent, the player, or the girlfriend, the exact same script will work without any changes.
> Neutral functions can be seen on [the API](scripting###Neutral-Functions) down below!