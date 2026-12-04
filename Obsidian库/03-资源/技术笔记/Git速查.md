# Git 速查

标签（版本控制）：
#git

> 本机已装 Git 2.56.1（E 盘），全局身份已配：`fanchangqing / fcq1102@hotmail.com`

## 常用命令

| 场景 | 命令 |
|------|------|
| 初始化仓库 | `git init` |
| 查看状态 | `git status` |
| 提交 | `git add . && git commit -m "msg"` |
| 推送 | `git push` |
| 拉分支 | `git checkout -b <branch>` |
| 看日志 | `git log --oneline` |

## 把本知识库用 Git 同步

```bash
cd "G:/Documents/workbuddy/2026-11-29-14-48-13/My Vault"
git init
git remote add origin <你的 gitee 私有库地址>
git add . && git commit -m "init vault"
git push -u origin main
```

## 关联

- [[02-领域/OMNIHUB运维]]
