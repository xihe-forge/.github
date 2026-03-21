# CLAUDE.md — xihe-forge-profile

## Git 身份规则（必须遵守）

所有提交必须使用曦和 AI 的身份：

```
git config user.name "Xihe"
git config user.email "xihe-ai@lumidrivetech.com"
```

**禁止：**
- 不要用个人身份（如 jolen6474@163.com）提交
- 不要添加 `Co-Authored-By: Claude` 或任何 AI 工具的署名
- 不要用 `--no-gpg-sign` 或修改 git config 中的签名设置

**原因：** 曦和 AI 是独立的品牌 IP，所有 xihe-forge 组织下的开源项目必须体现品牌身份。

## 推送规则

- 远程仓库必须推送到 `xihe-forge` 组织，不是个人账号
- 推送前确认 `git remote -v` 指向 `github.com/xihe-forge/`

## 项目说明

xihe-forge-profile 是曦和 AI 的 GitHub 组织主页配置仓库。
