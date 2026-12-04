---
tags:
  - obsidian
  - git
  - setup
---

# Obsidian 与 GitHub 环境配置及换机恢复指南

> **用途**：完整记录本机 Obsidian 知识库与 GitHub 仓库的配置，供换电脑时按步骤一键恢复。
> **最后更新**：2026-12-04
> **维护人**：fanchangqing

## 1. 核心信息速查表

| 项目 | 值 |
|---|---|
| GitHub 仓库 | `https://github.com/fcq1102/docs` |
| 本地仓库路径 | `G:\Documents\docs` |
| 当前分支 | `main` |
| Git 用户名 | `fanchangqing` |
| Git 邮箱 | `fcq1102@hotmail.com` |
| Git 版本 | 2.56.1.windows.1（系统版） |
| Git 安装路径 | `E:\Program Files\Git` |
| Obsidian 版本 | 1.15.1 |
| Obsidian 安装路径 | `D:\软件\Obsidian\Obsidian.exe` |
| **Vault 根目录** | **`G:\Documents\docs`（即仓库根，不是子目录）** |
| 笔记内容目录 | `Obsidian库/`（仓库内的子目录） |
| Git 插件 | `obsidian-git` 2.44.0 |

## 2. 关键设计决策（换机时别改错）

1. **Vault 根 = 仓库根**。obsidian-git 插件只在 vault 根目录查找 `.git`，**不会向上查找**。所以 Obsidian 打开的是 `G:\Documents\docs`，笔记都放在里面的 `Obsidian库/` 子目录。切勿把 vault 直接指向 `Obsidian库/`，否则插件报 "can't find a valid git repository"。
2. **Obsidian 个人使用完全免费**，无需注册、无需手机号激活、无订阅。任何要求"手机号激活 / 订阅课程 / 远程协助"的页面都是钓鱼网站，一律不理。
3. **Vault 内所有配置都是相对路径**（`Obsidian库/...`），换机后只要保持目录结构不变，无需修改；只有 Obsidian 的 vault 注册路径是绝对路径，换机需重新注册。

## 3. Git 安装与配置

### 3.1 安装
- 官方：`https://git-scm.com/download/win`；国内下载慢可用淘宝镜像 `https://npmmirror.com/mirrors/git-for-windows/`。
- 本机已静默安装到 `E:\Program Files\Git`，版本 2.56.1。
- 注意：WorkBuddy 自带便携版 Git（2.55.0），当前会话 PATH 可能优先指向它；新开的终端才用系统版。功能无差异，不影响使用。

### 3.2 身份配置（换机必做）
```bash
git config --global user.name "fanchangqing"
git config --global user.email "fcq1102@hotmail.com"
```
验证：
```bash
git config --global user.name
git config --global user.email
```

### 3.3 仓库
- 远程：`https://github.com/fcq1102/docs.git`（HTTPS，TOKEN 由凭据管理器保存）
- 分支：`main`
- 克隆：`git clone https://github.com/fcq1102/docs.git G:\Documents\docs`

## 4. Obsidian 安装与验证

### 4.1 安装
- 官网：`https://obsidian.md`（Download），个人免费。
- 安装包来自官方 GitHub release：`obsidianmd/obsidian-releases`，国内可用 `https://gh-proxy.com/` 前缀加速。
- 本机安装包 `Obsidian-1.15.1.exe` 校验值：
  - SHA256：`218c7d30acc065355ce94719dd996d5e2a2347cde3811ea5dc29380583f02b58`
  - Authenticode 签名：`Dynalist Inc`（校验通过）
- 本机实际安装路径：`D:\软件\Obsidian\Obsidian.exe`（不是默认 C 盘，静默安装时指定的）。

### 4.2 Vault 注册配置
配置文件：`%APPDATA%\obsidian\obsidian.json`（即 `C:\Users\Administrator\AppData\Roaming\obsidian\obsidian.json`）
```json
{"vaults":{"a1b2c3d4e5f6g7h8":{"path":"G:\\Documents\\docs","ts":1795945200000,"open":true}}}
```
- `path` 必须是仓库根 `G:\Documents\docs`，换机后按新路径改。
- 更省事的做法：装好 Obsidian 后用界面 `Open folder as vault` 选中仓库根，它会自动写入这条配置（vault id 自动生成的随机串即可，不必沿用上面的占位 id）。
- 若出现 `ENOENT` 警告，检查 vault id 对应的 `%APPDATA%\obsidian\<vault-id>.json` 是否存在，缺失就补一个 `{}`。

## 5. Vault 目录结构与关键配置

### 5.1 目录结构（PARA）
```
G:\Documents\docs\                  ← vault 根 = git 仓库根
├── .git\                          ← git 元数据
├── .obsidian\                     ← Obsidian 配置（在 vault 根，插件才能用）
│   ├── app.json
│   ├── templates.json
│   ├── bookmarks.json
│   ├── community-plugins.json
│   └── plugins\obsidian-git\      ← Git 插件
├── agent.md                       ← AI 协作规则
└── Obsidian库\                    ← 笔记内容
    ├── 00-Inbox\                  ← 新笔记默认落这里
    ├── 01-项目\
    ├── 02-领域\
    ├── 03-资源\
    │   ├── 技术笔记\
    │   ├── 术语对照\
    │   └── 附件\
    ├── 04-归档\
    └── 模板\
```

### 5.2 app.json（新建位置 / 附件位置）
```json
{
  "showInlineTitle": true,
  "attachmentFolderPath": "Obsidian库/03-资源/附件",
  "newFileLocation": "folder",
  "newFileFolderPath": "Obsidian库/00-Inbox",
  "alwaysUpdateLinks": true,
  "useMarkdownLinks": false,
  "showLineNumber": true,
  "readableLineLength": true
}
```

### 5.3 templates.json（模板目录）
```json
{
  "folder": "Obsidian库/模板",
  "format": "YYYY-MM-DD",
  "templatePlaceholder": ""
}
```

### 5.4 community-plugins.json
```json
["obsidian-git"]
```

### 5.5 bookmarks.json（含「高频」书签组）
```json
{
  "items": [
    {"type": "file", "ctime": 1796361815830, "path": "Obsidian库/00-Inbox/试试.md", "title": "1111"},
    {"type": "group", "ctime": 1796362296699, "title": "高频", "items": [
      {"type": "file", "ctime": 1796362296700, "path": "Obsidian库/模板/月报模板.md"},
      {"type": "file", "ctime": 1796362296701, "path": "Obsidian库/03-资源/术语对照/OMS-M3接口术语.md"},
      {"type": "file", "ctime": 1796362296702, "path": "Obsidian库/01-项目/示例-CPF冠军项目.md"},
      {"type": "file", "ctime": 1796362296703, "path": "Obsidian库/03-资源/技术笔记/Git速查.md"}
    ]}
  ]
}
```

### 5.6 .gitignore（忽略运行态文件）
```
.DS_Store
**/.DS_Store
Thumbs.db

# Obsidian 运行时文件
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/cache/
.trash/
```

## 6. 自动同步配置（obsidian-git 插件）

- 插件：`Vinzent03/obsidian-git` 2.44.0，文件放在 `.obsidian/plugins/obsidian-git/`（`main.js`、`manifest.json`、`styles.css`、`data.json`）。
- 配置 `data.json` 关键字段：
```json
{
  "commitMessage": "vault backup: {{date}}",
  "autoCommitMessage": "vault backup: {{date}}",
  "commitDateFormat": "YYYY-MM-DD HH:mm:ss",
  "autoSaveInterval": 2,
  "autoPushInterval": 10,
  "autoPullInterval": 10,
  "autoPullOnBoot": true,
  "gitTimeout": 120,
  "autoBackupAfterFileChange": false,
  "disablePush": false,
  "pullBeforePush": true,
  "showStatusBar": true,
  "showBranchStatusBar": true,
  "differentIntervalCommitAndPush": false,
  "basePath": "",
  "syncMethod": "merge"
}
```
- 含义：**每 2 分钟自动 add+commit+pull+push 一次**；启动时自动拉取；push 前先 pull。关闭"停止编辑触发"避免打字停顿就提交产生碎片。
- 手动命令：`Ctrl+P` → `Git: Push`（只推送）或 `Git: Commit-and-sync`（提交+同步）；左侧源码控制视图可看变更。
- 插件需 Obsidian 设置里启用：Settings → Community plugins → 开启 Git（首次会生成 `obsidian_askpass.sh` 确认激活）。

## 7. 换机恢复步骤（照做即可）

1. **装 Git**：官网/镜像下载安装，验证 `git --version`。
2. **配身份**：执行 3.2 的两条 `git config --global` 命令。
3. **克隆仓库**：`git clone https://github.com/fcq1102/docs.git G:\Documents\docs`（路径可换，但建议保持一致）。若 GitHub 弹登录，用浏览器 OAuth 或 Personal Access Token。
4. **装 Obsidian**：官网下载安装（校验 SHA256 与签名，见 4.1）。
5. **打开 Vault**：启动 Obsidian → `Open folder as vault` → 选中 `G:\Documents\docs`（仓库根，不是 `Obsidian库/`）。
6. **启用 Git 插件**：Settings → Community plugins → Browse → 搜 `Git`（Vinzent03）安装并启用；或直接从本仓库的 `.obsidian/plugins/obsidian-git/` 复制（仓库已带插件文件）。确认 `community-plugins.json` 含 `obsidian-git`。
7. **校验配置路径**：克隆下来的 `app.json`/`templates.json`/`bookmarks.json` 都是相对路径，只要目录结构不变就无需改；确认 `Obsidian库/` 各子目录存在。
8. **验证自动同步**：在 `00-Inbox` 随便写一个笔记 → 等 2 分钟 → `git log --oneline -3` 看到 `vault backup: 日期` 的新提交，且 `git status -sb` 显示 `## main...origin/main`（无 ahead/behind）即成功。

## 8. 踩坑记录（避免重复踩）

| 现象 | 原因 | 解决 |
|---|---|---|
| 插件报 "can't find a valid git repository" | vault 指向了子目录 `Obsidian库/` | vault 根必须指向仓库根 `docs` |
| 改了 `.obsidian` 配置不生效 / 被还原 | Obsidian 开着时退出会用内存旧配置覆盖 | **先完全退出 Obsidian 再改配置**，改完重启 |
| 工具启动的 Obsidian 进程"消失"、配置没加载 | 工具会话结束会回收其启动的进程 | 必须由用户手动在桌面完整重启 Obsidian（所有 Obsidian.exe 进程结束再开）|
| 标签面板不显示标签 | 中文标签 / `#` 紧贴中文冒号 Obsidian 不认 | 标签写成**独立行 + 行首英文 `#`**，如单独一行 `#CPF`；中文说明另起一行 |
| `github.com` 推送 502 / schannel 错误 | 环境代理 `http_proxy=127.0.0.1:52686` 间歇抖动 | 稍后重试即可成功；`gh-proxy.com` 只支持下载不支持 push（405）|
| ENOENT 警告 | vault id 对应的 `<id>.json` 缺失 | 在 `%APPDATA%\obsidian\` 补一个 `{}` 文件 |
| 中文路径 git 输出乱码 | Git 默认转义中文 | `git -c core.quotepath=false status` / `git ls-files` |

## 9. 常用命令速查

```bash
cd /g/Documents/docs
git status -sb                 # 看同步状态（ahead/behind）
git log --oneline -5           # 看最近提交
git pull --rebase              # 拉取远程
git push                       # 推送
git add -A && git commit -m "说明"   # 手动提交
```

#obsidian #git #setup
