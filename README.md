# AA记账本 · 公开发布仓（Releases）

本仓库是 **AA记账本**（包名 `cn.rwxpc.travelaa`）唯一的**官方发布渠道**。这里只分发**版本信息**与 **APK 安装包**，不包含任何应用源码。

- 📦 **源码仓**（私有）：[rwxpc/travel-aa](https://github.com/rwxpc/travel-aa) —— 开发、构建与代码历史，不对外公开。
- 🚀 **发布仓**（本仓库，公开）：版本信息 + APK，供用户下载与 App 内「检查更新」使用。

> 应用内的「检查更新」会匿名请求本仓库的 `releases/latest`，因此本仓库**必须保持公开**，否则更新检测会失败。

---

## 📥 下载安装

前往本仓库的 [Releases](https://github.com/rwxpc/travel-aa-releases/releases) 页面，下载最新版本 Assets 中的 APK 安装包（文件名形如 `AAjizhangben-v1.4.0.apk`，安装后应用名为「AA记账本」）：

1. 下载 APK 到手机；
2. 点击安装（首次需在「设置 → 安全」中允许安装未知来源应用）；
3. 已装旧版本可直接覆盖安装，**账目数据会保留**。

环境要求：Android 7.0 及以上；「检查更新」功能需联网访问 GitHub API。

---

## 📂 目录结构

```
.
├── README.md        # 本说明文件
├── version.json     # 最新版本元数据（版本号、版本码、更新日志、APK 信息、校验值）——机器/人工可读
├── apk/             # APK 归档（当前及历史版本安装包）
│   └── AAjizhangben-vX.Y.Z.apk
└── Releases         # GitHub Releases：tag=vX.Y.Z，正文为更新日志，Assets 挂载 APK
                     #   ↑ App「检查更新」读取的接口（releases/latest）
```

- `version.json`：结构化的版本信息，便于脚本、镜像站或人工快速读取当前版本。
- `apk/`：APK 文件归档，与 Releases 的 Assets 内容一致，作为直链下载与备份。
- **Releases**：App 内「检查更新」的数据源——`tag_name` 作为最新版本号，`html_url` 作为下载页，Assets 提供 APK 下载。

---

## 🔄 双仓协作方式

| 仓库 | 可见性 | 职责 | 是否含源码 | 是否含 APK |
| --- | --- | --- | --- | --- |
| `rwxpc/travel-aa` | 私有 | 源码开发、版本注入、CI 构建、代码历史 | ✅ | ❌ |
| `rwxpc/travel-aa-releases`（本仓库） | 公开 | 版本信息 + APK 分发、App 更新检测 | ❌ | ✅ |

发布流程（每次发版）：
1. 在**私有源码仓**改代码 → 升级 `native/app-version.json` → 运行 `python native/apply_version.py` → 重新构建 APK；
2. 将 APK 与更新日志**发布到本公开仓**：更新 `version.json`、上传 `apk/AAjizhangben-vX.Y.Z.apk`、创建 Release（tag `vX.Y.Z` + 更新日志 + APK 附件）；
3. App 内「检查更新」自动读取本仓 `releases/latest`，比对版本号，提示下载。

源码永远不会进入本公开仓；用户与更新检测只需访问本仓即可。

---

## 🧾 应用信息

| 项目 | 内容 |
| --- | --- |
| 应用名称 | AA记账本 |
| 包名 | `cn.rwxpc.travelaa` |
| 开发者 | 任我行电脑工作室 |
| 微信号 | rwxpc8 |

> ⚠️ 账目数据全部保存在本机，卸载 App 会同时清除数据，建议定期用「导出账单数据」做备份。
