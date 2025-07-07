Object Path: `/io/github/waylyrics/Waylyrics`
Interface: `io.github.waylyrics.Waylyrics`

## Waylyrics emits

### NewLyricCache

- Return type: `(VARIANT:s,)`

Emitted on lyric cache updating

For example you can listen on this signal, to get new lyric path,

then run custom LLM-based translator for lyrics without an `tlyric`,

write lyric cache back and call `reload-lyric`

### LoadLyricCache

- Return type: `(VARIANT:s,)`

Emitted on lyric cache load in `fetch_lyric_cached`

`reload-lyric` will *NOT* emit this

## Waylyrics receives

> Remember to disable auto_connect to run waylyrics in passive mode!

### SetAboveLabel

- Argument type: `(string,)`

Example command:

```bash
gdbus emit --session \
    -o /io/github/waylyrics/Waylyrics \
    -s io.github.waylyrics.Waylyrics.SetAboveLabel \
    "hello world\nmulti-line-text-test"
```

### SetBelowLabel

- Argument type: `(string,)`

Example command:

```bash
gdbus emit --session \
    -o /io/github/waylyrics/Waylyrics \
    -s io.github.waylyrics.Waylyrics.SetBelowLabel \
    "hello world\nmulti-line-text-test"
```