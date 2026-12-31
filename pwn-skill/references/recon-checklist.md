# 信息收集检查清单

## 被动收集

```bash
# 子域枚举
subfinder -d example.com -silent
amass enum -passive -d example.com

# 证书透明度
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq

# 历史 URL
echo example.com | waybackurls
echo example.com | gau
```

## 主动收集

```bash
# 存活探测
httpx -l subdomains.txt -silent -status-code -title -tech-detect

# 端口扫描
nmap -sV -sC -p- --min-rate 2000 target_ip -oA nmap_full

# 目录爆破
ffuf -u https://target/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,301,302,403

# 参数发现
arjun -u https://target/page
```

## 资产清单格式

| 域名 | IP | 端口 | 服务/版本 | URL | 备注 |
|---|---|---|---|---|---|
| api.example.com | 1.2.3.4 | 443 | nginx 1.24 | https://api.example.com | 需认证 |

## 注意事项
- 扫描前确认目标不在 CDN 后（避免误扫共享 IP）
- 控制并发，避免触发 WAF/封禁
- 记录所有发现的子域，哪怕暂时无响应