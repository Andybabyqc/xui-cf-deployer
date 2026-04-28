# xui-cf-deployer

一个基于 Python 3 标准库实现的自动化部署脚本，用于在已安装 3x-ui 的 VPS 上快速创建和管理 Cloudflare 代理节点。

## 功能特性

- 按需创建 VLESS / Trojan / VMess 节点
- 自动写入 3x-ui SQLite 数据库并重启服务
- 智能配置 Cloudflare DNS（支持 IPv4/IPv6 双栈）
- 自动配置 SSL 模式与 Origin Rules
- 生成 `yx-auto.pages.dev` 订阅链接
- 支持一键卸载回滚，自动清理所有配置
- 完整的部署事务回滚机制，失败自动清理

## 前置条件

| 条件 | 说明 |
|------|------|
| **3x-ui 面板** | 必须已安装并正常运行 |
| **数据库文件** | `/etc/x-ui/x-ui.db` 必须存在 |
| **系统服务** | `x-ui` 服务可通过 `systemctl`/`service` 管理 |
| **Python 3** | 无需安装任何第三方依赖 |
| **Cloudflare** | 账号邮箱 + Global API Key |
| **域名** | 已添加到 Cloudflare 的域名 |

## 快速开始

### 一键安装

```bash
# 安装 Python 3（如未安装）
command -v python3 >/dev/null 2>&1 || (sudo apt update && sudo apt install -y python3)

# 下载脚本
curl -fsSL -o xui_cf_deployer.py https://raw.githubusercontent.com/byJoey/xui-cf-deployer/main/xui_cf_deployer.py

# 赋予执行权限
chmod +x xui_cf_deployer.py

# 运行
sudo python3 xui_cf_deployer.py
```

### 交互流程

```
模式(1=安装,2=卸载,3=查看上次订阅，回车=安装): 1
绑定域名 (IPv4): node.example.com
绑定域名 (IPv6，留空表示与IPv4相同): v6.example.com
Cloudflare 邮箱: your@email.com
Cloudflare Global API Key: ********
创建协议(1=vless,2=trojan,3=vmess，逗号分隔，留空=全部): 1,2,3

正在检测网络环境...
✓ IPv4 可用: 1.2.3.4
✓ IPv6 可用: 2001:db8::1

✓ 检测到双栈网络环境

正在配置 IPv4 DNS 记录 (node.example.com)...
正在配置 IPv6 DNS 记录 (v6.example.com)...

============================================================
部署成功！
============================================================

网络模式: 双栈 (IPv4 + IPv6)
IPv4 域名: node.example.com
IPv4 地址: 1.2.3.4
IPv6 域名: v6.example.com
IPv6 地址: 2001:db8::1

订阅链接:
  VLESS: https://yx-auto.pages.dev/xxx/sub?domain=node.example.com&...
  TROJAN: https://yx-auto.pages.dev/xxx/sub?domain=node.example.com&...
  VMESS: https://yx-auto.pages.dev/xxx/sub?domain=node.example.com&...
```

## 三种模式

### 1. 安装模式

```bash
sudo python3 xui_cf_deployer.py
# 输入 1 或直接回车
```

首次部署时，脚本会：
1. 检测服务器网络环境（IPv4/IPv6/双栈）
2. 自动匹配 Cloudflare Zone
3. 创建 DNS 记录（A/AAAA）
4. 配置 SSL 模式为 `flexible`
5. 创建 Origin Rules 映射路径到随机端口
6. 写入 3x-ui 数据库并重启服务
7. 生成订阅链接

### 2. 卸载模式

```bash
sudo python3 xui_cf_deployer.py
# 输入 2
```

卸载会：
- 恢复原始 SSL 模式
- 恢复/删除 DNS 记录
- 恢复原始 Origin Rules
- 删除创建的入站规则
- 重启 x-ui 服务
- 清理状态文件

### 3. 查看订阅

```bash
sudo python3 xui_cf_deployer.py
# 输入 3
```

查看上次生成的订阅链接。

## 网络模式支持

| 模式 | 说明 | DNS 记录 |
|------|------|----------|
| **IPv4 Only** | 仅检测到 IPv4 | A 记录 |
| **IPv6 Only** | 仅检测到 IPv6 | AAAA 记录 |
| **双栈** | IPv4 + IPv6 均可用 | A + AAAA 记录 |

## 协议配置

| 输入 | 协议 | 说明 |
|------|------|------|
| `1` | VLESS | 推荐，性能最佳 |
| `2` | Trojan | 兼容性好 |
| `3` | VMess | 传统协议 |
| `1,2,3` | 全部 | 同时创建三种协议 |
| 留空 | 全部 | 默认行为 |

## 端口机制

脚本会从 `10000-60000` 范围内随机选择可用端口，通过 Cloudflare Origin Rules 将路径映射到对应端口。

Cloudflare 支持的端口范围：
- HTTP: 80, 8080, 8880, 2052, 2082, 2086, 2095
- HTTPS: 443, 2053, 2083, 2087, 2096, 8443

Origin Rules 会将流量路由到任意端口（10000-60000），无需使用默认端口。

## 文件说明

| 文件 | 路径 | 说明 |
|------|------|------|
| 主脚本 | `xui_cf_deployer.py` | 部署脚本 |
| 数据库 | `/etc/x-ui/x-ui.db` | 3x-ui 数据库 |
| 状态文件 | `/etc/x-ui/cf_auto_state.json` | 部署状态记录 |
| 订阅快照 | `./cf_auto_last_links.txt` | 上次生成的订阅链接 |

## 安全建议

1. **API Key 安全**: 建议使用 Cloudflare API Token 替代 Global API Key，仅授予必要权限
2. **文件权限**: 状态文件和订阅快照自动设置为 `600` 权限
3. **运行权限**: 建议使用 `sudo` 运行，避免权限不足导致的问题

## 常见问题

### Q: 提示"检测到上次配置，请先执行卸载"

A: 脚本检测到上次部署的状态文件。如需重新部署，请先执行卸载（模式 2）。

### Q: 提示"无法匹配该域名对应的 Zone"

A: 请确保域名已添加到 Cloudflare 账号中。

### Q: 部署失败后如何清理？

A: 脚本已内置事务回滚机制，失败会自动清理。如仍有残留，可执行卸载模式。

### Q: 支持哪些 Linux 发行版？

A: 支持所有可运行 3x-ui 和 Python 3 的 Linux 发行版（Ubuntu/Debian/CentOS/Alpine 等）。

## 许可证

MIT License
