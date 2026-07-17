<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip. Sorry if it take too long to finish, we are working on it.</p>

> [!IMPORTANT]
> This is made for Mily's dev build / future commits. Most of stuff here still not available for everyone.

---
---
---

# Creating new Characters

- Creating new characters are quite. You first need the **SpriteSheet** or **Atlas** sprite in your `images/` folder.

> It's not NEEDED, but i HIGHLY recommend you to put your sprites on `images/chrs` or `images/characters`
 so it won't be confuse.

<p align="center"><img width="529" height="299" alt="image" src="https://github.com/user-attachments/assets/188403d7-81c0-4d9d-8b59-2aa7f669a1eb" /></p>

- **Now, inside the engine**, open the **Master Editor Menu** and select **Character Editor** Option.

<p align="center"><img width="884" height="230" alt="image" src="https://github.com/user-attachments/assets/ec65af7e-c8e0-4ffe-9322-e3b72c344012" /></p>



# Organizing Lists

>[!NOTE]
> - Decided to change this to a `.hxc` file, close to how Hscripts are made on Vslice. Doing this laterr

- Organizing lists are simple. Each thing has it's own. All the lists are made with `.hxp` or `.toml` with the name of "<\thing>List.<\extension>".
- They can be separed by categories and names. Making easier to find specific shit.

## Example from Vslice modpack on **Characters** section:

```haxe
return [
    {category: "none", names: []}, // Categories are good for scripts using it as "categoryListName" var.
    {
        category: "BFs", 
        names: ["bf", "bf-car", "bf-christmas", "bf-pixel", "bf-gf", "bf-bro"]
    },
    {
        category: "GFs", 
        names: ["gf", "gf-car", "gf-christmas", "gf-pixel", "gf-tank", "gf-bro"]
    },
    {
        category: "Picos", 
        names: ["pico", "pico-blazin", "pico-car (predict)", "pico-christmas", "pico-pixel", "pico-nene"]
    },
    {
        category: "Nenes", 
        names: ["nene", "nene-car", "nene-christmas", "nene-pixel", "nene-tank"]
    },
    {category: "Week 1", names: ["dad"]},
    {category: "Week 2", names: ["spooky", "monster"]},
    {category: "Week 4", names: ["mom-car", "mom"]},
    {category: "Week 5", names: ["parents", "monster-christmas"]},
    {category: "Week 6", names: ["senpai", "senpai-angry", "spirit"]},
    {category: "Week 7", names: ["tankman", "gf-pico"]},
    {category: "Weekend 1", names: ["darnell", "darnell-blazin"]},
    {
        category: "SP. Collab 1", 
        names: ["sakura", "yunjin", "kazuha", "chaewon", "eunchae"]
    },
    {category: "Week 8", names: ["experiment"]
    },
    {
        category: "Dead", // needs to be exactly "Dead" to the death thing reads exactly witch category is.
        names: ["bf-dead", "pico-dead", "bfPixel-dead", "picoPixel-dead", "---", "picoBomb-dead", "picoBlazin-dead", "bfFakeOut-dead"]}
];
```
> `charList.hxp` on `data/` folder.