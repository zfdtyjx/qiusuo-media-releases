# 求索影音 · 发布仓

只放发布物：APK、版本清单 `version.json`、资源热更新清单 `web.json`。

- 最新版本：1.5.0（versionCode 6），APK `apk/QiusuoMedia-1.5.0.apk`，size 67989465，sha256 `09bb685d1b5e488fdbea4b0c21c07728f06160d5b6d5ef3732e3dea250217d7f`
- 1.1.0 起只含 arm64-v8a（64 位手机）；1.1.0~1.5.0 签名相同，可直接覆盖安装；1.0.0 签名不同，需先卸载
- minSdk 24 / targetSdk 35，签名证书 CN=Qiusuo Media
- 下载：见 `version.json` 的 `apkUrl`
- 资源清单 `web.json` 当前 version 2

## 版本记录

| 版本 | versionCode | APK | size | sha256（前 12 位） | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 1 | apk/QiusuoMedia-1.0.0.apk | 15131618 | 8bc23dfe5d20 | 首个版本 |
| 1.1.0 | 2 | apk/QiusuoMedia-1.1.0.apk | 67940277 | 77327168b011 | 新增 libVLC 3.6.5 开源兜底引擎，万能解码；web 覆盖层握手/回滚校验；仅 arm64-v8a |
| 1.2.0 | 3 | apk/QiusuoMedia-1.2.0.apk | 67956665 | bc2174f21e08 | 新增视频横屏播放（横/竖屏切换、沉浸式全屏、横屏紧凑控制栏）；单测 155 项 |
| 1.3.0 | 4 | apk/QiusuoMedia-1.3.0.apk | 67956697 | 09b3cca532e8 | 新增全屏音乐播放页：顺序/列表循环/单曲循环/随机四种播放模式；五档音效（标准/人声增强/臻享/动感低音/全景环绕）；单测 169 项 |
| 1.4.0 | 5 | （已被 1.5.0 取代，apk 未入库） | 67989465 | c9ea3861286c | 音乐删除（系统确认删本地/直接删缓存/只删在线记录）+ 在线视频禁下载 + 离线缓存管理页（完整存放地址、逐条删除）；单测 181 项。该版 APK 中转链接过期未入库，功能全部包含在 1.5.0 |
| 1.5.0 | 6 | apk/QiusuoMedia-1.5.0.apk | 67989465 | 09bb685d1b5e | 全面检查优化：播放记录与续播、来源分类、仅 Wi-Fi 缓存/缓存上限生效、我的收藏页、在线自动加载热门与真实时长、顺序播到末尾停住；含 1.4.0 全部功能；单测 187 项 |

## 版本清单格式

```json
{ "version": "1.5.0", "versionCode": 6, "apkUrl": "...", "size": 0,
  "sha256": "小写十六进制", "minAppVersion": "1.0.0", "notes": "更新说明" }
```

## 发布检查（每次发版按顺序做）

1. `versionCode` 严格大于上一版，`versionName` 同步；
2. 构建签名 APK，记录真实 `size` 与 `sha256`（小写）；
3. APK 放 `apk/QiusuoMedia-<版本>.apk`，同名旧文件保留上一版；
4. 更新 `version.json`；
5. `curl -I` 验证 raw 上 APK 返回 200 且 `content-length` 与 size 一致；
6. 计算远端下载后的 SHA-256 与本清单比对，一致才算发布成功。

## 无本机 git 凭据时的二进制搬运

用对应版本的 `.github/workflows/publish-x.y.z.yml`：把临时下载地址写进 `.release/apk-source-x.y.z.txt` 并 push 触发，Actions 下载 → `sha256sum -c` 校验 → 提交 `apk/*.apk` 入库。校验不过不会入库。

**注意**：临时 CDN 链接有效期很短，上传后要立刻 push 触发；超过几分钟未入库就先查 raw 是否 404，若 404 需重新上传换新链接再更新 marker 文件重跑。
