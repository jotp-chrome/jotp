# JOTP

JOTP 是一套开源的私有两步验证（2FA/OTP）工具：Chrome 扩展和 iOS/macOS App 共用同一个加密仓库，并通过自建的 Cloudflare Worker 同步。二维码、TOTP/HOTP、Steam、Battle.net 等验证码都在本地生成。

这个仓库是项目的总入口，只放使用说明和仓库索引；代码公开，个人部署配置不在本仓库中保存。

## 仓库

| 仓库 | 用途 | 可见性 |
| --- | --- | --- |
| [`jotp-client`](https://github.com/jotp-chrome/jotp-client) | Chrome 扩展 + iOS/macOS Flutter 客户端 | Public |
| [`jotp-worker`](https://github.com/jotp-chrome/jotp-worker) | Cloudflare Worker 同步服务 | Public |

## Chrome 扩展

```bash
git clone https://github.com/jotp-chrome/jotp-client.git
cd jotp-client
npm ci
npm run chrome
```

打开 `chrome://extensions`，启用开发者模式，选择“加载已解压的扩展程序”，指向生成的 `chrome/` 目录。

正式打包使用：

```bash
npm run chrome:store
```

上传的 ZIP 应包含 `chrome/` 里的文件，`manifest.json` 位于 ZIP 根目录。

## iOS / macOS App

Flutter 客户端位于 `jotp-client/clients/jotp_flutter`。

```bash
cd jotp-client/clients/jotp_flutter
~/development/flutter/bin/flutter pub get
~/development/flutter/bin/flutter build ios --release --no-codesign
```

构建产物是未签名 IPA，使用你自己的证书和描述文件签名后安装；不要在网络上传未签名包给他人。macOS 可直接用 Xcode 打开 `macos/Runner.xcworkspace` 构建。

## 私有同步

1. 从 `jotp-worker` 部署 Worker：

```bash
cd jotp-worker
npm ci
npx wrangler login
npx wrangler deploy
npx wrangler secret put AUTH_TOKEN
```

2. 在 JOTP 的「Cloudflare 同步」/「Private sync」中填入 Worker 地址、服务令牌和加密密钥。第一台设备连接后，Worker 会把该仓库绑定到这个加密密钥。
3. 其他设备可以手动输入同样的三项配置，或在已配置的设备上打开「显示配置二维码」，再到新设备用「扫码导入配置」扫描。二维码包含服务令牌和加密密钥，等同于完整同步凭据，不要截图或转发。
4. 自动同步会在启动、回到前台、解锁仓库和保存改动后检查云端；也可以手动点「Sync now」。

部署配置和个人同步凭据只在本地或私有环境中保存，不提交到本仓库或客户端仓库。

## 安全约定

- **服务令牌**只负责访问 Worker；**加密密钥**只在本机用于派生 AES/HMAC 密钥，不会发给 Worker。
- 两个密钥必须不同；JOTP 会拒绝相同的值。
- 同步二维码和凭据按密码级材料管理，不要提交到任何公开位置。
- 覆盖安装 JOTP 前先导出备份或确认 Cloudflare 同步；签名证书变化可能导致 Keychain 中的旧仓库密钥不可访问。
- 本仓库、客户端仓库和 Worker 仓库都不应出现真实服务令牌、加密密钥、证书或描述文件。

## 版本

当前客户端版本：JOTP 1.1.0（iOS/Flutter 1.1.0+2）。
