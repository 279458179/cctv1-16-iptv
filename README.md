# CCTV1-16 IPTV

IPv4 直连订阅地址：

```
https://raw.githubusercontent.com/279458179/cctv1-16-iptv/main/cctv1-16.m3u
```

## 当前主源（2026-12-09 本机电信网络实测）

全部 16 个频道主源均为国内线路：

| 频道 | 主源 | 实测 |
| --- | --- | --- |
| CCTV1 ~ CCTV12、CCTV15 | `124.165.251.82:85/tsfile/live/00XX_1.m3u8?key=txiptv&playlive=1&authid=0` | m3u8 直连 200，TTFB 40–50ms；分片下载 230–670 KB/s |
| CCTV13 | `https://event.pull.hebtv.com/jishi/cp1.m3u8` | HTTPS，TTFB ~170ms；分片 ~13 MB/s |
| CCTV14 | `https://event.pull.hebtv.com/jishi/cp2.m3u8` | 同上 |
| CCTV16 | `http://204.12.221.218:8181/3m1080p/cctv16.m3u8` | 302 一跳后 200；分片 ~414 KB/s |

## 备用源（同批测速验证过 m3u8 + 分片可下载）

| 频道 | 备用源 |
| --- | --- |
| CCTV1 | `http://61.136.172.236:9901/tsfile/live/0001_1.m3u8?key=txiptv&playlive=1&authid=0`（湖北电信，~530 KB/s）<br>`http://222.169.85.8:9901/tsfile/live/0001_1.m3u8`（吉林电信，~700 KB/s） |
| CCTV5 | `http://61.136.172.236:9901/tsfile/live/0005_1.m3u8?key=txiptv&playlive=1&authid=0`（~670 KB/s） |
| CCTV7 | `http://222.169.85.8:9901/tsfile/live/0007_1.m3u8`（~1.18 MB/s） |
| CCTV8/10/11/15 | `http://61.136.172.236:9901/tsfile/live/00XX_1.m3u8?key=txiptv&playlive=1&authid=0`（分片 26–86 KB/s，能播但偏慢） |
| CCTV13 | `http://ali-m-l.cztv.com/channels/lantian/channel21/1080p.m3u8`（阿里 CDN，~11 MB/s） |
| CCTV4 | `http://173.208.212.130:8181/1080p/cctv4.m3u8`、`http://204.12.221.218:8181/3m1080p/cctv4.m3u8`（~430–480 KB/s） |

## 测速与淘汰说明（2026-12-09）

- 判定标准：m3u8 返回 200（或 302 链后 200）且能下载最后一个 .ts 分片（200）。
- 淘汰：`222.169.85.8` 的 CCTV5 主源（`0116_1` 编号，连接超时）、`207.56.13.146:81` CCTV7（连接失败）、`198.204.228.26` 全组（400/503）、`38.75.136.137`、`47.97.252.137`、`107.150.60.122`、`192.151.150.154` 等境外/不稳定节点。
- `63.141.230.178:82` 上一版主源：本次实测 302 且部分频道分片 404，降为不推荐。
