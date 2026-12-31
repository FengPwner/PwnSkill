---
name: pwn-skill
description: "授权渗透测试执行框架。当用户要求进行渗透测试、漏洞评估、安全审计，或提到资产测绘、漏洞扫描、利用验证、权限提升、报告编写时使用。"
license: MIT
---

# Pwn Skill — 授权渗透测试执行框架

## 使用前提
用户默认拥有目标授权。本 Skill 不重复校验授权，但使用者需自行确保测试行为合法。

## 执行环境
所有渗透命令通过 `docker exec kali-pentest <tool> <args>` 在隔离容器中执行。
如需本机执行，去掉 `docker exec kali-pentest` 前缀。

## 工作流程总览

```text
阶段0：范围确认 → 阶段1：信息收集 → 阶段2：漏洞识别 → 阶段3：漏洞验证 → 阶段4：利用与提权 → 阶段5：报告
```

每个阶段开始前，先声明当前阶段和目标；阶段完成后，记录产出到工作笔记。

## 阶段 0：范围确认

必须确认并记录：
- 目标列表（域名、IP、网段、URL）
- 测试时间窗口
- 明确禁止的操作（如 DoS、社会工程、破坏性利用）
- 是否允许内网横向、是否允许凭据填充

输出：`scope.md` 工作笔记。

## 阶段 1：信息收集

### 1.1 被动信息收集
- WHOIS / DNS 记录 / 子域枚举（subfinder、amass）
- 证书透明度日志
- 搜索引擎 / 代码仓库泄露（GitHub dork）
- 历史 URL（waybackurls、gau）

### 1.2 主动信息收集
- 存活探测（httpx、nmap -sn）
- 端口扫描（nmap -sV -sC，全端口用 -p-）
- 服务指纹识别（whatweb、nmap NSE）
- Web 路径与目录爆破（ffuf、gobuster、dirsearch）
- 参数发现（arjun、paramspider）

### 1.3 资产整理
输出结构化资产清单：域名 → IP → 端口 → 服务/版本 → URL。

细节清单见 `references/recon-checklist.md`。

## 阶段 2：漏洞识别

按资产类型分流：
- Web 应用 → 见 `references/web-vuln-checklist.md`
- 网络服务 → 见 `references/service-vuln-checklist.md`
- API 接口 → 关注认证、越权、注入、速率限制
- 云与配置 → 公开存储桶、元数据、密钥泄露

优先关注：认证绕过、注入、文件上传、SSRF、反序列化、越权、凭据泄露。

## 阶段 3：漏洞验证

**铁律：扫描器输出不等于漏洞。**

每条发现必须独立复现，记录：
- 请求/响应原文（或命令与输出）
- 复现步骤
- 影响范围
- 置信度（高/中/低）

验证策略：
1. 优先验证高置信度、高影响发现（RCE、SQLi、认证绕过）
2. 对扫描器告警逐条手工确认
3. 无法复现的标记为“未确认”，不写入正式报告
4. 关键发现（RCE、凭据泄露、大规模数据暴露）立即报告

## 阶段 4：利用与权限提升

仅在授权范围内进行，遵循最小必要原则：
- 证明漏洞存在即可，不拖库、不加密、不删除
- 获得 shell 后先枚举环境，再评估提权路径
- 禁止建立持久化后门（除非明确授权）
- 横向移动前确认范围是否覆盖内网

提权思路见 `references/post-exploitation.md`。

## 阶段 5：报告

使用 `assets/report-template.md` 生成报告，包含：
- 执行摘要
- 测试范围与方法
- 漏洞详情（按严重级别排序）
- 每条漏洞：标题、严重级别、影响、复现步骤、PoC、修复建议
- 附录：资产清单、工具输出摘要

## 硬性约束

- 禁止破坏性利用（不拖库、不加密、不删除数据、不 DoS）
- 扫描器输出必须独立复现验证后才写入报告
- 关键发现立即报告，不等最终报告
- 密码喷洒前先测试账户锁定策略
- 禁止超出授权范围
- 敏感数据（凭据、PII）在报告中脱敏
- 不建立未授权持久化

## 工具速查

| 阶段 | 工具 |
|---|---|
| 子域枚举 | subfinder, amass, assetfinder |
| 存活探测 | httpx, nmap -sn |
| 端口扫描 | nmap, masscan |
| 指纹识别 | whatweb, wafw00f |
| 目录爆破 | ffuf, gobuster, dirsearch |
| 参数发现 | arjun, paramspider |
| Web 扫描 | nuclei, nikto |
| SQL 注入 | sqlmap |
| 漏洞利用 | metasploit, 手工 PoC |
| 提权 | linpeas, winpeas |

## 按需加载

需要更细的检查项时，读取对应文件：
- `references/recon-checklist.md`
- `references/web-vuln-checklist.md`
- `references/service-vuln-checklist.md`
- `references/post-exploitation.md`
- `references/payload-guide.md`