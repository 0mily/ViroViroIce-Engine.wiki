<p align="center"><img width="200" height="151" alt="weepoh" src="https://github.com/user-attachments/assets/cada5e4a-5907-45ac-862d-e0d429f62e5f" /></p>


<p align="center">This page is still wip. Sorry if it take too long to finish, we are working on it.</p>

---
---
---

```mermaid
flowchart LR
    %% ROOT
    ROOT[(Your Mod)] --> FONTS[fonts]
    ROOT --> SOUNDS[sounds]
    ROOT --> IMAGES[images]
    ROOT --> DATA[data]
    ROOT --> MUSIC[music]

    %% SOUNDS (Cleaned up, showing only main structure)
    SOUNDS --> S_GEN(general)
    SOUNDS --> S_GAME(game)
    SOUNDS --> S_UN(unused)
    SOUNDS --> S_ED(editors)

    %% IMAGES
    IMAGES --> I_CHRS(chrs)
    IMAGES --> I_GAME(game)
    IMAGES --> I_MENU(menus)

    I_GAME --> I_G_ICONS(icons)
    I_G_ICONS ==> I_G_I_BF[bf.png]@{shape: card}
    I_G_ICONS ==> I_G_I_DAD[dad.png]@{shape: card}
    I_G_ICONS ==> I_G_I_GF[gf.png]@{shape: card}

    I_GAME --> I_G_DIAL(dialogue)
    I_G_DIAL --> I_G_D_PICO(pico)
    I_G_D_PICO ==> I_G_D_P_J[chr.json]@{shape: card}
    I_G_D_PICO ==> I_G_D_P_H[chr.hxc]@{shape: card}
    I_G_D_PICO --> I_G_D_P_S(sprites)

    I_G_DIAL --> I_G_D_GF(gf)
    I_G_D_GF ==> I_G_D_G_J[chr.json]@{shape: card}
    I_G_D_GF ==> I_G_D_G_H[chr.hxc]@{shape: card}
    I_G_D_GF --> I_G_D_G_S(sprites)

    I_G_DIAL --> I_G_D_BF(bf)
    I_G_D_BF ==> I_G_D_B_J[chr.json]@{shape: card}
    I_G_D_BF ==> I_G_D_B_H[chr.hxc]@{shape: card}
    I_G_D_BF --> I_G_D_B_S(sprites)

    I_GAME --> I_G_NOTE(noteskins)
    I_G_NOTE --> I_G_N_HOLD(holdsplashes)
    I_G_NOTE --> I_G_N_SPLASH(splashes)
    I_G_NOTE --> I_G_N_NOTES(notes)

    I_GAME --> I_G_UI(ui)
    I_G_UI --> I_G_U_HUD(HUD)
    I_G_U_HUD --> I_G_U_H_BASE(base)
    I_G_U_HUD --> I_G_U_H_OTHER(otherExample)

    I_MENU --> I_M_STORY(storymenu)
    I_M_STORY --> I_M_S_LEV(levels)
    I_M_STORY --> I_M_S_DIFF(diff)
    I_M_STORY --> I_M_S_STORY(story)
    
    I_M_S_STORY --> I_M_S_S_BGS(bgs)
    I_M_S_STORY --> I_M_S_S_CHRS(chrs)

    I_M_S_S_CHRS --> I_M_S_S_C_DAD(dad)
    I_M_S_S_C_DAD ==> I_M_S_S_C_D_H[chr.hxc]@{shape: card}
    I_M_S_S_C_DAD --> I_M_S_S_C_D_S(sprites)

    I_M_S_S_CHRS --> I_M_S_S_C_GF(gf)
    I_M_S_S_C_GF ==> I_M_S_S_C_G_H[chr.hxc]@{shape: card}
    I_M_S_S_C_GF --> I_M_S_S_C_G_S(sprites)

    I_M_S_S_CHRS --> I_M_S_S_C_BF(bf)
    I_M_S_S_C_BF ==> I_M_S_S_C_B_H[chr.hxc]@{shape: card}
    I_M_S_S_C_BF --> I_M_S_S_C_B_S(sprites)

    %% DATA
    DATA --> D_SUB(substates)
    DATA --> D_STA(states)
    DATA --> D_STG(stages)
    DATA --> D_SCR(scripts)
    DATA --> D_NOT(notetypes)
    DATA --> D_LEV(levels)
    DATA --> D_EVE(events)
    DATA --> D_CHR(chrs)

    %% MUSIC (Deep paths kept only where .hxc scripts existed)
    MUSIC --> M_GAME(game)
    MUSIC --> M_EDIT(editors)
    MUSIC --> M_MENU(menus)

    M_GAME --> M_G_PAUSE(pause)
    M_GAME --> M_G_GO(gameover)

    M_G_GO --> M_G_GO_PICO(pico)
    M_G_GO_PICO --> M_G_GO_P_SCR(scripts)
    M_G_GO_P_SCR ==> M_G_GO_P_S_SLOP[SlopScript.hxc]@{shape: card}

    M_G_GO_PICO --> M_G_GO_P_PIX(pixel)
    M_G_GO_P_PIX --> M_G_GO_P_P_SCR(scripts)
    M_G_GO_P_P_SCR ==> M_G_GO_P_P_S_SLOP[SlopScript.hxc]@{shape: card}
```