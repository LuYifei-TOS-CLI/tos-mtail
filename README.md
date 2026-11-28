# mtail for TerraMaster TOS

运行 mtail，按规则从 NAS 应用日志中提取计数等监控指标。上游开发者为 Google，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-mtail/releases)

```sh
mtail -one_shot -logtostderr -progs ./rules -logs ./backup.log
```

示例读取本地日志并执行一次规则，适合离线核对。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/google/mtail/releases/tag/v3.0.8) · [对应版本源码](https://github.com/google/mtail/tree/v3.0.8)
