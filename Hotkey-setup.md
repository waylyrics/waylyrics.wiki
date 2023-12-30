waylyrics used GAction for it's button implemention,
and `GAction`s are shortcuts to G-Dbus method Interface

## D-Bus Interface

Dest: `io.poly000.waylyrics` (APP_ID for waylyrics)

Object Path: `/io/poly000/waylyrics`

Method: `org.gtk.Actions.Activate`

## List avaliable actions

with [`dbus-send`](https://dbus.freedesktop.org/doc/dbus-send.1.html):

```bash
gdbus all -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.List
```

## Send command

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  action_name [args..] {}
```

## Commands

Command | Desc | arguments
--------|--------|-------
refetch-lyric| try refetch lyric, ignoring cache | none
reload-theme | reload theme from disk (in the loaded theme path) | none
connect | connect to specified mpris player | identify: string
disconnect | disconnect from cuurent player | none
search-lyric | pop a searchbox for current song | none
remove-lyric | remove lyric for current song and write to cache (if enabled) <br> use `refetch-lyric` if you want to download lyric again | none

## Examples

### show search box

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  "search-lyric" [] {}
```

### refresh theme

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  "reload-theme" [] {}
```