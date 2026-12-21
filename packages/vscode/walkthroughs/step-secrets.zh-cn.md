### 正则 + Shannon 熵密钥脱敏扫描

ShipShield 自动扫描代码、`.env` 配置与 Git Diff 中的 AWS、OpenAI、Anthropic、DeepSeek、GitHub、Stripe、Slack 令牌、PEM 私钥与数据库连接串。

- 所有检出密钥在引擎层强制遮住：服务商密钥只留公开的固定开头（`ghp_****`），密码写成 `****`。
- 原始密钥永不进入日志、MCP 返回体、证书或 Studio 界面。
