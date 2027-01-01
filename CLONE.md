# FlClash 分身（clone build）说明

本仓库是 [chen08209/FlClash](https://github.com/chen08209/FlClash) 的分身构建分支，
产物可与官方 FlClash **同时安装**、数据完全独立。

## 与上游的差异（只有四处）

| 位置 | 改动 | 原因 |
| --- | --- | --- |
| `android/app/build.gradle.kts` | `applicationId` = `com.follow.clash.clone` | 与原版共存、独立 `/data/data` 目录。`namespace` 与 Kotlin 包路径**不动**，所以 `Components.kt` 里硬编码的类名和 MethodChannel 名仍然正确 |
| `android/common/src/main/res/values/strings.xml` | `app_name` = `FlClash 2`，`service_channel_name` = `FlClash 2 Service` | 桌面图标名、通知渠道名区分 |
| `android/app/src/main/res/**` | 图标右下角加橙色「2」角标 | 自适应图标走 `ic_launcher_foreground_clone.xml`（layer-list 叠加 `ic_launcher_badge.xml`），旧式图标直接改 webp |
| `lib/common/constant.dart` | `repository` → `deepseeknb12/flclash-clone` | 自更新检查不再指向官方 release，避免引导下载官方 APK（签名/包名都装不上） |

Manifest 里所有 action / authority / permission 上游已用 `${applicationId}`，因此无需改动。

## 构建

- 只跑 `.github/workflows/clone-android.yml`：`workflow_dispatch` 或 push 到 `main` 且改动命中 `paths`。
- 环境：Flutter 3.50.0 / Go 1.27.1 / NDK r28c / JDK 17 / `dart tool/package.dart android --env stable --arch arm64`。
- 产物：`dist/FlClash-dev-<version>-android-arm64.apk`（只出 arm64-v8a；0.9.4 起上游改了打包入口与产物命名，HEAD 不在 v* tag 上时版本会带 nightly 后缀）。
- **产物以 Release 资产发布**（tag `clone-r<run_number>`），不用 Actions artifact：
  该账号的 Actions 存储配额已满，`upload-artifact` 会直接失败；Release 资产不占这个配额。
- runner 必须先用 "Free disk space" 步骤腾空间（删 dotnet / 预装 NDK / ghc / CodeQL / boost / swift）：
  ubuntu-latest 默认可用约 14 GB，Flutter + NDK r28c + gomobile + Gradle 会写满。
- **不要给 `setup.dart` 加 `-v`**：verbose 日志本身就能把 runner 的盘写爆（第一次失败就是这么来的）。
- 上游的 `.github/workflows/build.yaml` 在**私有仓库**下 push 时全部 job 会被 `if` 跳过，不会偷跑分钟数；不要手动 dispatch 它。

## 签名

- keystore：`/srv/workspace/.secrets/flclash-clone-release.jks`（PKCS12，RSA 4096，有效期至 2054-04-02）
- 别名 `flclash-clone`，密码在同目录 `flclash-clone-keystore.txt`
- GitHub secrets：`KEYSTORE`（base64）/ `KEY_ALIAS` / `STORE_PASSWORD` / `KEY_PASSWORD`
- 证书 SHA-256：`11:E6:BC:47:D1:C9:B7:8A:00:B6:4A:D0:B0:06:32:51:56:32:32:D9:35:85:9C:AB:F4:14:C7:A1:30:D9:01:9E`

**以后升级必须用同一把 keystore**，否则覆盖安装会 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。

## 跟随上游更新

当前基线：上游 `v0.9.4`（2027-01-01 升级）。要升级到指定版本时 rebase 到对应 tag，
不要直接跟 `upstream/main`（main 通常已超前多个未发布版本）。

```bash
cd /srv/workspace/flclash-clone
git fetch upstream main
git rebase upstream/main          # 四处改动若有冲突，按上表重新落
git push origin main              # 触发 CI
```

上游若改了 `android/app/build.gradle.kts` 的 `applicationId` 行、`strings.xml`、
图标目录结构或 `constant.dart` 的 `repository` 常量，rebase 会冲突——这是预期的，
冲突时保留本仓库的分身值。

## 已知限制

1. **同一时刻只能有一个 FlClash 占用 VPN**：安卓只允许一个 `VpnService` 处于活动状态，
   开第二个 TUN 会把第一个顶掉。两个分身可以共存、各自独立配置，但不能同时开 TUN 代理。
2. 自更新：`repository` 指向本仓库，但本仓库 Release 的 tag 是 `clone-rN`（不是 `v<version>`），
   应用内 `compareVersions` 只解析数字版本，检查更新仍不可用。
   以后若要启用，需以 `v<version>` 发 Release，资产名用
   `FlClash-dev-<version>-android-arm64.apk`，并附 `FlClash-dev-<version>-SHA256SUMS`。
3. Android TV 图标（`mipmap-television-*`、`ic_launcher_foreground_tv.xml`）未加角标。
4. debug 构建的包名是 `com.follow.clash.clone.dev`（上游的 `applicationIdSuffix` 保留）。
5. 快捷磁贴、`clash://` 深链会同时出现两份（系统会弹选择器），属正常现象。
