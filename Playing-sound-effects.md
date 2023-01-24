To play a sound effect use **~sfx \<sfx\>**.

Sound effects are stored on separate repositories:
```js
      'PAC3-Server/chatsounds-valve-games',
      'Metastruct/garrysmod-chatsounds',
      'PAC3-Server/chatsounds',
      'LitterbinCollective/foxtrot-chatsounds',
```

## Chatsounds syntax
The syntax of soundeffect script is based off newchatsounds syntax.
It also should be mentioned that it also supports modifiers, including
legacy ones.

To use a modifier on a sound effect, type colon after the sound effect,
the name of the modifier and, if necessary, the arguments separated by
a comma wrapped in parentheses.

To use a legacy modifier, type it after the sound effect and then specify
an argument.

### Available modifiers
- :cutoff([percent]) **OR** ++[percent]
- :duration([seconds]) **OR** =[seconds]
- :echo([delay], [decay])
- :highpass([factor])
- :lfopitch([frequency], [depth])
- :lfovolume([frequency], [depth])
- :lowpass([factor])
- :pitch([factor]) **OR** %[factor \* 100]
- :realm([realm])
- :repeat([times]) **OR** \*[times]
- :select([number]) **OR** #[number]
- :skip([percent]) **OR** :startpos([percent]) **OR** ++[percent]
- :volume([factor]) **OR** ^[factor \* 100]

### Examples
`helloooo:lfopitch` - Adds LFO pitch modifier (vibrato) to the `helloooo` sound effect.<br>
`helloooo:pitch(0.7)` - Lowers the pitch of `helloooo` sound effect to 70%.<br>
`helloooo=0.5 overused thud` - Plays `helloooo` sound effect, then after 0.5 seconds overlays `overused thud`.