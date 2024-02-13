```toml
# waylyrics从播放器更新播放位置/元数据的间隔
player_sync_interval = "2s"

# 两个歌词标签对齐的方式。可能的值：center, start, end, fill
[lyric-align]
type = "center"

# waylyrics刷新歌词标签的间隔
lyric_update_interval = "20ms"

# waylyrics使用权重匹配歌词。
# 如果`(length-lyric_len).abs() <= length_toleration`
# waylyrics将其权重设置为0，标记为最佳选择
length_toleration = "2s"

# 是否缓存歌词。注意：持久化歌词偏移量取决于此
cache_lyrics = true

# 是否允许鼠标点击穿透
click_pass_through = true

# 当标签为空时是否将“visible”设置为“false”
hide_label_on_empty_text = true

# 主题文件 `<name>.css`
theme = "default"

# 是否启用过滤正则表达式
enable_filter_regex = false

# 如果歌词与以下正则表达式之一匹配，则隐藏该歌词。
# 来源：LyricX的过滤器列表
filter_regexes = []

# 聚焦waylyrics时的快捷方式。
# 对于全局快捷键，请安装`.desktop`文件
[triggers]
switch_decoration = "<Control>d"
reload_theme = "<Control><Shift>t"
search_lyric = "<Control>s"
refetch_lyric = "<Alt><Shift>l"
switch_passthrough = "<Alt>p"

# QQMusicApi 地址
# qqmusic_api_base_url = "http://localhost:3300"

# 可用选项：网易云音乐, QQ音乐
lyric_search_source = ["网易云音乐", ]

# 歌词显示模式。可用选项：show_both, prefer_translation, origin, show_both_rev
lyric_display_mode = "show_both"
```