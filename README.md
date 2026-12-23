# 求索影音 · 发布仓

只放发布物：APK、版本清单 `version.json`、资源热更新清单 `web.json`。

- 最新版本：1.3.0（versionCode 4），APK `apk/QiusuoMedia-1.3.0.apk`，size 67956697，sha256 `09b3cca532e880a4dacd19c5524c59b46a349935d6f07bda75e7fd88cdb47126`
- 1.1.0 起只含 arm64-v8a（64 位手机）；1.1.0/1.2.0/1.3.0 签名相同，可直接覆盖安装；1.0.0 签名不同，需先卸载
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

## 版本清单格式

```json
{ "version": "1.3.0", "versionCode": 4, "apkUrl": "...", "size": 0,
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
