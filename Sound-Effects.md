To play a sound effect use **~sfx \<sfx\>**.

Sound effects are stored on separate repositories:
```js
      'PAC3-Server/chatsounds-valve-games',
      'Metastruct/garrysmod-chatsounds',
      'PAC3-Server/chatsounds',
```

## Chatsounds syntax
The syntax of sfx command are based off newchatsounds syntax.
It also should be mentioned that it also supports modifiers (not
legacy ones, like `%`, `!`, `%%1.100`, etc.).

To add a modifier to the sound effect, type the sound effect, then
type colon, the name of the modifier and, if necessary, the arguments
separated by a comma wrapped in parentheses.

### Available modifiers
- :cutoff([percent])
- :duration([seconds])
- :echo([delay], [decay])
- :highpass([factor])
- :lfopitch([frequency], [depth])
- :lfovolume([frequency], [depth])
- :lowpass([factor])
- :pitch([factor])
- :repeat([times])
- :startpos([percent])
- :volume([factor])

### Examples
`helloooo:lfopitch` - Adds LFO pitch modifier (vibrato) to the `helloooo` sound effect.<br>
`helloooo:pitch(0.7)` - Lowers the pitch of `helloooo` sound effect to 70%.