# Claude Code 配置备份

此仓库备份 Claude Code 的配置文件，不包含敏感信息。

## 备份内容

- `CLAUDE.md` - 全局规则
- `rules/` - 规则目录（按主题组织）
- `skills/` - 技能链接
- `settings.json.example` - 配置模板

## 恢复配置

1. 复制 `settings.json.example` 为 `settings.json`
2. 在 `settings.json` 中填入你的 API token
3. 复制其他配置文件到 `~/.claude/`

## 注意

- `settings.json` 包含敏感信息，已被 .gitignore 排除
- 项目特定的 auto memory 不会被备份
