# Felix 原声发布包规则

- GitHub 项目中的 `skill/` 是开源版本的唯一开发源。
- 后续先修改项目中的 `skill/`，并在项目内执行验证；验证通过后，才复制到本地安装目录进行实际测试。
- 禁止未经比对就用 C 盘安装版本覆盖 GitHub 源码。
- 发布版本与 `VERSION`、`README.md` 和评测摘要保持一致。
- 只纳入可公开的说明、合成示例与精简评测摘要；不得加入私人样本、原始证据、账号、密钥或本机绝对路径。
- 保持 `skill/SKILL.md`、`skill/agents/openai.yaml` 与 `skill/references/voice-calibration.md` 的链接和术语一致。
- 每次更新运行 `quick_validate.py skill`，并检查 README 中的安装命令。
- 创建远程仓库、推送或公开发布必须获得用户明确授权。
