Tab completion offers only what you have permission for. Commands under `admin` also run from the console; everything else needs a player.

## Discs

| Command | Does | Permission |
| --- | --- | --- |
| `/cdisc create <link or search>` | Writes a track onto the disc or goat horn in your hand | `cdisc.disc.create` |
| `/cdisc create broadcast:<name>` | Makes a [[broadcast disc|Broadcasts]] | `cdisc.disc.broadcast` |
| `/cdisc disc playlist <link or search>` | Writes a playlist onto blank discs | `cdisc.disc.playlist` |
| `/cdisc disc clear` | Returns the held disc or horn to normal | `cdisc.disc.clear` |
| `/cdisc disc convert` | Converts a pv-addon-discs disc | `cdisc.disc.convert` |

See [[Creating discs|Creating-Discs]].

## The jukebox

These act on the jukebox you look at, or the one you carry. See [[The player screen|Player-Screen]].

| Command | Does | Permission |
| --- | --- | --- |
| `/cdisc player gui` | Opens the player screen | `cdisc.player.gui` |
| `/cdisc player queue` | Opens the queue | `cdisc.queue.open` |
| `/cdisc player pause` / `play` | Pauses, resumes | `cdisc.player.pause` / `play` |
| `/cdisc player next` / `previous` | Moves through the queue | `cdisc.player.next` / `previous` |
| `/cdisc player seek <MM:SS\|+s\|-s>` | Seeks | `cdisc.player.seek` |
| `/cdisc player repeat [off\|track\|queue]` | Sets or cycles repeat | `cdisc.player.repeat` |
| `/cdisc player info` | What is playing | `cdisc.player.info` |
| `/cdisc player status` | Toggles the progress bar | `cdisc.player.info` |
| `/cdisc player scoreboard [on\|off]` | Lyrics in your sidebar while carrying | `cdisc.lyrics.scoreboard` |

## Speaker groups

| Command | Does |
| --- | --- |
| `/cdisc pair gui` | Opens the group's page |
| `/cdisc pair create <name>` | Makes a group, this jukebox its main |
| `/cdisc pair add <name>` | Adds this jukebox to a group |
| `/cdisc pair remove` | Takes this speaker out |
| `/cdisc pair unlink` | Detaches this jukebox |
| `/cdisc pair dissolve` | Dissolves the group |
| `/cdisc pair tag <name>` | Names this jukebox |
| `/cdisc pair channel <stereo\|mono\|left\|right>` | Sets its channel |
| `/cdisc pair volume <0-100>` | Sets its volume |
| `/cdisc pair info` | About this group |
| `/cdisc pair list` | Every group on the server |

Permissions: `cdisc.pair.create`, `manage`, `settings`, `dissolve`, `list`. See [[Speaker groups|Speaker-Groups]].

## Personal

| Command | Does | Permission |
| --- | --- | --- |
| `/cdisc lyrics [view]` | What you see over jukeboxes: `off`, `lyrics`, `track_lyrics`, `time_lyrics`, `track`, `time` | `cdisc.lyrics.toggle` |
| `/cdisc preset` | Your own hologram look | `cdisc.lyrics.preset` |
| `/cdisc preset share <player>` | Offers your look to someone | `cdisc.lyrics.share` |
| `/cdisc preset accept` / `deny` | Answers an offer | |
| `/cdisc sneak [toggle\|release\|off]` | How crouching at a jukebox works for you | `cdisc.player.info` |
| `/cdisc messages [on\|off]` | Your "Now playing" messages | `cdisc.player.messages` |

With no argument, `lyrics`, `sneak` and `messages` step to the next choice.

## Administration

| Command | Does | Permission |
| --- | --- | --- |
| `/cdisc admin reload` | Re-reads every config file | `cdisc.admin.reload` |
| `/cdisc admin doctor` | Shows which sources work and what each is missing | `cdisc.admin.doctor` |
| `/cdisc admin download <link or search> [name]` | Saves a track into the music folder | `cdisc.disc.download` |
| `/cdisc admin logs` | Uploads the log, with the doctor report, to mclo.gs | `cdisc.admin.logs` |
| `/cdisc admin config` | The settings window (Paper 1.21.7+) | `cdisc.admin.config` |
| `/cdisc admin local-files-config <file>` | Edits one music-folder file's settings | `cdisc.admin.local-files` |
| `/cdisc admin presets ...` | Server hologram presets | `cdisc.admin.presets` |

The presets subcommands are on [[Lyrics and holograms|Lyrics-and-Holograms]].

## Old names

Commands from earlier versions still work and are passed on to their new place:

| Old | Now |
| --- | --- |
| `/cdisc clear` | `/cdisc disc clear` |
| `/cdisc convert` | `/cdisc disc convert` |
| `/cdisc create-playlist` | `/cdisc disc playlist` |
| `/cdisc hologram` | `/cdisc preset` |
| `/cdisc reload`, `doctor`, `download`, `logs` | `/cdisc admin ...` |
