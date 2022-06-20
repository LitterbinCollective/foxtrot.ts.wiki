This page describes current list of the commands. Message-content-based commands prefix: `~`.

## Voice Category

#### `j`/`join`
Joins the voice channel you're currently in.

#### `l`/`leave`/`gtfo`
Leaves the voice channel. It does require presence in the voice channel the bot is in.

#### `p`/`play <url>`
Adds the specified URL in the queue.

#### `e`/`effect <command> [name/identifier] [argument]`
See [Effects page](https://github.com/NonagonNetwork/glowing-memory/wiki/Effects).

#### `c`/`curplay`/`current`
Responds with information on what is currently playing.

#### `s`/`skip`
Skips what is currently playing.

#### `sfx <sfx>`
See [Sound Effects page](https://github.com/NonagonNetwork/glowing-memory/wiki/Sound-Effects).

#### `br`/`btr`/`bitrate <value>`
Sets bitrate. Limited to range $[16; 128]$.

#### `v`/`volume <value>`
Sets volume. Limited to range $[0; 1]$.

#### ~~`ga`/`google`/`googleassistant`/`assistant (-stop)`~~
Google Assistant module. **Not available yet.**

#### ~~`tb`/`talkingben`~~
Talking Ben module. **Not available yet.**

## Utils Category

#### `ping`
A ping-pong command. Returns the current ping with the REST API and gateway connection.

#### `issue`/`bug`
Gives you a link to the issues page of this repository. 