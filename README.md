# 求索影音 · 发布仓

只放发布物：APK、版本清单 `version.json`、资源热更新清单 `web.json`（+ 校验侧车 `web.json.sha256`）。

- 最新版本：1.6.0（versionCode 7），APK `apk/QiusuoMedia-1.6.0.apk`，size 67989465，sha256 `930e09188e614fd58881a72eeffe90d8cbe829820f5f64d7a4b66c05c948838f`
- 1.1.0 起只含 arm64-v8a（64 位手机）；1.1.0~1.6.0 签名相同，可直接覆盖安装；1.0.0 签名不同，需先卸载
- minSdk 24 / targetSdk 35，签名证书 CN=Qiusuo Media
- 下载：见 `version.json` 的 `apkUrl`
- 资源清单 `web.json` 当前 version 3（versionName 1.6.1，baselineVersion 1.6.0，minAppVersion 1.6.0，1174 字节）；配套 `web.json.sha256` 内容 `{"sha256":"5955390a56b52ad6c7a5f73f4281c38491c0ac204f1c54e6dd77534f4bf206a7","size":1174}`；改 web.json 必须同步改侧车

## 版本记录

| 版本 | versionCode | APK | size | sha256（前 12 位） | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 1 | apk/QiusuoMedia-1.0.0.apk | 15131618 | 8bc23dfe5d20 | 首个版本 |
| 1.1.0 | 2 | apk/QiusuoMedia-1.1.0.apk | 67940277 | 77327168b011 | 新增 libVLC 3.6.5 开源兜底引擎，万能解码；web 覆盖层握手/回滚校验；仅 arm64-v8a |
| 1.2.0 | 3 | apk/QiusuoMedia-1.2.0.apk | 67956665 | bc2174f21e08 | 新增视频横屏播放（横/竖屏切换、沉浸式全屏、横屏紧凑控制栏）；单测 155 项 |
| 1.3.0 | 4 | apk/QiusuoMedia-1.3.0.apk | 67956697 | 09b3cca532e8 | 新增全屏音乐播放页：顺序/列表循环/单曲循环/随机四种播放模式；五档音效；单测 169 项 |
| 1.4.0 | 5 | （已被 1.5.0 取代，apk 未入库） | 67989465 | c9ea3861286c | 音乐删除 + 在线视频禁下载 + 离线缓存管理页；单测 181 项。APK 中转链接过期未入库，功能并入 1.5.0 |
| 1.5.0 | 6 | apk/QiusuoMedia-1.5.0.apk | 67989465 | 09bb685d1b5e | 全面检查优化：播放记录与续播、来源分类、仅 Wi-Fi 缓存/缓存上限生效、我的收藏页、在线自动加载热门与真实时长、顺序播到末尾停住；含 1.4.0 全部功能；单测 187 项 |
| 1.6.0 | 7 | apk/QiusuoMedia-1.6.0.apk | 67989465 | 930e09188e61 | 轻量更新真正落地：web.json 侧车 sha256+size 校验（raw/jsDelivr 双源）、UpdatePolicy 三条件判定（1.6.1 面向 1.6.0）、握手后配置生效（片头片尾/默认模式/倍速/分类顺序/在线源地址）、只留上一版备份并回滚到上一版、APK 升级旧覆盖层作废、每 6 小时定时自查；单测 196 项 |

## 版本清单格式

```json
{ "version": "1.6.0", "versionCode": 7, "apkUrl": "...", "size": 0,
  "sha256": "小写十六进制", "minAppVersion": "1.0.0", "notes": "更新说明" }
```

## 轻量资源清单（web.json + web.json.sha256）

- 字段：`version`(int)、`versionName`(X.Y.Z)、`baselineVersion`、`minAppVersion`、`playDefaults`、`categorySortPreset`、`mediaSources`、`notes`（只允许 `WebOverlayPolicy` 白名单键）
- 客户端规则：侧车 sha256+size 校验 → 版本三条件（versionName ≥ 最新 APK 版本、baselineVersion = 当前内容版本、minAppVersion ≤ 本机版本、配置条目数 > 0）→ 覆盖前备份 `web.json.bak` → 握手后生效 → 10 秒未握手回滚到上一版 → APK 升级后旧覆盖层作废
- 发布 1.6.1 资源后，1.6.0 手机检查一次更新即可应用；装 1.7.0 后旧资源自动作废

## 发布检查（每次发版按顺序做）

1. `versionCode` 严格大于上一版，`versionName` 同步；
2. 构建签名 APK，记录真实 `size` 与 `sha256`（小写）；
3. APK 放 `apk/QiusuoMedia-<版本>.apk`，同名旧文件保留上一版；
4. 更新 `version.json`（改 web.json 则同步重算 `web.json.sha256`）；
5. `curl -I` 验证 raw 上 APK 返回 200 且 `content-length` 与 size 一致；
6. 计算远端下载后的 SHA-256 与本清单比对，一致才算发布成功。

## 无本机 git 凭据时的二进制搬运

用对应版本的 `.github/workflows/publish-x.y.z.yml`：把临时下载地址写进 `.release/apk-source-x.y.z.txt` 并 push 触发，Actions 下载 → `sha256sum -c` 校验 → 提交 `apk/*.apk` 入库。校验不过不会入库。

**注意**：临时 CDN 链接有效期很短，上传后要立刻 push 触发；超过几分钟未入库就先查 raw 是否 404，若 404 需重新上传换新链接再更新 marker 文件重跑。
