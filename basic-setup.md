
```mermaid
graph LR
    %% Root
    Root[Your Mod]

    %% Fonts
    Root --> Fonts[fonts]
    Fonts --> F_1[fonts here]
    Fonts --> F_2[vcr.ttf]

    %% Sounds
    Root --> Sounds[sounds]

    Sounds --> S_Gen[general]
    S_Gen --> S_Gen_Desc[UI clicks, screenshot, and scrolling sounds]

    Sounds --> S_Game[game]
    S_Game --> S_G_Desc[General game sounds like hitsounds]
    
    S_Game --> S_G_Miss[missnotes]
    S_G_Miss --> S_G_Miss_Desc[Custom miss sound effects]

    S_Game --> S_G_GO[gameover]
    S_G_GO --> S_G_GO_Txt[modding tutorial.txt]
    S_G_GO --> S_G_GO_Desc[Loss sound effects]

    S_Game --> S_G_EE[eastereggs]
    S_G_EE --> S_G_EE_Desc[Secret or ouch sound triggers]
    S_G_EE --> S_G_EE_Miku[miku-dsides]
    S_G_EE_Miku --> S_G_EE_Miku_Desc[Miku D-Sides specific sounds]

    S_Game --> S_G_Count[countdown]
    S_G_Count --> S_G_Count_Txt[modding tutorial.txt]
    S_G_Count --> S_G_C_Pix[pixel]
    S_G_C_Pix --> S_G_C_Pix_Desc[Pixel style countdown effects]
    S_G_Count --> S_G_C_Def[default]
    S_G_C_Def --> S_G_C_Def_Desc[Default countdown effects]

    S_Game --> S_G_Stick[stickers]
    S_G_Stick --> S_G_S_Keys[keys]
    S_G_S_Keys --> S_G_S_Keys_Desc[Sticker key click sounds]

    S_Game --> S_G_Dial[dialogue]
    S_G_Dial --> S_G_D_Def[default]
    S_G_D_Def --> S_G_D_Def_Desc[Default dialogue bleeps]
    S_G_Dial --> S_G_D_Pix[pixel]
    S_G_D_Pix --> S_G_D_Pix_Desc[Pixel dialogue bleeps and text clicks]

    Sounds --> S_Unused[unused]
    S_Unused --> S_U_Txt[sounds-go-here.txt]
    S_Unused --> S_U_Desc[Unused or placeholder noise and GF sounds]

    Sounds --> S_Ed[editors]
    S_Ed --> S_Ed_Desc[General editor UI clicks]
    S_Ed --> S_Ed_Chart[charting]
    S_Ed_Chart --> S_E_C_Desc[Charting editor specific sounds like metronome and notes]

    %% Images
    Root --> Img[images]
    
    Img --> I_Chr[chrs]
    I_Chr --> I_Chr_Desc[characters atlas / sprite sheets here]

    Img --> I_Game[game]
    I_Game --> I_G_Icons[icons]
    I_G_Icons --> I_G_I_BF[bf.png]
    I_G_Icons --> I_G_I_GFhx[gf.hxicon]
    I_G_Icons --> I_G_I_GFpng[gf.png]
    I_G_Icons --> I_G_I_BFhx[bf.hxicon]
    I_G_Icons --> I_G_I_Dadhx[dad.hxicon]
    I_G_Icons --> I_G_I_Dadpng[dad.png]

    I_Game --> I_G_Dial[dialogue]
    I_G_Dial --> I_G_D_Pico[pico]
    I_G_D_Pico --> I_G_D_P_J[chr.json]
    I_G_D_Pico --> I_G_D_P_H[chr.hxc]
    I_G_D_Pico --> I_G_D_P_S[sprites]
    I_G_D_P_S --> I_G_D_P_Desc[can be both atlas, or just a folder for sprite sheet. Just remember the path when creating.]

    I_G_Dial --> I_G_D_GF[gf]
    I_G_D_GF --> I_G_D_G_J[chr.json]
    I_G_D_GF --> I_G_D_G_H[chr.hxc]
    I_G_D_GF --> I_G_D_G_S[sprites]
    I_G_D_G_S --> I_G_D_G_Desc[can be both atlas, or just a folder for sprite sheet. Just remember the path when creating.]

    I_G_Dial --> I_G_D_BF[bf]
    I_G_D_BF --> I_G_D_B_J[chr.json]
    I_G_D_BF --> I_G_D_B_H[chr.hxc]
    I_G_D_BF --> I_G_D_B_S[sprites]
    I_G_D_B_S --> I_G_D_B_Desc[can be both atlas, or just a folder for sprite sheet. Just remember the path when creating.]

    I_Game --> I_G_Note[noteskins]
    I_G_Note --> I_G_N_Hold[holdsplashes]
    I_G_N_Hold --> I_G_N_Hold_Desc[images / json goes here]
    I_G_Note --> I_G_N_Splash[splashes]
    I_G_N_Splash --> I_G_N_Splash_Desc[images / json goes here]
    I_G_Note --> I_G_N_Notes[notes]
    I_G_N_Notes --> I_G_N_Notes_Desc[images / json goes here]

    I_Game --> I_G_UI[ui]
    I_G_UI --> I_G_U_HUD[HUD]
    I_G_U_HUD --> I_G_U_H_Base[base]
    I_G_U_H_Base --> I_G_U_H_Base_Desc[stuff like heathbar etc goes here]
    I_G_U_HUD --> I_G_U_H_Other[otherExample]
    I_G_U_H_Other --> I_G_U_H_Other_Desc[stuff like heathbar etc goes here]

    Img --> I_Menu[menus]
    I_Menu --> I_M_Story[storymenu]
    I_M_Story --> I_M_S_Lev[levels]
    I_M_S_Lev --> I_M_S_Lev_Desc[levels sprites here]
    I_M_Story --> I_M_S_Diff[diff]
    I_M_S_Diff --> I_M_S_Diff_Desc[difficulty sprites here]
    I_M_Story --> I_M_S_Story[story]
    
    I_M_S_Story --> I_M_S_S_BGs[bgs]
    I_M_S_S_BGs --> I_M_S_S_BGs_Desc[bg sprites here]
    I_M_S_Story --> I_M_S_S_Chrs[chrs]

    I_M_S_S_Chrs --> I_M_S_S_C_Dad[dad]
    I_M_S_S_C_Dad --> I_M_S_S_C_D_H[chr.hxc]
    I_M_S_S_C_Dad --> I_M_S_S_C_D_S[sprites]
    I_M_S_S_C_D_S --> I_M_S_S_C_D_S_Desc[just sprite sheet here]

    I_M_S_S_Chrs --> I_M_S_S_C_GF[gf]
    I_M_S_S_C_GF --> I_M_S_S_C_G_H[chr.hxc]
    I_M_S_S_C_GF --> I_M_S_S_C_G_S[sprites]
    I_M_S_S_C_G_S --> I_M_S_S_C_G_S_Desc[just sprite sheet here]

    I_M_S_S_Chrs --> I_M_S_S_C_BF[bf]
    I_M_S_S_C_BF --> I_M_S_S_C_B_H[chr.hxc]
    I_M_S_S_C_BF --> I_M_S_S_C_B_S[sprites]
    I_M_S_S_C_B_S --> I_M_S_S_C_B_S_Desc[just sprite sheet here]

    %% Data
    Root --> Data[data]
    
    Data --> D_Sub[substates]
    D_Sub --> D_Sub_Desc[substates scripts here]

    Data --> D_State[states]
    D_State --> D_State_Desc[states scripts here]

    Data --> D_Stage[stages]
    D_Stage --> D_Stage_Desc[stages scripts and json here]

    Data --> D_Scr[scripts]
    D_Scr --> D_Scr_Desc[scripts here]

    Data --> D_Note[notetypes]
    D_Note --> D_Note_Desc[custom notes scripts here]

    Data --> D_Lev[levels]
    D_Lev --> D_Lev_Desc[levels / weeks xml files here]

    Data --> D_Ev[events]
    D_Ev --> D_Ev_Desc[events toml / txt here]

    Data --> D_Chr[chrs]
    D_Chr --> D_Chr_Desc[characters xml here]

    %% Music
    Root --> Music[music]
    
    Music --> M_Game[game]

    M_Game --> M_G_Pause[pause]
    M_G_Pause --> M_G_P_Txt[modding tutorial.txt]
    
    M_G_Pause --> M_G_P_Tea[tea-time]
    M_G_P_Tea --> M_G_P_T_Def[default]
    M_G_P_T_Def --> M_G_P_T_Def_Desc[Default tea-time track]

    M_G_Pause --> M_G_P_Brk[breakfast]
    M_G_P_Brk --> M_G_P_B_Pico[pico]
    M_G_P_B_Pico --> M_G_P_B_Pico_Desc[Pico breakfast track]
    
    M_G_P_Brk --> M_G_P_B_Def[default]
    M_G_P_B_Def --> M_G_P_B_Def_Desc[Default breakfast track]
    M_G_P_B_Def --> M_G_P_B_D_Pix[pixel]
    M_G_P_B_D_Pix --> M_G_P_B_D_Pix_Desc[Pixel default breakfast track]

    M_Game --> M_G_GO[gameover]
    M_G_GO --> M_G_GO_Txt[modding tutorial.txt]
    
    M_G_GO --> M_G_GO_Def[default]
    M_G_GO_Def --> M_G_GO_Def_Desc[Default game over tracks]
    M_G_GO_Def --> M_G_GO_D_Pix[pixel]
    M_G_GO_D_Pix --> M_G_GO_D_Pix_Desc[Pixel default game over tracks]

    M_G_GO --> M_G_GO_Pico[pico]
    M_G_GO_Pico --> M_G_GO_Pico_Desc[Pico game over tracks]
    M_G_GO_Pico --> M_G_GO_P_Scr[scripts]
    M_G_GO_P_Scr --> M_G_GO_P_S_Slop[SlopScript.hxc]
    
    M_G_GO_Pico --> M_G_GO_P_Pix[pixel]
    M_G_GO_P_Pix --> M_G_GO_P_Pix_Desc[Pixel Pico game over tracks]
    M_G_GO_P_Pix --> M_G_GO_P_P_Scr[scripts]
    M_G_GO_P_P_Scr --> M_G_GO_P_P_S_Slop[SlopScript.hxc]

    Music --> M_Ed[editors]
    M_Ed --> M_E_Stage[stageEditor]
    M_E_Stage --> M_E_S_Desc[Stage editor ambient track]
    M_Ed --> M_E_Chart[chartingEditor]
    M_E_Chart --> M_E_C_Desc[Charting editor ambient track]

    Music --> M_Menu[menus]
    M_Menu --> M_M_Main[mainMenu]
    M_M_Main --> M_M_M_Desc[Main menu theme]
    M_Menu --> M_M_Lag[LagAdjustment]
    M_M_Lag --> M_M_L_Desc[Lag adjustment theme and drums]
    M_Menu --> M_M_Chr[CharacterSelect]
    M_M_Chr --> M_M_C_Desc[Character selection themes]
```