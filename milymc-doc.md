
<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip to unslop the old one, Which is PRETTY outdated.</p>
<p align="center"><a href="https://github.com/0mily/ViroViroIce-Engine/wiki/MilyMC-ITM-(Modcharts)">Click Here</a>.</p>


---
---
---



<p align="center"><img width="1002" height="557" alt="mily mc itm v4.0" src="https://github.com/user-attachments/assets/e2a62ecf-95eb-44b1-971d-cf9395323572" />


<p align="center"><b>A powerful Modcharting tool developed in Lua, tailored specifically to simplify <a href="https://ninja-muffin24.itch.io/funkin">Friday Night Funkin'</a>... Modcharting. Huh...</b></p>

---

## What is Mily MC ITM?

- [**Mily MC ITM**](https://github.com/xdshiho/ViroViroIce/wiki/Modcharts/) _(short for Mily Modcharting: Into the Music)_ is a modcharting tool for [Friday Night Funkin'](https://ninja-muffin24.itch.io/funkin), developed using the [Psych Engine Lua API](https://gamebanana.com/mods/309789) and specifically designed for [ViroViroIce engine](https://github.com/0mily/ViroViroIce-Engine).

> * Easy and Newbie friendly
> * 90+ Modifiers to play with
> * Support for custom modifiers<sup>[[1]](https://github.com/0mily/ViroViroIce-Engine/wiki/MilyMC-ITM-(Modcharts)#modifiers-customizados-)</sup>

## How to use Mily MC?

- You need to first setup your script. MilyMC is a backend that runs in both Hscript and LuaScript. So before anything, it's really important to read [scripting](scripting) tab first to learn the basics.

### Lua example:
```lua
function onLoad()
    setMC('drunk', 0.5, 'ply'); -- set "drunk" modchart to player.
    setStrum('y', -50); -- transform all strums Y position in -50. (ogPos = ogPos - 50)

    easeQueueMC({64, 80}, 'drunk', 0.5, 'quadOut', 'opp'); -- queue the modchart to opponent.
end
```
### Hscript example
```haxe
function onLoad() {
    MilyMC.setMC('drunk', 0.5, 'ply'); // set "drunk" modchart to player.
    MilyMC.setStrum('y', -50); // transform all strums Y position in -50. (ogPos = ogPos - 50)

    MilyMC.easeQueueMC([64, 80], 'drunk', 0.5, 'quadOut', 'opp'); // queue the modchart to opponent.
}
```
> ALL functions on Hscript starts with `MilyMC.` before any function. And of course, uses `[]` instead of `{}`.

## Functions
- MilyMC has two groups of functions. The **MCs** and The **Strums**.
> MC stands for `Modchart` and uses all the modifiers.
> Strum is used for change a base property of the lanes/receptors. (such as `x`, `y`, `z`, `scale`, `angle` and `alpha`.)

| Function | Example | What it does. |
| --- | --- | --- |
| **setMC(name, value, target?, tag?)** | `setMC('drunk', 0.6, 'all', 'nice_tag')` | Sets the Modchart value immediately. |
| **easeMC(name, value, time, ease, target?, tag?)** | `easeMC('mini', 0.5, 8, 'quadInOut', 'ply')` | Interpolates (tweens) the modifier from its current value to the target value over time (in steps). |
| **removeMC(tag, target?)** | `removeMC('nice_tag', 'opp')` | Cancels the action associated with a tag and restores its default value. |
| **setQueueMC(step, name, value, target?, tag?)** | `setQueueMC(64, 'flip', 1, 'ply', 'flip64')` | Schedules a `setMC` to happen at a specific absolute step in the song. |
| **easeQueueMC(stepRange, name, value, ease, target?, tag?)** | `easeQueueMC([64, 80], 'drunk', 1, 'quadInOut')` | Schedules an interpolation (tween) to happen between two absolute steps. |
| **removeQueueMC(step, tag, target?)** | `removeQueueMC(128, 'flip64')` | Schedules the removal of a tag at an absolute step. |
| **setStrum(option, value, target?, tag?)** | `setStrum('x', 100, 'ply', 'moveX')` | Directly alters a base property of the lanes/receptors (`x`, `y`, `z`, `alpha`, `angle`, `scale`). |
| **easeStrum(option, value, time, ease, target?, tag?)** | `easeStrum('alpha', 0, 4, 'sineOut', 'opp')` | Interpolates a strum property over time. |
| **setQueueStrum(step, option, value, target?, tag?)** | `setQueueStrum(32, 'y', -80, 'ply')` | Schedules a strum alteration for a specific absolute step. |
| **easeQueueStrum(stepRange, option, value, ease, target?, tag?)** | `easeQueueStrum([96, 112], 'angle', 360, 'cubeInOut')` | Schedules the interpolation of a strum property between two steps. |
| **kickMC(name, value, endValue, time, ease, target?, tag?)** | `kickMC('beatKick', 1, 0, 4, 'cubeOut', 'ply')` | Sets a value immediately and tweens to an end value over time (useful for impacts and pulses). |
| **defineMC(name, callbacks)** | `defineMC('myX', { default: 0, note: function... })` | Creates a custom modifier using a function or an object with specific callbacks. |
| **removeCustomMC(name)** | `removeCustomMC('myX')` | Removes a custom modifier definition and calls its destroy function if present. |

