## Netease Cloud Music
```toml
lyric-search-source = ["网易云音乐", ]
```
## QQ Music
### Configuration
```toml
lyric-search-source = ["QQ音乐", ]
# QQMusicApi server address, you need to set the cookies by calling setcookie
[qqmusic]
api_base_url = "http://127.0.0.1:3300"
cookies = "RK=xxxxxxxxxx; ptcz=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; pgv_pvid=xxxxxxxxxx; fqm_pvqid=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; _qimei_uuid42=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; pac_uid=xxxxxxxxxxxxxxx; iip=x; _qimei_fingerprint=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; _qimei_q36=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; _qimei_h38=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; suid=xxxxxxxxxxxxxxxxx; _qimei_q32=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; qq_domain_video_guid_verify=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; wxopenid=; psrf_access_token_expiresAt=xxxxxxxxxx; music_ignore_pskey=xxxxxxxxxxxxxxxxxx; qm_keyst=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; wxrefresh_token=; qqmusic_key=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; psrf_qqopenid=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; psrf_musickey_createtime=xxxxxxxxxx; psrf_qqrefresh_token=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```
We recommend to use [waylyrics/QQMusicApi](https://github.com/waylyrics/QQMusicApi) because the upstream doesn't handle the undefined errorproperly, which causes the server to crash when requesting lyrics for songs without lyrics.

### Login
```bash
cookie=$(pyclip paste)
curl -X POST -H 'content-type: application/json' -d '{"data":"'"${cookie}"'"}' http://127.0.0.1:3300/user/setCookie
```
For more information, refer to the [jsososo/QQMusicApi documentation](https://jsososo.github.io/QQMusicApi/#/?id=%e8%ae%be%e7%bd%ae%e7%94%a8%e6%88%b7cookie).