# Google JWKS Mirror

每小时从 Google 官方端点同步一次 OAuth2 公钥，并通过 GitHub Pages 提供只读 JSON。

- 数据源：`https://www.googleapis.com/oauth2/v3/certs`
- 镜像地址：`https://zhangjlfdf.github.io/google-jwks-mirror/google-jwks.json`
- 用途：OpenRobotService 谷歌登录 ID token 验签
