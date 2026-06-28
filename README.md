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

更新时间：2026-06-28

当前共记录 21 个客户端类型，合计 4792 个 IP。

| 客户端名称 | IP 数量 |
|---|---|
| XunLei 0019 | 383 |
| Xunlei 0.0.1.8 | 77 |
| Gopeed bt-exp-23b3990 | 513 |
| -XL0012- | 17 |
| Gopeed bt-exp-2ca2a86-memory-refresh-js10 | 3390 |
|   (anacrolix/torrent unknown) | 47 |
| Xfplay 9.9.9.9 | 2 |
| Deluge 1.1.1 | 1 |
| coc_coc_browser/154.0.0 | 3 |
| qBittorrent/4.6.7 | 339 |
| github.com/darkdeathoriginal/gotorrent v0.0.0-20260627104005-73995deb9e5c (anacrolix/torrent v1.58.1) | 1 |
| Xunlei 0.0.1.2 | 3 |
| Unknown [CjsGwJITeNUTMzk6YPWt] | 1 |
| qBittorrent/5.1.4 | 1 |
| github.com/GopeedLab/gopeed (devel) (anacrolix/torrent unknown) | 1 |
| libtorrent/1.2.2.0 | 1 |
| qBittorrent Enhanced/4.5.5.10 | 1 |
| Unknown [K2PXp8bZTiWYr20Nus7x] | 5 |
| libtorrent/1.2.18.0 | 1 |
| qBittorrent/4.2.5 | 1 |
| Unknown [5XhAaOZjx2pkojRXIMsy] | 4 |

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
