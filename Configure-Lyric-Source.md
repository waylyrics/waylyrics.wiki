## Netease Cloud Music
```toml
lyric-search-source = ["网易云音乐", ]
```
## QQ Music
### Configuration
```toml
lyric-search-source = ["QQ音乐", ]
# QQMusicApi server address, you need to set the cookies by calling setcookie
qqmusic-api-base-url = "http://127.0.0.1:3300"
```
We recommend to use [waylyrics/QQMusicApi](https://github.com/waylyrics/QQMusicApi) because the upstream doesn't properly handle the undefined error, which causes the server to crash when requesting lyrics for songs without lyrics.

### Login
```bash
cookie=$(pyclip paste)
curl -X POST -H 'content-type: application/json' -d '{"data":"'"${cookie}"'"}' http://127.0.0.1:3300/user/setCookie
```
For more information, refer to the [jsososo/QQMusicApi documentation](https://jsososo.github.io/QQMusicApi/#/?id=%e8%ae%be%e7%bd%ae%e7%94%a8%e6%88%b7cookie).