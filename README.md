[![Input - GameSpice addon](https://raw.githubusercontent.com/gamespice-platform/input/main/docs/banner.png)](https://moddingcommunity.com/a/139-gs-input)

Godot 4.7+ addon for input: declared actions, device profiles for keyboard and mouse, gamepad and touch, rebinding with conflict detection, and one sampled intent per tick. Part of the [GameSpice](https://github.com/gamespice-platform) family. It needs only [GameSpice Core](https://github.com/gamespice-platform/core).

gs-input is a [GameSpice](https://gamespice.net) addon under the MIT licence. Claude Code wrote it, and `examples/input_selftest.tscn` is the headless suite. The games in [Zee's Games](https://zeesgames.com) are built on the GameSpice addons and run on live servers, so it sees real play and not just tests.

The addon is the data model: which actions a game has, what each device binds them to, who clashes, and what one tick of input looked like as plain values. The data model never reads `Input` or edits `InputMap`. `GSInputText` (event to short text and back, pure) and `GSInputMap` (apply text to `InputMap` actions) are the two classes that do the event step.

## Install / Getting started

1. Copy `addons/gs_input/` and `addons/gs_core/` into your project.
2. Enable gs-input in *Project > Project Settings > Plugins*.

```bash
git clone https://github.com/gamespice-platform/input
cp -r input/addons/gs_input your-project/addons/   # then enable the plugin
```

## What it does

| Class | What it does |
| --- | --- |
| `GSInputActionSet` | The declared actions of a game and what each device binds them to. |
| `GSInputConfig` | Every tunable of the input model. |
| `GSInputConflicts` | Finds bindings two actions of one context share, for a rebinding screen that wants to show them (the set itself refuses them on rebind, but defaults and loaded profiles can arrive already in conflict). |
| `GSInputIntent` | One tick of sampled input as plain values: which buttons are down, what each axis reads, and which buttons went down or up since the previous tick. |
| `GSInputMap` | Applies binding text ([GSInputText]) to [InputMap] actions: create, replace, describe. |
| `GSInputText` | One input binding as a short string, and back again. |
| `GSInputVocab` | Converts between the two spellings of one binding. |

## Quick start

```gdscript
var cfg: GSInputConfig = GSInputConfig.from_files().value
var actions := GSInputActionSet.new()
actions.declare(&"fire", "button", {"kbm": ["mouse:1"], "pad": ["pad:rt"], "touch": ["touch:fire"]})
actions.declare(&"move_x", "axis", {"pad": ["pad:lx+"]})

# A rebinding screen
var result := actions.rebind(&"fire", "kbm", "key:F", cfg)   # fails loudly on a clash
if not result.ok:
    show_error(result.error.message)
var clashes := GSInputConflicts.find(actions, "kbm")        # for highlighting

# Once per tick, from whatever your device layer read
var intent := GSInputIntent.sample(actions, cfg, raw_values, previous_intent, tick)
if intent.pressed.has(&"fire"):
    shoot()
send_to_server(intent.to_dict())
```

## Settings

Every number is a field on `GSInputConfig`. The values below are defaults, and the ranges are inspector slider limits, not enforced caps. Set the property from code or a config file to go beyond them.

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Off, a sampled intent is always empty. |
| `gamepad_deadzone` | 0.2 | Stick and trigger values under this read as zero; the rest is rescaled. |
| `trigger_threshold` | 0.5 | An analogue value at or over this counts as a button held. |
| `conflict_policy` | 0 | A rebind onto a taken binding: 0 refuses, 1 takes it from the holder. |
| `max_bindings_per_action` | 0 | Bindings one action may hold per device; 0 is no limit. |
| `default_device` | `kbm` | The device a fresh profile starts on: `kbm`, `pad` or `touch`. |

Layers, weakest first: the defaults, `cfg/addon/gs_input/*.yml`, the game's files, the operator's files, `GS_INPUT_*` environment variables, then `--input-*` flags.

## What it is not

- Not the look and movement sampling of a player: GameSpice Player Controller owns look accumulation and turns input into movement. It can consume a `GSInputIntent`.
- Not a settings screen: GameSpice Menu owns the rebindable-key rows. This addon holds the actions and conflict rules those rows show.
- Not touch widgets: GameSpice Mobile owns the on-screen sticks and buttons. `touch:` bindings name them.
- Not the network input type: GameSpice Net owns `GSNetInput` and prediction. An intent converts to a dictionary a game can put in one.
- Not an anti-cheat: a server still validates every command.

## Used by

### Zee's Games

Zee's Games is a collection of games I made on GameSpice, for demonstration and for fun. They show what the platform can do, and they run on live servers you can join. Anybody can create games on GameSpice, and each addon is its own repository and can be used separately from the games and from the rest of GameSpice.

Games that vendor this addon:

- [Fatal Contact](https://zeesgames.com/fatal-contact)
- [Airdrift](https://zeesgames.com/airdrift)
- [Playlot](https://zeesgames.com/playlot)
- [Hungario](https://zeesgames.com/hungario)
- [Buses From Hell](https://zeesgames.com/buses-from-hell)
- [Smash Copter](https://zeesgames.com/smash-copter)
- [Zombie Zone](https://zeesgames.com/zombie-zone)
- [Hide n Seek](https://zeesgames.com/hide-n-seek)
- [Prop Hunt](https://zeesgames.com/prop-hunt)
- [Murder Mystery](https://zeesgames.com/murder-mystery)
- [Deathrun](https://zeesgames.com/deathrun)
- [Wipeout](https://zeesgames.com/wipeout)
- [Dangerous Delivery](https://zeesgames.com/dangerous-delivery)
- [Look At Me](https://zeesgames.com/look-at-me)

The whole collection is at [zeesgames.com](https://zeesgames.com).

## Status

GameSpice is still a big work in progress and in active development. A lot of it works, but it is not ready yet.

GameSpice and the games built on it are now over 1.5 million lines of code as a whole. There is a lot to it, and that is a big part of why things take time. It is developed by one person right now, [gamemann](https://github.com/gamemann).

Expect rough edges and breaking changes. No dates are promised. Report problems on the [issue tracker](https://github.com/gamespice-platform/input/issues).

## Licence

MIT.
