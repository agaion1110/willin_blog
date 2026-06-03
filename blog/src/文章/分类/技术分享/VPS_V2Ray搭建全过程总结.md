# VPS + V2Ray（Xray）科学上网搭建全过程总结

> 搭建日期：2026 年 4 月  
> 服务器：腾讯云轻量应用服务器（新加坡）  
> 架构：Xray + WebSocket + TLS + Nginx，后期升级 **Hysteria2** 双协议共存
>
> ⚠️ 本文中的 IP / 域名 / UUID / 密码 / 路径均为示例值，实际部署请替换为自己生成的值。

---

## 一、准备工作

### 1.1 服务器

| 配置项 | 参数 |
|---|---|
| CPU | 2 核 |
| 内存 | 2 GB |
| 系统盘 | 40 GB SSD |
| 峰值带宽 | 200 Mbps |
| 系统 | Ubuntu 22.04 LTS |
| 公网 IP | `YOUR_SERVER_IP` |

> 对于 Xray / Hysteria2 代理场景，最低 1 核 / 512MB 即可。带宽是影响速度的核心因素，CPU/内存基本无压力。

### 1.2 域名

- 域名：`your-domain.com`
- 注册商：Spaceship、Namesilo、Cloudflare 等
- DNS 配置：添加两条 A 记录

| 类型 | 主机名 | 值 | TTL |
|---|---|---|---|
| A | `@` | `YOUR_SERVER_IP` | 30 分钟 |
| A | `www` | `YOUR_SERVER_IP` | 30 分钟 |

---

## 二、服务端部署步骤

### 2.1 切换到 root 并更新系统

```bash
sudo -i
apt update -y && apt upgrade -y
```

### 2.2 安装 Nginx 和 Certbot

```bash
apt install -y nginx certbot python3-certbot-nginx
```

### 2.3 安装 Xray

```bash
bash <(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)
```

### 2.4 生成 UUID 和 WebSocket 路径

```bash
UUID=$(xray uuid)
WS_PATH="/$(head /dev/urandom | tr -dc 'a-zA-Z0-9' | head -c 16)/"
echo "UUID: $UUID"
echo "PATH: $WS_PATH"
```

示例值（部署时请用自己生成的）：
- **UUID**：`YOUR-UUID-HERE`
- **PATH**：`/YOUR_RANDOM_PATH/`

> ⚠️ 一定要记录这两个值，客户端配置必须完全匹配。

### 2.5 配置 Xray

编辑 `/usr/local/etc/xray/config.json`：

```bash
cat > /usr/local/etc/xray/config.json << EOF
{
  "log": {"loglevel": "warning"},
  "inbounds": [{
    "port": 10000,
    "listen": "127.0.0.1",
    "protocol": "vless",
    "settings": {
      "clients": [{"id": "${UUID}", "level": 0}],
      "decryption": "none"
    },
    "streamSettings": {
      "network": "ws",
      "wsSettings": {"path": "${WS_PATH}"}
    }
  }],
  "outbounds": [{"protocol": "freedom"}]
}
EOF
```

### 2.6 配置 Nginx 并申请 SSL 证书

先配置基础 Nginx（用于 Certbot 验证）：

```bash
cat > /etc/nginx/sites-available/default << 'EOF'
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    location / {
        root /var/www/html;
        index index.html;
    }
}
EOF
systemctl restart nginx
```

申请 Let's Encrypt 证书：

```bash
certbot --nginx -d your-domain.com --non-interactive --agree-tos --register-unsafely-without-email
```

更新 Nginx 配置（加入 WebSocket 反向代理 + HTTPS）：

```bash
cat > /etc/nginx/sites-available/default << EOF
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    return 301 https://\$host\$request_uri;
}
server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    location ${WS_PATH} {
        proxy_redirect off;
        proxy_pass http://127.0.0.1:10000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host \$host;
    }
    location / {
        root /var/www/html;
        index index.html;
    }
}
EOF
```

### 2.7 开启 BBR 加速

```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```

验证：

```bash
sysctl net.ipv4.tcp_congestion_control
# 输出: net.ipv4.tcp_congestion_control = bbr
```

### 2.8 启动所有服务

```bash
systemctl restart xray && systemctl enable xray
systemctl restart nginx && systemctl enable nginx
```

---

## 三、客户端配置

### 3.1 配置参数

| 参数 | 值 |
|---|---|
| 地址 | `your-domain.com` |
| 端口 | `443` |
| 协议 | `VLESS` |
| UUID | `YOUR-UUID-HERE` |
| 加密 | `none` |
| 传输方式 | `WebSocket (ws)` |
| 路径 (Path) | `/YOUR_RANDOM_PATH/` |
| TLS | `开启` |
| SNI | `your-domain.com` |

### 3.2 一键导入链接（VLESS）

```
vless://YOUR-UUID-HERE@your-domain.com:443?encryption=none&security=tls&sni=your-domain.com&type=ws&host=your-domain.com&path=%2FYOUR_RANDOM_PATH%2F#wproxy
```

### 3.3 客户端软件

| 平台 | 推荐客户端 |
|---|---|
| Windows | V2RayN / Clash Verge Rev |
| macOS | V2RayU / Clash Verge Rev |
| iOS | Shadowrocket（小火箭） |
| Android | V2RayNG |

> ⚠️ **Clash 原版不支持 VLESS 和 Hysteria2**，必须使用基于 mihomo 内核的 **Clash Verge Rev**。

### 3.4 Git 代理配置

V2RayN 的系统代理对 Git 不生效，需手动设置：

```powershell
git config --global http.proxy http://127.0.0.1:10808
git config --global https.proxy http://127.0.0.1:10808
```

取消代理：

```powershell
git config --global --unset-all http.proxy
git config --global --unset-all https.proxy
```

---

## 四、踩坑记录

### 坑 1：SSH 密钥丢失

**现象**：腾讯云创建服务器时绑定了 SSH 密钥对，但只保存了密钥 ID，没有保存 `.pem` 私钥文件。

**解决**：腾讯云 SSH 密钥的私钥只在创建时提供一次下载。找不到只能在控制台**重置密码**，改用密码登录。

**教训**：创建密钥对时一定要保存好 `.pem` 私钥文件。

---

### 坑 2：腾讯云防火墙未放行 443 端口

**现象**：客户端连接报错 `dial tcp YOUR_SERVER_IP:443: i/o timeout`，但服务器上 Nginx 和 Xray 都正常运行。

**原因**：腾讯云轻量应用服务器默认防火墙只开放 22 端口（SSH），80 和 443 需要手动添加。

**解决**：在腾讯云控制台 → 防火墙 → 添加规则，放行 TCP 80 和 443 端口。

**教训**：部署完服务后第一时间检查云平台防火墙规则。

---

### 坑 3：BBR 未开启导致速度极低

**现象**：连接成功但测速只有 0.5 Mbps（服务器带宽 200 Mbps）。

**原因**：Linux 默认的 TCP 拥塞控制算法（cubic）在高延迟链路上表现差。

**解决**：开启 BBR 拥塞控制后，速度从 0.5 Mbps 提升到 **96 Mbps**。

**教训**：BBR 是海外 VPS 的必备优化，效果立竿见影。

---

### 坑 4：Git 不走系统代理

**现象**：浏览器能翻墙访问 Google，但 `git clone` GitHub 仓库仍然很慢或超时。

**原因**：Git 使用自己的 HTTP 库，不读取系统代理设置。V2RayN 的"系统代理"只对浏览器等遵守系统代理的程序生效。

**解决**：手动为 Git 设置代理 `git config --global http.proxy http://127.0.0.1:10808`。

---

### 坑 5：Git 代理配置残留导致冲突

**现象**：设置了正确的代理但 Git 仍然连不上 GitHub。

**原因**：`.gitconfig` 中有多条旧的代理配置互相冲突：
```
http.https://github.com.proxy=http://127.0.0.1:10809  （旧配置，端口不对）
https.proxy=http://127.0.0.1:1080                      （旧配置，端口不对）
http.proxy=http://127.0.0.1:10808                      （新配置）
```
Git 对 GitHub 的请求优先匹配了 `http.https://github.com.proxy`（端口 10809），而非全局的 `http.proxy`（端口 10808）。

**解决**：

```powershell
git config --global --unset-all http.proxy
git config --global --unset-all https.proxy
git config --global --unset-all http.https://github.com.proxy
# 清除干净后重新设置
git config --global http.proxy http://127.0.0.1:10808
git config --global https.proxy http://127.0.0.1:10808
```

**教训**：修改 Git 代理前先用 `git config --global --list` 检查所有配置，确保没有残留冲突。

---

### 坑 6：Clash 原版报错"unsupported proxy type: vless"

**现象**：把配置文件导入 Clash 后报错，节点无法识别。

**原因**：Clash 原版（Premium / for Windows）使用旧版 clash 内核，**不支持 VLESS 和 Hysteria2 协议**。

**解决**：改用基于 **mihomo（Clash.Meta）内核**的客户端，例如：
- **Clash Verge Rev**（Windows / macOS / Linux）
- **FlClash**（Android / Windows）
- **ClashX Meta**（macOS）

**教训**：现代代理协议（VLESS、Hysteria2、Trojan、Tuic 等）请直接选 mihomo 系客户端，避免兼容性问题。

---

## 五、第一阶段测速结果（仅 VLESS+WS+TLS+BBR）

| 指标 | 优化前 | 优化后（BBR） |
|---|---|---|
| 下载速度 | 0.5 Mbps | **96.24 Mbps** |
| 上传速度 | 0.35 Mbps | **1.22 Mbps** ❌ |
| Ping | 93 ms | 93 ms |

> ⚠️ 此时下载速度已经接近本地宽带上限，但**上传仅 1.22 Mbps**，导致 git push、Telegram 发图、Discord 视频通话等场景体验很差。这是 VLESS + WebSocket + TLS 在跨国线路上的典型瓶颈——基于 TCP 的多层封装会被拥塞控制算法保守限流。
>
> 解决方案见下文 **第八章：Hysteria2 升级**。

---

## 六、整体架构（VLESS 阶段）

```
客户端(V2RayN / Clash Verge Rev)
    ↓ VLESS + WebSocket
    ↓ TLS 加密 (TCP 443)
your-domain.com (Nginx 反向代理)
    ↓ 内部转发
Xray 服务 (127.0.0.1:10000)
    ↓
目标网站 (Google, GitHub 等)
```

---

## 七、后续维护

- **SSL 证书**：Let's Encrypt 证书 90 天过期，Certbot 会自动续期，无需手动操作
- **检查服务状态**：`systemctl status xray nginx hysteria-server`
- **查看日志**：`journalctl -u xray -f` / `journalctl -u nginx -f` / `journalctl -u hysteria-server -f`
- **更新 Xray**：`bash <(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)`
- **更新 Hysteria2**：`bash <(curl -fsSL https://get.hy2.sh/)`

---

## 八、Hysteria2 升级（第二阶段优化）

### 8.1 为什么要加 Hysteria2

VLESS+WS+TLS 跑通后看似没问题，但实际用起来仍有几个痛点：

| 痛点 | 根因 |
|---|---|
| 上传只有 1.22 Mbps | TCP 拥塞控制在跨国高 RTT 链路上保守限流，多层封装雪上加霜 |
| 晚高峰丢包后断流 | TCP 一旦丢包就触发减半重传，体验断崖式下跌 |
| WebRTC / 视频通话卡顿 | 实时音视频对丢包敏感，TCP 重传反而引入额外延迟 |
| Git push 大文件超时 | 上传带宽不够 + 单连接吞吐受限 |

**Hysteria2** 基于 QUIC（UDP）协议，专门解决这些问题：
- 双向跑满带宽（不像 TCP 上行被压制）
- 抗丢包能力极强（自带 Brutal 拥塞控制）
- 0-RTT 握手，建立连接更快
- 流量伪装成 HTTP/3 普通访问，难以被识别

> ⚠️ **不需要拆掉 VLESS**。两个协议可以在同一台服务器上**共存**，VLESS 走 TCP 443、Hysteria2 走 UDP 36712，互不干扰。客户端用哪个都行，甚至可以自动切换最快的。

### 8.2 安装 Hysteria2

```bash
sudo -i
bash <(curl -fsSL https://get.hy2.sh/)
```

输出 `Hysteria has been successfully installed` 即成功。

### 8.3 生成密码

```bash
HY_PASS=$(openssl rand -base64 16)
echo "Hysteria2 密码: $HY_PASS"
```

> 把生成的密码记下来，客户端要用。**示例值**：`YOUR_HY2_PASSWORD`

### 8.4 写配置文件

复用现有的 Let's Encrypt 证书：

```bash
cat > /etc/hysteria/config.yaml <<EOF
listen: :36712

tls:
  cert: /etc/letsencrypt/live/your-domain.com/fullchain.pem
  key: /etc/letsencrypt/live/your-domain.com/privkey.pem

auth:
  type: password
  password: YOUR_HY2_PASSWORD

masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com
    rewriteHost: true

bandwidth:
  up: 200 mbps
  down: 200 mbps
EOF
```

### 8.5 授权证书读取

Hysteria 默认以 `hysteria` 用户运行，需要让它能读 Let's Encrypt 的私钥：

```bash
chmod 755 /etc/letsencrypt/live /etc/letsencrypt/archive
chmod 644 /etc/letsencrypt/archive/your-domain.com/privkey*.pem
```

### 8.6 启动服务

```bash
systemctl enable --now hysteria-server.service
systemctl status hysteria-server.service --no-pager
```

期望看到 `Active: active (running)`，内存占用约 7-10 MB。

### 8.7 验证 UDP 监听

```bash
ss -ulnp | grep 36712
# 应输出：UNCONN 0 0 *:36712 *:* users:(("hysteria",pid=...))
```

### 8.8 防火墙放行（关键！）

#### A. 服务器内部
```bash
ufw allow 36712/udp 2>/dev/null || iptables -I INPUT -p udp --dport 36712 -j ACCEPT
```

#### B. 腾讯云控制台
> 控制台 → 轻量服务器 → 防火墙 → 添加规则：
> - 协议：**UDP**
> - 端口：**36712**
> - 来源：`0.0.0.0/0`

⚠️ **Hysteria2 用的是 UDP，必须单独放行 UDP，不要只开 TCP！** 这是新手最常见的"配完连不上"原因。

### 8.9 客户端导入

#### Hysteria2 分享链接
```
hysteria2://YOUR_HY2_PASSWORD@your-domain.com:36712/?sni=your-domain.com&insecure=0#wproxy-hy2
```

> ⚠️ 如果密码包含 `=` 或 `+` 等特殊字符，URL 中要做百分号编码（`=` → `%3D`，`+` → `%2B`）。

#### V2RayN 导入
1. 复制上面的链接
2. 服务器 → 从剪贴板导入批量 URL（`Ctrl+V`）
3. 右键 → 设为活动服务器

#### Clash Verge Rev 配置片段
```yaml
proxies:
  - name: wproxy-hy2
    type: hysteria2
    server: your-domain.com
    port: 36712
    password: YOUR_HY2_PASSWORD
    sni: your-domain.com
    skip-cert-verify: false
    up: "200 Mbps"
    down: "200 Mbps"

proxy-groups:
  - name: Auto-Fastest
    type: url-test
    proxies:
      - wproxy-hy2
      - wproxy-vless
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
```

---

## 九、最终性能对比

| 指标 | 优化前（无 BBR） | VLESS+BBR | **VLESS+Hy2 双协议** |
|---|---|---|---|
| 下载速度 | 0.5 Mbps | 96 Mbps | **46 Mbps** ★ |
| 上传速度 | 0.35 Mbps | 1.22 Mbps | **28.4 Mbps** 🚀 |
| Ping | 93 ms | 93 ms | 72 ms |
| 抗丢包 | 差 | 一般 | 优秀 |
| 内存占用 | - | Xray 50MB + Nginx 30MB | + Hysteria2 7.4MB |

★ 此时下载已经吃满本地宽带（约 50M 光纤），瓶颈在本地侧而非服务器。

**关键提升：上传带宽提升 23 倍**（1.22 → 28.4 Mbps），git push、Telegram 发图、Discord 视频通话从此告别卡顿。

---

## 十、踩坑补充（Hysteria2 阶段）

### 坑 7：UDP 端口未放行

**现象**：`hysteria-server` 服务正常 running，本地 `ss -ulnp` 也能看到监听，但客户端始终连接超时。

**原因**：腾讯云轻量控制台的防火墙默认只放行 TCP，UDP 必须单独添加规则。

**解决**：在腾讯云控制台防火墙中追加 `UDP / 36712 / 0.0.0.0/0` 规则。

**教训**：UDP 协议代理（Hysteria2、Tuic、WireGuard）的第一个排查项就是 UDP 端口是否放行。

---

### 坑 8：Hysteria 进程无法读取证书

**现象**：服务启动失败，日志报 `permission denied: privkey.pem`。

**原因**：Let's Encrypt 默认权限把 `archive/` 目录设为 `700`，只有 root 能读，但 hysteria-server.service 用的是 `hysteria` 用户。

**解决**：
```bash
chmod 755 /etc/letsencrypt/live /etc/letsencrypt/archive
chmod 644 /etc/letsencrypt/archive/your-domain.com/privkey*.pem
```

**教训**：复用 Certbot 证书给非 root 服务时，注意 `live/` 和 `archive/` 两个目录的权限。

---

## 十一、总结

整个搭建过程的速度演进：

```
裸搭配置（无优化）       0.5 Mbps    ❌ 不可用
        ↓ 开启 BBR
VLESS+WS+TLS+BBR        96 Mbps↓ / 1.22 Mbps↑   ⚠️ 上传瓶颈
        ↓ 加装 Hysteria2
VLESS + Hy2 双协议      46 Mbps↓ / 28.4 Mbps↑  ✅ 平衡好
```

**经验法则**：
1. 海外 VPS 必开 BBR（10 倍提升）
2. 跨国上传用 TCP 一定慢，加个 UDP 协议（Hysteria2/Tuic）能彻底解决
3. 防火墙是最容易忽略的坑，云平台和系统两层都要配
4. 修改任何代理配置前先 `--list` 看清楚现状
5. 现代协议要用 mihomo 系客户端（Verge Rev / FlClash）

> 本文示例值已全部脱敏，部署时请按 `2.4` 节生成自己的 UUID 和 Path，按 `8.3` 节生成自己的密码。
