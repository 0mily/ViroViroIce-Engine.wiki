<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip. Sorry if it take too long to finish, we are working on it.</p>

> [!IMPORTANT]
> This is made for Mily's dev build / future commits. Most of stuff here still not available for everyone.

---
---
---


# Organizing Lists

- Organizing lists are simple. Each thing has it's own. All the lists are made with `.hxp` or `.toml` with the name of "list.<extension>.

## Example from Vslice modpack on **Characters** section:

```haxe
var list = {
    none: [],
    bfs: [
        "bf", "bf-car", "bf-christmas", "bf-pixel", "bf-gf", "bf-bro"
    ],
    gfs: [
        "gf", "gf-car", "gf-christmas", "gf-pixel", "gf-tank", "gf-bro"
    ],
    picos: [
        "pico", "pico-blazin", "pico-car (predict)", "pico-christmas", "pico-pixel", "pico-nene"
    ],
    nenes: [
        "nene", "nene-car", "nene-christmas", "nene-pixel", "nene-tank"
    ],
    week1: ["dad"],
    week2: ["spooky", "monster"],
    week4: ["mom-car", "mom"],
    week5: ["parents", "monster-christmas"],
    week6: ["senpai", "senpai-angry", "spirit"],
    week7: ["tankman", "gf-pico"],
    weekend1: ["darnell", "darnell-blazin"],
    collab1: [
        "sakura", "yunjin", "kazuha", "chaewon", "eunchae"
    ],
    week8: ["bro"]
};
```