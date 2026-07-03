
<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip to unslop the old one. But fear not, the old one still pretty okay to use.</p>
<p align="center"><a href="https://github.com/0mily/ViroViroIce-Engine/wiki/MilyMC-ITM-(Modcharts)">Click Here</a>.</p>


---
---
---




<p align="center"><img width="1002" height="557" alt="mily mc itm v3-3" src="https://github.com/user-attachments/assets/230d5d74-51dc-4878-8a37-0f78e7318e96" />

<p align="center"><b>A powerful Modcharting tool developed in Lua, tailored specifically to simplify <a href="https://ninja-muffin24.itch.io/funkin">Friday Night Funkin'</a>... Modcharting. Huh...</b></p>

---

## What is Mily MC ITM?

- [**Mily MC ITM**](https://github.com/xdshiho/ViroViroIce/wiki/Modcharts/) _(short for Mily Modcharting: Into the Music)_ is a modcharting tool for [Friday Night Funkin'](https://ninja-muffin24.itch.io/funkin), developed using the [Psych Engine Lua API](https://gamebanana.com/mods/309789) and specifically designed for [ViroViroIce engine](https://github.com/0mily/ViroViroIce-Engine).

> * Easy and Newbie friendly
> * 40+ Modifiers to play with
> * Support for custom modifiers<sup>[[1]](https://github.com/0mily/ViroViroIce-Engine/wiki/MilyMC-ITM-(Modcharts)#modifiers-customizados-)</sup>

## Setuping your Modchart

>[!WARNING]
> > Everything said at this topic is supposed to change in a not-so-distant future. As you can see, we are currently working in a way to script modcharts not only at `modchart.lua` files using functions like `function milymc.create()` into your scripts. Also doing the same thing to Hscript. But for now, enjoy how it is for now!

---
---
---

- To start Setting up your modchart, make sure to have the **Modchart** setting active on Options. Then, you will need to make a script file inside your song's folder. Just like this:

```txt
<modFolder>/songs/<song-name>/modchart.lua
```
> - The engine can only read `modchart.lua` as a modchart file. Otherwise, if the file cannot be found or has any Syntax errors, the engine will trace the error.

- Now, after doing all that, the file will be working just fine inside the song.

---

# How to Use it

- Despise it's difference, the file works normally just like a Script file. Go to [the Scripting Wiki](scripting) to understand more about it.

---


## Variables

- those here are all the target Strings you will use. Each one means something.

>[!IMPORTANT]
> > Keep in mind that after the UI change, This part will be changed only to `"strum<Float:Number>"` or the Both sides thing that will turn into `"all"`. So no more `MyDick_Strum` that for some reason don't use strings!!! It will be more easy and also better for songs with more than one Strum.
> > The lanes will work by it's number order. So if opp side is `0-3` and player is `4-7`. If another strum is created between them, Player will not be `4-7` anymore. Being actually changed to `8-11` to be better to read. I hope it don't sounds confusing. It wont, wait for it :3

| Var Name | ⌖ |
|---|---|
| `BF_Strum` / `"bf"` / `"player"` | Player's Strum. |
| `DAD_Strum` / `"dad"` / `"opponent"` | Opponent's Strum. |
| `Strum_Gen` / `"gen"` / `"all"` / `"both"` | Both Strums. |
| `0` 'til `7` | Specific Lane. |
| `{0, 1, 2, 3}` | Specific LaneS. |

---

## Callbacks

>[!WARNING]
> > Will become outdated after UI change, being basically entirely changed to a system that can be used in more scripts.

| Original | Modchart |
|------------------|-------------|
| `function onCreate()` | `function modChartCreate()` |
| `function onCreatePost()` | `function modChartCreatePost()` |
| `function onUpdate(elapsed)` | `function modChartUpdate(elapsed)` |
| `function onUpdatePost(elapsed)` | `function modChartUpdatePost(elapsed)` |
| `function onBeatHit()` | `function modChartBeatHit()` |
| `function onStepHit()` | `function modChartStepHit()` |
| `function onSectionHit()` | `function modChartSectionHit()` |
| `function onMoveCamera(focus)` | `function modChartFocus(focus)` |
| `function goodNoteHit(id, nd, nt, sus)` | `function modChartBFNote(id, nd, nt, sus)` |
| `function opponentNoteHit(id, nd, nt, sus)` | `function modChartDADNote(id, nd, nt, sus)` |
| `function goodNoteHitPre(id, nd, nt, sus)` | `function modChartBFNotePre(id, nd, nt, sus)` |
| `function opponentNoteHitPre(id, nd, nt, sus)` | `function modChartDADNotePre(id, nd, nt, sus)` |
| `function noteMiss(id, nd, nt, sus)` | `function modChartMiss(id, nd, nt, sus)` |
| `function noteMissPress(id, nd, nt, sus)` | `function modChartMissPress(id, nd, nt, sus)` |
| `function onSongStart()` | `function modChartSongStart()` |


