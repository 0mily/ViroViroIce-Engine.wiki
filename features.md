# ViroViroIce Engine About + Features

<p align="center">
<img width="794" height="90" alt="VIROVIRO LOGO" src="https://github.com/user-attachments/assets/86e0cd61-8e89-418a-8356-98fafdb0343f" />

<p align="center"><b>ViroViroIce</b> é uma versão <b>extremamente</b> modificada da <a href="https://github.com/inky03/PsychEngineMint">Psych Engine Mint</a> criada por <b>Ashley</b> e, também, muito baseada na <a href="https://github.com/NMVTeam/NightmareVision">NightmareVision</a> e <a href="https://github.com/CodenameCrew/CodenameEngine">Codename Engine</a>. Focada principalmente em Soft coding com .lua e .xml!


***



## Novidades e comparações

- Assim como suas inspirações, a ViroViroIce Engine (que vou começar a abreviar como VVIE) tem inúmeras novidades que a fazem ser uma engine totalmente diferente da maioria das engines.

| Feature | Psych Engine | ViroViroIce Engine |
|---|---|---|
| Chart Editor | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" /> | <img width="320" height="180" alt="screenshot-2026-05-25_10-38-39-129" src="https://github.com/user-attachments/assets/99c44823-1b03-44f0-9bd4-f1beedbed562" />|
| Dropshadow Editor | N/A | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|
| Character Editor | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" /> | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|
| Converters | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" /> | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|
| Stage Editor | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" /> | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|
| UI | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" /> | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|
| Virtual Cam | N/A | <img width="320" height="180" alt="583925051-e5daeaa2-4b1a-4820-98cb-c7b91c1ee334" src="https://github.com/user-attachments/assets/23a90b37-68e3-4dd9-8876-8e74352b7e5a" />|



## Estrutura básica

- Uma das features principais da Engine é como sua estrutura é formatada. Com a pasta de mods tendo sua estrutura reformulada para se assemelhar bastante com sua inspiração, [NightmareVision](https://github.com/NMVTeam/NightmareVision).

>[!IMPORTANT]
> kkkkkkk trocar tudo dps

<table>
<thead>
<tr>
<th>Psych Engine</th>
<th>ViroViroIce Engine</th>
</tr>
</thead>
<tbody>
<tr>
<td valign="top">
<pre>&lt;YOUR-MOD-NAME&gt;/
├── characters/
├── custom_notetypes/
├── custom_events/
├── data/
│   └── &lt;song&gt;/
├── fonts
├── images
├── songs/
│   └── &lt;song&gt;/
├── music/
├── scripts/
├── shaders/
├── sounds/
└── weeks/</pre>
</td>
<td valign="top">
<pre>&lt;YOUR-MOD-NAME&gt;/
├── data/
│   ├── characters/
│   ├── notetypes/
│   ├── events/
│   ├── scripts/
│   ├── states/
│   ├── substates/
│   ├── stages/
│   └── levels/
├── fonts
├── images
├── songs/
│   └── &lt;song&gt;/
│       ├── chart/
│       ├── events/
│       └── song/
├── music/
├── shaders/
├── objects/
└── sounds/</pre>
</td>
</tr>
</tbody>
</table>