# qBittorrent 恶意客户端 IP 黑名单

本项目用于存放个人在 qBittorrent 使用过程中记录到的**恶意客户端 IP** 列表，可能存在误封。

## 文件说明

- `blocklist.json`：黑名单数据文件，按客户端名称聚合对应的 IP 列表。

## JSON 格式

```json
{
  "客户端名称": {
    "count": 记录到的 IP 数量,
    "ips": [
      "1.2.3.4",
      "5.6.7.8"
    ]
  }
}
```

## 当前统计

更新时间：2026-07-16

当前共记录 48 个客户端类型，合计 29995 个 IP。

| 客户端名称 | IP 数量 |
|---|---|
| Gopeed bt-exp-2ca2a86-memory-refresh-js10 | 17787 |
| XunLei 0019 | 5829 |
| Gopeed bt-exp-23b3990 | 2760 |
| qBittorrent/4.6.7 | 1724 |
| Xunlei 0.0.1.8 | 1449 |
|   (anacrolix/torrent unknown) | 169 |
| -XL0012- | 157 |
| coc_coc_browser/154.0.0 | 33 |
| Xfplay 9.9.9.9 | 30 |
| Unknown [K2PXp8bZTiWYr20Nus7x] | 6 |
| Unknown [5XhAaOZjx2pkojRXIMsy] | 4 |
| Xunlei 0.0.1.2 | 3 |
| github.com/webtor-io/torrent-web-seeder (devel) (anacrolix/torrent v1.60.1-0.20250925080637-414bd5781457) | 3 |
| Unknown [AgkMweNsRDlQ6ggK2cZp] | 3 |
| Unknown [fFBUxXzWserPCyUJeAh0] | 3 |
| Xfplay Android 6.5.0.0 | 2 |
| coc_coc_browser/155.0.0 | 2 |
| Deluge 1.1.1 | 1 |
| github.com/darkdeathoriginal/gotorrent v0.0.0-20260627104005-73995deb9e5c (anacrolix/torrent v1.58.1) | 1 |
| Unknown [CjsGwJITeNUTMzk6YPWt] | 1 |
| qBittorrent/5.1.4 | 1 |
| github.com/GopeedLab/gopeed (devel) (anacrolix/torrent unknown) | 1 |
| libtorrent/1.2.2.0 | 1 |
| qBittorrent Enhanced/4.5.5.10 | 1 |
| libtorrent/1.2.18.0 | 1 |
| qBittorrent/4.2.5 | 1 |
| Unknown [uTwdSciOkB242Lkd90HB] | 1 |
| Unknown [60koNhlaCCmDOHDwFrRC] | 1 |
| github.com/parsget/torrent-crawler (devel) (anacrolix/torrent v1.61.0) | 1 |
| Unknown [z..-..Q.fQ....+..cl'] | 1 |
| Unknown [moWTNZ9NBCkZPM9RXw1y] | 1 |
| Tribler/7.11.0/e39ec78f55aff60432b4dbd2e5e3d3e751c10390 | 1 |
| Unknown [WzUAKgiWIpIDoJPiPF2e] | 1 |
| Unknown [rPyOmnoAQhikYTEPXwUS] | 1 |
| Unknown [o]}.....9...z.3..F2.] | 1 |
| Unknown [buCAkVpwRofKcTrqDreS] | 1 |
| TorGuardTorrent/10.17.0 | 1 |
| Unknown [XpAl5Cd4Ekczcb6hZ0K5] | 1 |
| Unknown [V6NUvGrg8jxbKK4FX5Kz] | 1 |
| Xfplay 9.9.9.2 | 1 |
| Shareaza 2.7.10.2 | 1 |
| coc_coc_browser/115.0.132 | 1 |
| coc_coc_browser/153.0.0 | 1 |
| Unknown [..F\|......S ..\e....] | 1 |
| Unknown [..af7...U. ].!.9.s.g] | 1 |
| ZyXEL/STG-328 libtorrent/0.15.10.0 | 1 |
| OR 0.1.0 | 1 |
| Unknown [C.#Z1.`..jM..MC...`.] | 1 |

## 拦截逻辑

通过不同规则合集加分，累计分数后进行封禁

1. **客户端名称匹配**  
   命中以下任一字符串即加分：
   - `XL`、`Xunlei`、`XunLei`、`-XL0012-`
   - `20181121`（百度网盘）
   - `tracker`、`bro`、`tribler`、`play`、`unknown`、`qvod`、`hp`、`dt`、`github`
   - `gopeed dev`、`gopeed bt-exp`
   - 伪装客户端 `qBittorrent/4.6.7` 也会额外校验

2. **进度/上传欺诈**  
   - 进度为 0 但已上传超过 16 MB（或 128 MB），且存在上传标识。
   - 实际上传量明显超过其上报下载量（`uploaded > max(downloaded * 1.2, downloaded + 16MB)`）。

3. **常见 IP 段（针对伪装的 qBittorrent/4.6.7）**  
   - `60.188.x.x`、`60.162.x.x`、`61.160.x.x`、`61.177.x.x`
   - `183.134.x.x`、`183.131.x.x`、`58.222.x.x`、`115.238.x.x`、`60.163.x.x`
