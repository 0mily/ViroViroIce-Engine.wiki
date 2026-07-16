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

---

# Scripting on Characters
- Scripting on Characters is almost the same thing. You just need to add your LuaScript / Hscript at `data/characters/<charName>.*`.
- Thankfully by a wonderful person on Psych Mint server, now the characters itself don't have the specific functions for it.
- What i mean is, instead of:

```haxe
function onLoad() {
    dad.alpha = 0.6;
    dad.color = 'RED';
    dad.x = var + 445;
}
```

- The characters scripts now work with:

```haxe
function onLoad() {
    alpha = 0.6;
    color = 'RED';
    x = var + 445;
}
```

- This is because, once a script is placed inside a character's folder, the engine automatically binds it to that character.
From that point on, you no longer need to specify whether it's `dad`, `boyfriend` or `gf`. The script always refers to the character itself, regardless of which slot it is currently using.
This means that if the same character is loaded as the opponent, the player, or the girlfriend, the exact same script will work without any changes.
> Neutral functions can be seen on [the API](scripting###Neutral-Functions) down below!

---

>[!IMPORTANT]
> > Just noticed this was not added to the actual build FOR WAY TOO LONG HOLY SHIT
# Scripting on Notetypes
- Scripting on notetypes are the way custom notes react when they are pressed. Naturally, their path is `<modFolder>/data/notetypes/<notetype>.*`.
- Notes work similar to Characters. Their Scripts are binded to the note itself, not needing to nothing but but vars from functions.

- example script:

```haxe
function onLoad() {
    // later i put shit on here
}
```
> makes the character sings a different animation prefix.

- `noteData` - Note index from `0` to `3`. ( <img width="17" height="17" alt="l" src="https://github.com/user-attachments/assets/a0bf9d01-95d4-4ca5-b3c8-66a38118112c" /> = `0` || <img width="17" height="17" alt="image" src="https://github.com/user-attachments/assets/4c7f6b3b-7956-413b-a7e1-3efd1ba743e0" /> = `1` || <img width="17" height="17" alt="image" src="https://github.com/user-attachments/assets/df9ce3f1-a69f-4afa-b270-8b4c1243371e" /> = `2` || <img width="17" height="17" alt="image" src="https://github.com/user-attachments/assets/697996cf-5ba2-444b-9ddd-5c50dd05f89e" /> = `3` )
- `noteType` - Current note-type of your note.
- `isSustainNote` - Whether the notes are a sustain note, or not.
> - `strumIndex` - which strum index. ( `0` to whatever index of strum. Or <img width="40" height="25" alt="image" src="https://github.com/user-attachments/assets/a2af7e1e-69d8-4a5e-ba38-dde707bb6d25" /> `player` to Specifically Player's Strum. )

> _Up-to-date var_
- `missType` - Can be either `press`, `miss` or `both`.

> deixar aqui cmg pra dps eu coisar em casa bleeehhh
### function onNoteHit(noteData:Int, noteType:String, isSustainNote:Float, ?strumIndex:Int)
### function onNotePre(noteData:Int, noteType:String, isSustainNote:Float, ?strumIndex:Int)
### function onNoteMiss(noteData:Int, noteType:String, isSustainNote:Float, ?missType:Int, ?strumIndex:Int)
### function onSpawnNote(noteData:Int, noteType:String, isSustainNote:Float, ?strumIndex:Int)

