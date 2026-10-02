Timed lyrics float above a playing jukebox line by line, and scroll in the lore of the lyrics paper in the player screen. They come from free databases, [LRCLIB](https://lrclib.net) and NetEase, so no key is needed. A track that shows nothing is almost always one the databases don't have.

Every player reads their own copy: what one player sees, and how it looks, changes nothing for anyone else.

## What you see

```
/cdisc lyrics <view>
```

| View | Shows |
| --- | --- |
| `off` | nothing |
| `lyrics` | the words |
| `track_lyrics` | the words, then the track and time |
| `time_lyrics` | the words, then the time |
| `track` | the track and time |
| `time` | the time alone |

With no argument it steps to the next view. The lyrics paper in the player screen does the same: left click for the next view, right click for the previous one.

`lyrics.default-on` in `config.yml` decides what a player who never chose sees: `true` the words, `false` nothing.

## Your own look

```
/cdisc preset
```

opens a window with a live sample in front of you: colours of the sung line, the other lines and the track line, background colour and opacity, size, height above the jukebox, line width, lines before and after, shadow, visible through blocks, fade length, sliding, and the countdown dots before the first line. Shift+click on the lyrics paper opens it too.

Resetting your look asks first: green wool keeps it, red wool resets it to the defaults.

```
/cdisc preset share <player>    offers your look to someone
/cdisc preset accept            takes the look offered to you
/cdisc preset deny              turns it down
```

Nothing changes for the other player until they accept, and the offer expires on its own.

## Server presets

Operators can make named looks and hand them out.

```
/cdisc admin presets add <name>
/cdisc admin presets set <name> <players> [true|false]
/cdisc admin presets unset <players>
/cdisc admin presets default <name|none> [true|false]
/cdisc admin presets remove <name>
```

- `add` makes a preset and opens it for editing. Every click saves it, and everyone given it sees each change at once.
- `set` gives it to players or a selector (`@a`, `@p`, `@s`). `unset` takes it back.
- `default` gives it to everyone who has no preset of their own, players who join later included. `none` clears the default.
- The last argument is **forced**. Without force, the preset is a starting point: players can still change their look, and **Return my own look** in `/cdisc preset` brings their own back. Forced, it is all they see.

Needs `cdisc.admin.presets`, operators by default. Server presets show up in every player's `/cdisc preset` window.

## Live chat

A live Twitch or YouTube stream has no words, so its chat takes their place, one message a line as `[Name]: text`. Twitch names keep their chat colour; on YouTube the name takes the colour of the lines around it. Where a view shows the time, it counts how long the stream has played.

```yaml
lyrics:
  live-chat:
    enabled: true
    max-length: 120   # longer messages are cut with "…"; 0 keeps them whole
```

## Server defaults

Everything under `lyrics` in `config.yml` is the look for players who haven't set one: providers and their order, update rate, height, size, lines around the sung one, colours, fade and slide, countdown dots, line width, background and text opacity, brightness, shadow, see-through and view range. A player's own preset wins over all of it.

`lyrics.enabled: false` turns lyrics off for the whole server.

## Your own lyrics for a local file

A file in the [[music folder|Local-Music-Folder]] can carry its own lyrics, timed or spread evenly over the track. They win over the databases.
