# VPS + V2Ray（Xray）科学上网搭建全过程总结

> 搭建日期：2026年4月4日  
> 服务器：腾讯云轻量应用服务器（新加坡）  
> 架构：Xray + WebSocket + TLS + Nginx

---

## 一、准备工作

### 1.1 服务器

| 配置项 | 参数 |
|---|---|
| CPU | 2核 |
| 内存 | 1GB |
| 系统盘 | 40GB SSD |
| 峰值带宽 | 200Mbps |
| 系统 | Ubuntu |
| 公网IP | 43.160.217.188 |

> 对于 Xray 代理场景，最低 1核/512MB 即可。带宽是影响速度的核心因素，CPU/内存基本无压力。

### 1.2 域名

- 域名：`wproxy.site`
- 注册商：Spaceship（spaceship.com）
- DNS 配置：添加两条 A 记录

| 类型 | 主机名 | 值 | TTL |
|---|---|---|---|
| A | `@` | `43.160.217.188` | 30分钟 |
| A | `www` | `43.160.217.188` | 30分钟 |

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

实际生成的值：
- **UUID**: `b0d5c67c-6a7a-41bd-a8ae-ca113a17020a`
- **PATH**: `/UdcAmCNHjhwtDJT2/`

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
    server_name wproxy.site www.wproxy.site;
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
certbot --nginx -d wproxy.site --non-interactive --agree-tos --register-unsafely-without-email
```

更新 Nginx 配置（加入 WebSocket 反向代理 + HTTPS）：

```bash
cat > /etc/nginx/sites-available/default << EOF
server {
    listen 80;
    server_name wproxy.site www.wproxy.site;
    return 301 https://\$host\$request_uri;
}
server {
    listen 443 ssl http2;
    server_name wproxy.site www.wproxy.site;
    ssl_certificate /etc/letsencrypt/live/wproxy.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/wproxy.site/privkey.pem;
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
| 地址 | `wproxy.site` |
| 端口 | `443` |
| 协议 | `VLESS` |
| UUID | `b0d5c67c-6a7a-41bd-a8ae-ca113a17020a` |
| 加密 | `none` |
| 传输方式 | `WebSocket (ws)` |
| 路径 (Path) | `/UdcAmCNHjhwtDJT2/` |
| TLS | `开启` |
| SNI | `wproxy.site` |

### 3.2 一键导入链接

```
vless://b0d5c67c-6a7a-41bd-a8ae-ca113a17020a@wproxy.site:443?encryption=none&security=tls&sni=wproxy.site&type=ws&host=wproxy.site&path=%2FUdcAmCNHjhwtDJT2%2F#wproxy
```

### 3.3 客户端软件

| 平台 | 推荐客户端 |
|---|---|
| Windows | V2RayN |
| macOS | V2RayU / V2RayX |
| iOS | Shadowrocket（小火箭） |
| Android | V2RayNG |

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

### 坑1：SSH 密钥丢失

**现象**：腾讯云创建服务器时绑定了 SSH 密钥对，但只保存了密钥 ID（`lhkp-g04hcycj`），没有保存 `.pem` 私钥文件。

**解决**：腾讯云 SSH 密钥的私钥只在创建时提供一次下载。找不到只能在控制台**重置密码**，改用密码登录。

**教训**：创建密钥对时一定要保存好 `.pem` 私钥文件。

---

### 坑2：腾讯云防火墙未放行 443 端口

**现象**：客户端连接报错 `dial tcp 43.160.217.188:443: i/o timeout`，但服务器上 Nginx 和 Xray 都正常运行。

**原因**：腾讯云轻量应用服务器默认防火墙只开放 22 端口（SSH），80 和 443 需要手动添加。

**解决**：在腾讯云控制台 → 防火墙 → 添加规则，放行 TCP 80 和 443 端口。

**教训**：部署完服务后第一时间检查云平台防火墙规则。

---

### 坑3：BBR 未开启导致速度极低

**现象**：连接成功但测速只有 0.5 Mbps（服务器带宽 200Mbps）。

**原因**：Linux 默认的 TCP 拥塞控制算法（cubic）在高延迟链路上表现差。

**解决**：开启 BBR 拥塞控制后，速度从 0.5Mbps 提升到 **96Mbps**。

**教训**：BBR 是海外 VPS 的必备优化，效果立竿见影。

---

### 坑4：Git 不走系统代理

**现象**：浏览器能翻墙访问 Google，但 `git clone` GitHub 仓库仍然很慢或超时。

**原因**：Git 使用自己的 HTTP 库，不读取系统代理设置。V2RayN 的"系统代理"只对浏览器等遵守系统代理的程序生效。

**解决**：手动为 Git 设置代理 `git config --global http.proxy http://127.0.0.1:10808`。

---

### 坑5：Git 代理配置残留导致冲突

**现象**：设置了正确的代理但 Git 仍然连不上 GitHub。

**原因**：`.gitconfig` 中有多条旧的代理配置互相冲突：
```
http.https://github.com.proxy=http://127.0.0.1:10809  （旧配置，端口不对）
https.proxy=http://127.0.0.1:1080                      （旧配置，端口不对）
http.proxy=http://127.0.0.1:10808                       （新配置）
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

## 五、最终测速结果

| 指标 | 优化前 | 优化后（BBR） |
|---|---|---|
| 下载速度 | 0.5 Mbps | **96.24 Mbps** |
| 上传速度 | 0.35 Mbps | **1.22 Mbps** |
| Ping | 93ms | 93ms |

---

## 六、整体架构

```
客户端(V2RayN)
    ↓ VLESS + WebSocket
    ↓ TLS 加密 (443)
wproxy.site (Nginx 反向代理)
    ↓ 内部转发
Xray 服务 (127.0.0.1:10000)
    ↓
目标网站 (Google, GitHub 等)
```

---

## 七、后续维护

- **SSL 证书**：Let's Encrypt 证书 90 天过期，Certbot 会自动续期，无需手动操作
- **检查服务状态**：`systemctl status xray nginx`
- **查看日志**：`journalctl -u xray -f` / `journalctl -u nginx -f`
- **更新 Xray**：`bash <(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)`
