# 跨终端记忆快照

> WorkBuddy 跨终端 / 跨会话历史信息与长期记忆汇总，用于上下文延续与身份对齐。
> 敏感凭证均已脱敏，不在此文件留存。

- schema 版本：1.0
- 生成时间：2026-11-26T15:20:00+08:00

## 1. 所有者

| 字段 | 值 |
|------|-----|
| 姓名 | 范长青 |
| 昵称 | 老大 |
| 城市 | 上海 |
| 助手名 | 小城 |
| GitHub | fcq1102 |
| 雇主 | 商派 Shopex（vendor 方） |
| 主角色 | Coach 奢侈品 OMS 运维工程师 |
| 次角色 | vendor 方项目经理（B2B 商城等交付项目） |
| 在职状态 | 试用期（需产出试用期工作总结报告） |

## 2. 沟通风格

### 2.1 语言

| 场景 | 语言 |
|------|------|
| 日常 / 技术 | 简体中文 |
| 商务邮件 | 英文（习惯多轮迭代润色至满意） |

### 2.2 表达习惯

1. 简短指令式中文表达，如「开试一次」「最近的一份」
2. 结论先行，决策时倾向直接选编号选项（常选第一个），不需详细解释
3. 一次问一个实际问题再深入追问；常在同一对话切换多个不相关话题
4. 初始方法失败时会尝试多种替代方案
5. 不满意时常直接说「重新生成」，倾向整篇重做而非增量微调

### 2.3 输出偏好

1. 结构化输出：表格、字段定义表、错误码表、双语逐词翻译表
2. 会议纪要保留英文术语原文并标注出处（时间戳 + 发言人）
3. 产出要求 PPT-ready（可直接放入 PPT）并附中文分析摘要
4. 翻译 PDF 时保留原页面结构、内容顺序与图片（含图片内文字）
5. 图表风格先确认现状 / 术语，再迭代：柱状 → 堆叠 → 按优先级堆叠

## 3. 长期规则

1. 文档管理统一走 GitHub：生成的文档默认用 GitHub 仓库管理（建版本、提交变更、追踪历史），文档仓库为 `fcq1102/docs`
2. GitHub 读写走本机钥匙串 token + api.github.com，连接器 GitHub App 无写权限；禁止明文落盘凭证
3. 工作文件统一放指定目录（路径已脱敏），文档根目录固定
4. npm 已配淘宝镜像；Homebrew 已配国内镜像

## 4. 工作背景

### 4.1 主要领域

1. Coach 奢侈品 OMS 日常运维（SFTP：WMS sftp_prod_wms / LMS sftp_prod_lms，含 RET/SHP/STORE_MASTER CSV）
2. OMNIHUB / omniportal 运营与账号权限管理、portal 适配器业务流程
3. 玛氏（Mars）旗下「冠军」项目 CPF Project Plan_Global（目标节点 2026-08-16）
4. 玛氏二期 OMS-SAP 对账数据源规范
5. China RTM OMS↔M3 接口文档维护
6. 安全合规：ISO 27001 年审、SOC 2 Type 2、BC/DR、供应商尽调、Snyk 漏洞报告
7. B2B 商城项目（vendor 方项目经理）：ICP 备案 / 网安等保 / 公安联网备案

### 4.2 周期性交付物

1. OMNIHUB / omniportal 日常运维月报（含日常运维日志）
2. Shopex TAP OMS 月报（物流 / OMS-WMS / Portal 等服务器维度）
3. 含服务器维度的运维周报
4. 面向甲方的 B2B 商城项目周报 / 月报
5. 试用期工作总结报告

### 4.3 关键项目

| 项目 | 范围 | 备注 |
|------|------|------|
| CPF 冠军项目 | OMS↔M3 接口/API 评审（信用余额、返利、SSO），MS/CPF 团队间协作 | 截止 2026-08-16 |
| B2B 商城项目 | ICP/网安等保/公安联网备案合规流程；协助甲方提供生产/测试域名、微信开放平台资质 | vendor 方项目经理 |
| China RTM 接口文档 | CustomerOrder / InventoryBalance / ProductMaster / CustomerAddresses / CustomerMaster | |
| 安全合规翻译 | 「2026 商派安全解决方案」28 页中文 PDF 英文化（保留页面结构与图片内文字）；安全/审计问卷中英逐词对照表 | |

## 5. 近期动态

1. 打通 GitHub 文档仓库：连接器只读、gh CLI 受网络与 Intel Mac 限制装不上，最终从钥匙串取 GitHub Desktop token 走 API 实现读写
2. 在 `fcq1102/docs` 建立四大目录结构：运维、项目交付、合规、接口文档，各含归档范围说明
3. 封装 `.workbuddy/scripts/gh_docs.py` 支持中文路径的 list/read/write/delete
4. 持续推进 CPF 冠军项目 OMS↔M3 接口评审与 B2B 商城备案流程
5. 按月输出 OMNIHUB 与 Shopex TAP OMS 运维月报
6. 处理 Snyk 漏洞报告、ISO 27001 年审与供应商尽调问卷
7. 撰写账号安全类 BRD/PRD（密码策略、登录验证），采用表格 + 编号章节结构

## 6. 工具环境

| 项 | 说明 |
|----|------|
| 操作系统 | macOS（Intel x86_64） |
| Shell | zsh |
| Homebrew | 已配国内镜像；Intel 新版无 gh bottle，源码编译不可行 |
| 网络 | 仅 api.github.com 可达；github.com 下载 / git clone:443 被代理拦截 |

### 6.1 GitHub 访问

| 项 | 说明 |
|----|------|
| token 来源 | macOS 钥匙串 service: GitHub - https://api.github.com（GitHub Desktop 登录凭证，gho_ 开头） |
| token 前缀 | gho_（脱敏） |
| 存储方式 | 不明文落盘，实时从钥匙串读取 |
| 辅助脚本 | `.workbuddy/scripts/gh_docs.py` |
| 连接器状态 | github 连接器已连接，GitHub App 有读权限、无写权限（403 Resource not accessible by integration） |

### 6.2 其他工具

| 类别 | 工具 |
|------|------|
| 编辑器 | VS Code（Remote Tunnel 支持手机端开发）、Terminal Claude Code（主力）、Codex CLI |
| 协作 | Microsoft Teams（跨国会议，含英文转录）、飞书（OMNIHUB 多维表格、知识库）、语雀（IT 流程文档）、TB/TAPD（任务跟踪） |
| AI 工具 | WorkBuddy ≥4.6.4（Claw 集成手机微信）、Claude Code、Codex CLI |
| 调试端口 | Chrome 远程调试端口 9222/9223/9333/9229（按需开启） |

## 7. 安全说明

- 脱敏状态：已脱敏
- 排除项：GitHub token 明文、SFTP 账号密码与路径、飞书多维表格 base_token、个人邮箱等凭证
- 策略：凭证类信息一律从钥匙串或安全存储实时读取，禁止写入文档 / JSON / 日志

## 8. 延续性

| 项 | 内容 |
|----|------|
| 记忆文件 | 用户级 MEMORY.md（跨项目长期规则）、工作区 .workbuddy/memory/YYYY-MM-DD.md（每日工作日志）、用户级 SOUL.md / IDENTITY.md / USER.md（身份与画像） |
| 最后更新 | 2026-11-29 |
| 备注 | 本文件为跨终端记忆快照，后续如有重要变化应同步更新 |

## 9. AI 协作规则（抄自 AGENTS.md 五条）

> 来源：抖音 @硅谷编外人员「治好 AI 瞎干废额度！这 5 句话直接抄进 AGENTS.md！」（5 RULES · STOP AI GOING ROGUE）

1. 不确定目标就直接问，严禁乱改
2. 文件与 Skill 统一归档，禁止系统盘
3. 先去 GitHub 找成熟方案微调，别硬写
4. 最小最直接代码解决，不加多余配置
5. 关闭迎合模式：先查漏洞、直接指出风险
