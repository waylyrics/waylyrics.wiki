waylyrics 使用 GAction 实现其按钮功能，且 `GAction` 是对 G-Dbus 方法接口的快捷方式 

## D-Bus 接口

目标： `io.github.waylyrics.Waylyrics`  (waylyrics的APP_ID)

对象路径：
- 应用程序(A): `/io/github/waylyrics/Waylyrics`
- 主窗口(W)： `/io/github/waylyrics/Waylyrics/window/1`

方法： `org.gtk.Actions.Activate`

## 列出可用的操作

使用 [`gdbus`](https://wiki.gnome.org/Projects/GLib/GDBus/Version2):

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics[/window/1] \
  -m org.gtk.Actions.List
```

## 发送命令

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics[/window/1] \
  -m org.gtk.Actions.Activate \
  动作名称 [参数..] {}
```

## 命令

目标 | 命令 | 说明 | 参数
----|-----|-----|-----
A | refetch-lyric| 尝试重新获取歌词，忽略缓存 | 无
A | reload-lyric| 尝试重新获取歌词，优先使用缓存 | 无
A | reload-theme | 从磁盘重新加载主题（在已加载的主题路径中） | 无
A | connect | 连接到指定的 mpris 播放器 | `identify: string`
A | disconnect | 断开与当前播放器的连接 | 无
A | search-lyric | 弹出用于当前歌曲的搜索框 | 无
A | remove-lyric | 移除当前歌曲的歌词并写入缓存(如果已启用) <br> 如果你想再次下载歌词，请使用 `refetch-lyric` | 无
A | import-lyric | 导入本地的歌词文件 | `is_original: boolean`
A | export-lyric | 导出当前播放的歌词 | `is_original: boolean`
W | switch-passthrough | 是否允许鼠标点击穿过 waylyrics | 无
W | switch-decoration | 是否展示 GTK+ CSD 对于 waylyrics 的装饰 | 无
W | set-display-mode | 切换歌词显示模式 | `mode: string`
W | set-lyric-align | 切换歌词对齐方式 | `mode: string`

## 示例

### 显示搜索框

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "search-lyric" [] {}
```

### 刷新主题

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "reload-theme" [] {}
```

### 显示/隐藏 GTK+ 边框

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics/window/1 \
  -m org.gtk.Actions.Activate \
  "switch-decoration" [] {}
```

### 连接 `feeluown` 播放器

```bash
gdbus call -e \
  -d io.github.waylyrics.Waylyrics \
  -o /io/github/waylyrics/Waylyrics \
  -m org.gtk.Actions.Activate \
  "connect" "[<string 'feeluown'>]" {}
```

### 设置上下两个 label 内容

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