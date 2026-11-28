# xpeng-toolbox-updates

「小鹏工具箱」Android 应用的公开分发仓库，提供：

- **更新检查元数据**：[`update.json`](update.json)（App 更新器读取）
- **APK 发布归档**：GitHub Releases + [`release/`](release) 目录

> 应用源码位于独立私有仓库，本仓库**不含任何源代码**。

## 仓库结构

```
xpeng-toolbox-updates/
├── README.md            # 本文件
├── PROJECT-STATUS.md    # 项目完成情况快照（2026-11-28）
├── update.json          # 更新检查元数据
└── release/             # 历史版本 APK 归档（v1.0.7 ~ v1.0.24）
```

## 更新检查协议

App 向 `update.json` 发起请求，与本机 `versionCode` 比较后决定是否提示升级。文件包含两个渠道：`release`（正式）与 `debug`（调试）。

| 字段 | 说明 |
|------|------|
| `versionName` | 展示用版本名，如 `1.0.24` |
| `versionCode` | 递增整数（当前 48），**App 据此判断是否需要更新** |
| `tag` | 对应 GitHub Release 的 tag，如 `v1.0.24` |
| `name` | 版本标题 |
| `releaseUrl` | 发布页链接 |
| `apkUrl` | APK 直链下载地址 |
| `sha256` | APK 校验和，下载后必须一致 |
| `publishedAt` | 发布时间（UTC，ISO 8601） |
| `notes` | 更新说明 |

> ⚠️ 发布新版本时：`versionCode` 必须**递增**，`sha256` 必须与**新 APK**一致，否则 App 不会提示更新或校验失败。
> `debug` 渠道目前没有独立构建，指向与 `release` 相同的 APK。

## 发布流程

```
私有源码仓库 → CI/CD 构建 APK
    → 打 tag（vX.Y.Z）并发布 GitHub Release（附 APK）
    → APK 归档到 release/ 目录
    → 更新 update.json（版本号 / sha256 / 链接 / notes）
```

每个版本对应一条 `Publish vX.Y.Z update` 提交，由 CI/CD 自动生成。

## 版本历史

| 日期 | 版本 |
|------|------|
| 2026-06-06 | v1.0.7 ~ v1.0.13（仓库初始化批次） |
| 2026-06-07 | v1.0.14 |
| 2026-06-08 | v1.0.15 ~ v1.0.21 |
| 2026-06-09 | v1.0.22、v1.0.23、**v1.0.24（当前最新）** |

共 18 个版本。最新版本 `v1.0.24`（versionCode 48）发布于 2026-06-09，此后暂无更新。

## 相关链接

- 最新版本下载：[Releases · latest](https://github.com/peocattree/xpeng-toolbox-updates/releases/latest)
- 项目状态文档：[PROJECT-STATUS.md](PROJECT-STATUS.md)
