Object Path: `/io/github/waylyrics/Waylyrics`

Interface: `io.github.waylyrics.Waylyrics`

## NewLyricCache

- Return type: `(VARIANT:s,)`

Emitted on lyric cache updating

For example you can listen on this signal, to get new lyric path,

then run custom LLM-based translator for lyrics without an `olyric`,

write lyric cache back and call `reload-lyric`