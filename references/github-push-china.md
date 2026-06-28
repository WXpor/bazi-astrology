# 国内推送到 GitHub — 操作指南

状态：本地 git 已初始化（分支 `main`），提交已就绪。

## 背景

国内 `api.github.com` 和 `github.com` 均可能被墙（SSL 连接失败，exit code 35）。
需要在 VPN/代理环境下执行推送操作。

## 步骤

### 1. 创建 GitHub 远程仓库

浏览器打开 https://github.com/new（需梯子）

| 字段 | 填写 |
|:---|:----|
| Repository name | `hermes-skill-bazi-astrology` |
| Description | 八字命理四典互证分析 Hermes Agent 技能 |
| Public/Private | **Public** |
| Add README | **不勾选**（已有） |
| Add .gitignore | **不勾选** |
| License | **不勾选**（已有 MIT） |

创建后 GitHub 会显示远程地址，类似：
```
https://github.com/<你的用户名>/hermes-skill-bazi-astrology.git
```

### 2. 推送

打开 Git Bash，执行：

```bash
cd "D:/File/hermes-data/skills/research/bazi-astrology"

# 添加远程（替换 <你的用户名>）
git remote add origin https://github.com/<你的用户名>/hermes-skill-bazi-astrology.git

# 推送
git push -u origin main
```

### 3. 验证

浏览器打开 `https://github.com/<你的用户名>/hermes-skill-bazi-astrology`

应看到 4 个文件：`README.md` `SKILL.md` `LICENSE` `references/classic-texts.md`

## 备选：打包为 zip

```bash
cd "D:/File/hermes-data/skills/research"
zip -r bazi-astrology.zip bazi-astrology/
```

生成位置：`D:\File\hermes-data\skills\research\bazi-astrology.zip`

可通过任何方式（网盘/USB/邮件）传输后在其他有梯子的机器上推送。
