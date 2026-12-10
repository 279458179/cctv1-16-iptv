# CCTV1-17 IPTV

IPv4 直连订阅地址：

```
https://raw.githubusercontent.com/279458179/cctv1-16-iptv/main/cctv1-16.m3u
```

## 测试口径（2026-12-10 更新）

- 候选源来自国内活跃列表仓库（jamsluuuuu/iptv、ANOKO1122/iptv-zb-zy、suxuang/myIPTV、wwb521/live、wxjwolf/zsepg、jk2024988/TV2024）+ 旧版留存源。
- 两轮测试：
  1. **下载速度**（`testone.sh`）：m3u8 可达性 + 首个分片下载速率，每频道取前 3 名。
  2. **流畅度**（`smooth.sh`）：ffmpeg 实际拉取 30s 媒体内容，要求 50s 内完成（即能持续缓冲不卡）。**这是本版本的准入门槛。**
- 结果：CCTV1-14、16、17 各有一处 45s 内读完的流畅源；多数频道首选为 murson.ottiptv.cc 的 MCP 分发（对大陆电信/联通可达），CCTV7/10 用国内中继 `113.90.154.189:9901`。
- **CCTV15 例外**：本机所有候选源（MCP + 6 个国内中继）30s 流畅度测试均未通过（源方拥塞，非本机网络问题），保留下载速度最优的 MCP 源，条目内已加注释标记；若你侧实测卡顿，优先试条目下 `# 备用` 注释行。

## 使用说明

- 播放器需支持 m3u8（IINA、VLC、小雅/TVBox 等均可）。
- 首选源若某时段卡顿，切到同频道 `# 备用` 行。
- 源为第三方分发，随时可能失效；失效时重新按本目录 `testone.sh` + `smooth.sh` 流程重测。
