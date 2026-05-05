# ViroViroIce Engine About + Features

<p align="center"><b>ViroViroIce</b> é uma versão <b>extremamente</b> modificada da <a href="https://github.com/inky03/PsychEngineMint">Psych Engine Mint</a> criada por <b>Ashley</b> e, também, muito baseada na <a href="https://github.com/NMVTeam/NightmareVision">NightmareVision</a> e <a href="https://github.com/CodenameCrew/CodenameEngine">Codename Engine</a>. Focada principalmente em Soft coding com .lua e .xml!


***

## Novidades e comparações



## Estrutura básica

- Uma das features principais da Engine é como sua estrutura é formatada. Com a pasta de mods tendo sua estrutura reformulada para se assemelhar bastante com sua inspiração, [NightmareVision](https://github.com/NMVTeam/NightmareVision).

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
│   └── substates/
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
├── sounds/
└── weeks/</pre>
</td>
</tr>
</tbody>
</table>