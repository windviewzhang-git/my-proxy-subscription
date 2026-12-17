# 自动更新 V2RayN 订阅

本仓库使用 [beck-8/subs-check](https://github.com/beck-8/subs-check) 汇总公开订阅源、检测节点可用性并测速，再通过 GitHub Actions 和 GitHub Pages 发布订阅。

## 订阅地址

部署成功后：

- V2RayN/Base64 订阅：`https://windviewzhang-git.github.io/my-proxy-subscription/v2ray.txt`
- 明文节点列表：`https://windviewzhang-git.github.io/my-proxy-subscription/v2ray-raw.txt`

## 启用 Pages

进入仓库 Settings → Pages → Build and deployment，将 Source 设为 **GitHub Actions**。然后进入 Actions，手动运行 **Daily proxy subscription**。

工作流每天 UTC 00:17（北京时间 08:17）执行；首次运行建议手动触发。只有检测到有效订阅内容才会发布，失败时保留上一次 Pages 版本。

## 安全提醒

本项目仅处理公开订阅源。GitHub Pages 是公开网站，发布的节点地址、UUID、密码等信息任何人都可能读取。不要加入私人机场、个人订阅链接或任何未获授权的凭据。公开代理节点不可信，不应用于账号登录、支付或企业敏感数据传输。
