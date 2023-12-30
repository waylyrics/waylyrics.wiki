waylyrics 使用 GAction 进行其按钮实现，而 `GAction` 是用作 G-Dbus 方法接口的快捷方式

## D-Bus 接口
目标： `io.poly000.waylyrics`  (waylyrics的APP_ID)

对象路径： `/io/poly000/waylyrics`

方法： `org.gtk.Actions.Activate`

## 列出可用的操作
使用 [`gdbus`](https://wiki.gnome.org/Projects/GLib/GDBus/Version2):

```bash
gdbus all -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.List
```

## 发送命令

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  动作名称 [参数..] {}
```

## 命令

命令 | 说明 | 参数
-----|-----|-----
refetch-lyric| 试图重新获取歌词，忽略缓存 | 无
reload-theme | 从磁盘重载主题（在已加载的主题路径中） | 无
connect | 连接到指定的 mpris 播放器 | identify: string
disconnect | 从当前播放器断开连接 | 无
search-lyric | 弹出用于当前歌曲的搜索框 | 无
remove-lyric | 移除当前歌曲的歌词并写入缓存（如果启用） <br> 如果你想再次下载歌词，请使用 `refetch-lyric` | 无

## 示例

### 显示搜索框

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  "search-lyric" [] {}
```

### 刷新主题

```bash
gdbus call -e \
  -d io.poly000.waylyrics \
  -o /io/poly000/waylyrics \
  -m org.gtk.Actions.Activate \
  "reload-theme" [] {}
```