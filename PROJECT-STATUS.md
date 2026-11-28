# 小鹏工具箱 · 项目完成情况整理

> 文档生成日期：2026-11-28
> 本文档整理截至当前 `xpeng-toolbox-updates` 发布仓库的全部现状，作为后续开发的基准快照。

## 一、项目定位

**xpeng-toolbox-updates** 是「小鹏工具箱」Android 应用的**公开分发仓库**。应用源码位于另一个**私有仓库**中，本仓库不包含任何源码，只承担两个职责：

1. **应用内更新检查**：App 内置的更新检查器请求本仓库的 `update.json`，判断是否提示用户升级；
2. **APK 归档分发**：保存历史版本 APK，并通过 GitHub Releases 提供直链下载。

## 二、当前仓库结构

```
xpeng-toolbox-updates/
├── README.md        # 一句话说明
├── PROJECT-STATUS.md  # 本文档：项目完成情况快照
├── update.json      # 更新元数据（App 更新检查的核心文件）
└── release/         # 历史 APK 归档（18 个版本，约 220 MB）
    ├── xpeng-toolbox-v1.0.7.apk
    ├── ...
    └── xpeng-toolbox-v1.0.24.apk
```

## 三、update.json 现状（当前生效版本）

| 字段 | release 渠道 | debug 渠道 |
|------|-------------|-----------|
| versionName | 1.0.24 | 1.0.24 |
| versionCode | 48 | 48 |
| tag | v1.0.24 | v1.0.24 |
| apkUrl | Releases 直链 | Releases 直链（同 release 渠道） |
| sha256 | `72a128fa…14a0c49` | 同 release 渠道 |
| publishedAt | 2026-06-09T15:46:40Z | 同 |

- `notes`：`Automated CI/CD release from the private source repository.` —— 私有源码仓库配置了 CI/CD，发布时自动打 tag、传 APK、更新本 JSON。
- debug 渠道目前**没有独立构建**，仅指向最新 release APK。

## 四、版本历史

| 版本 | versionCode | 发布时间 | 备注 |
|------|------------|---------|------|
| v1.0.7 ~ v1.0.10 | 早期 | 早期 | 初始版本段 |
| v1.0.20 | — | 2026-06-09 之前 | 稳定迭代 |
| v1.0.21 | — | 2026-06-08 16:56 | 密集发布开始 |
| v1.0.22 | — | 2026-06-09 14:22 | 两天连发 |
| v1.0.23 | — | 2026-06-09 14:48 | 两天连发 |
| **v1.0.24（最新）** | 48 | **2026-06-09 15:47** | 当前线上版本，此后无更新 |

> 自 2026-06-09 起仓库处于**维护暂停状态**，近半年无新版本。

## 五、发布流程（推断）

根据提交信息（`Publish vX.Y.Z update`）与 update.json 的自动生成痕迹，现有流程为：

```
私有源码仓库 → CI/CD 构建 APK
    → 上传至本仓库 GitHub Releases（tag vX.Y.Z）
    → APK 归档进 release/ 目录
    → 更新 update.json（版本号 / sha256 / 链接）
```

## 六、已知事项与待改进点

1. **仓库体积**：18 个 APK（约 220 MB）全部提交进了 git 历史，克隆缓慢。若继续发版，建议 APK 只进 Releases、不进 git（或对 `release/` 做 LFS / 瘦身归档）。
2. **sha256 一致性**：更新 APK 时必须同步更新 `update.json` 中的 `sha256`，否则 App 端校验会失败。
3. **debug 渠道未独立**：目前 debug == release，后续如需灰度/测试通道，需要拆分构建与元数据。
4. **更新字段扩展空间**：可考虑增加 `forceUpdate`（最低可用版本）、`minVersionCode`、更新文案多语言等字段（需与 App 端解析逻辑同步）。

## 七、后续开发入口

- 源码：私有仓库（本仓库不含源码）
- 更新检查协议：`update.json`（见第三节字段说明）
- 发布产物：GitHub Releases + `release/` 目录
- 令牌管理：仓库操作所用的 PAT 存放于本机 `~/.claude.json`（GitHub MCP 配置）
