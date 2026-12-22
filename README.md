# 求索影音 · 发布仓

只放发布物：APK、版本清单 `version.json`、资源热更新清单 `web.json`。

- 最新版本：1.0.0（versionCode 1）
- minSdk 24 / targetSdk 35，签名证书 CN=Qiusuo Media
- 下载：见 `version.json` 的 `apkUrl`

## 版本清单格式

```json
{ "version": "1.0.0", "versionCode": 1, "apkUrl": "...", "size": 0,
  "sha256": "小写十六进制", "minAppVersion": "1.0.0", "notes": "更新说明" }
```

## 发布检查（每次发版按顺序做）

1. `versionCode` 严格大于上一版，`versionName` 同步；
2. 构建签名 APK，记录真实 `size` 与 `sha256`（小写）；
3. APK 放 `apk/QiusuoMedia-<版本>.apk`，同名旧文件保留上一版；
4. 更新 `version.json`；
5. `curl -I` 验证 raw 上 APK 返回 200 且 `content-length` 与 size 一致；
6. 计算远端下载后的 SHA-256 与本清单比对，一致才算发布成功。
