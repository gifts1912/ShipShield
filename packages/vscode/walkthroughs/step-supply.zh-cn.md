### 可疑依赖包与传染性许可证检查

自动审计 `package.json`、`requirements.txt`、`pyproject.toml` 与 `go.mod`：

- **包名检查**：和常用 npm、PyPI 包比对，找出仿冒名和已知的 AI 编造名；没有锁文件时，列出常用包清单里没有的名字请你先确认。包名不会拿到网上去查，判断不了包是否真的存在。
- **高危安装钩子拦截**：阻断 `preinstall` / `postinstall` 中的 `curl | sh`、`eval` 与 base64 混淆执行。
- **CycloneDX 1.5 SBOM 与许可证门禁**：在 MIT/Apache/商业项目中精准拦截 `AGPL-3.0`、`GPL-3.0`、`SSPL-1.0`、`CC-BY-NC` 与 `UNLICENSED`。
