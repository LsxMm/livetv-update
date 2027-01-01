# 拾光直播 热更新仓库

App 启动时读取 `config.json` 与 `version.json`，地址按以下顺序尝试（国内镜像优先）：

- `https://gh-proxy.com/raw.githubusercontent.com/LsxMm/livetv-update/main/...`
- `https://raw.githubusercontent.com/LsxMm/livetv-update/main/...`
- `https://cdn.jsdelivr.net/gh/LsxMm/livetv-update@main/...`
- `https://fastly.jsdelivr.net/gh/LsxMm/livetv-update@main/...`

## config.json（热更新源与规则）

| 字段 | 说明 |
| --- | --- |
| `rev` | 配置版本号，变大后 App 才会采用并重建播放列表 |
| `sources` | 主播放列表地址，按顺序尝试，第一个解析出 ≥3 个频道的生效 |
| `extra_sources` | 追加清晰度线路的额外列表（按频道名合并） |
| `ad_patterns` | 广告/轮播源 URL 包含的关键字（小写子串匹配），命中的线路会被剔除 |

## version.json（整包更新）

| 字段 | 说明 |
| --- | --- |
| `versionCode` | 必须大于 App 当前 versionCode 才会触发更新 |
| `versionName` | 展示用版本名 |
| `sha256` | APK 的 SHA-256，下载后校验一致才拉起安装 |
| `size` | APK 字节数（展示用） |
| `apkUrls` | APK 下载地址数组，逐个尝试；只要有一个 sha256 通过即可 |
| `notes` | 更新说明 |

更新 APK 的步骤：把新 APK 放进仓库根目录并 `git push`（可同时 `gh release create` 打 tag），把 `versionCode`、`versionName`、`sha256`、`size` 改成新值，把 `apkUrls` 里文件名/版本号换成新的。

## 生效时间

GitHub raw 有约 5 分钟缓存，jsDelivr 分支缓存可能更久；App 启动时会同时查询全部镜像并采用 `versionCode`/`rev` 最大的那份，所以发布后一般 5 分钟内生效。
