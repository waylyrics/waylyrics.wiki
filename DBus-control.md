waylyrics uses GAction for it's button implemention,
and `GAction`s are shortcuts to G-Dbus method Interface

## D-Bus Interface

Dest: `io.github.waylyrics.Waylyrics` (APP_ID for waylyrics)

Object Path:
- application(A): `/io/github/waylyrics/Waylyrics`
- main window(W): `/io/github/waylyrics/Waylyrics/window/1`

Method: `org.gtk.Actions.Activate`

## List avaliable actions

with [`gdbus`](https://wiki.gnome.org/Projects/GLib/GDBus/Version2):

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics[/window/1] \
  -m org.gtk.Actions.List
```

## Send command

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics[/window/1] \
  -m org.gtk.Actions.Activate \
  action_name [args..] {}
```

## Commands

Dst | Command | Description | arguments | example
----|--------|--------|------- | ----
A | refetch-lyric| try refetch lyric, ignoring cache | none
A | reload-lyric| try refetch lyric, not ignoring cache | none
A | reload-theme | reload theme from disk (in the loaded theme path) | none
A | connect | connect to specified mpris player | `identify: string`
A | disconnect | disconnect from current player | none
A | search-lyric | pop a searchbox for current song | none
A | remove-lyric | remove lyric for current song and write to cache (if enabled) <br> use `refetch-lyric` if you want to download lyric again | none
A | import-lyric | import local lyric | `is_original: boolean` | `[<boolean true>]`
A | export-lyric | export current lyric | `is_original: boolean`
W | switch-passthrough | whether to allow mouse click through waylyrics | none
W | switch-decoration | whether to show GTK+ CSD for waylyrics | none
W | set-display-mode | set lyric display mode | `mode: string`
W | set-lyric-align | set lyric align mode | `mode: string`
W | set-label | set specific label | `args: as` | `[<['above','some text']>]`

## Examples

### show search box

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "search-lyric" [] {}
```

### refresh theme

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "reload-theme" [] {}
```

### show/hide GTK+ decoration

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics/window/1 \
  -m org.gtk.Actions.Activate \
  "switch-decoration" [] {}
```

### connect to `feeluown`

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "connect" "[<string 'feeluown'>]" {}
```

### set above/below label

```bash
gdbus call --session \
    --dest io.github.waylyrics.Waylyrics \
    --object-path /io/github/waylyrics/Waylyrics/window/1 \
    --method org.gtk.Actions.Activate \
    "set-label" "[<['above','你好，世界']>]" "{}"
gdbus call --session \
    --dest io.github.waylyrics.Waylyrics \
    --object-path /io/github/waylyrics/Waylyrics/window/1 \
    --method org.gtk.Actions.Activate \
    "set-label" "[<['below','Hello, world']>]" "{}"
```