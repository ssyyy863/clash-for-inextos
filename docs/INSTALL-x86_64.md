# Clash for iNextOS — x86_64 安装说明

本安装包为 `ch528/clash-for-inextos` 的 **x86_64 / amd64** 构建版本，适用于基于 Debian 的 iNextOS x86_64 路由器。

- 软件包版本：`1.0.0`
- Debian 架构：`amd64`
- 内置 Mihomo：`v1.19.32`（Linux amd64）
- 安装包：`inextos-clash_1.0.0_amd64.deb`

## 1. 文件与校验

同一发布页提供以下文件：

```text
inextos-clash_1.0.0_amd64.deb
SHA256SUMS
INSTALL-zh-CN.md
```

下载后校验：

```bash
sha256sum -c SHA256SUMS
```

应看到：

```text
inextos-clash_1.0.0_amd64.deb: OK
```

## 2. 前提条件

- 系统：iNextOS（Debian 系）/ Debian 13 x86_64
- 架构：`x86_64` / `amd64`
- 需要 `root` 或 `sudo` 权限安装
- 包依赖：`systemd`
- TUN / LAN 接管功能需要内核支持 TUN、网络管理与相应权限；不需要 TUN 时可以不开启

查看系统架构：

```bash
dpkg --print-architecture
# 期望输出：amd64
```

## 3. 安装

在路由器上执行：

```bash
sudo apt install ./inextos-clash_1.0.0_amd64.deb
```

也可以使用：

```bash
sudo dpkg -i inextos-clash_1.0.0_amd64.deb
sudo apt-get -f install
```

安装完成后，包会启用：

- `inextos-clash.service`
- `inextos-clash-helper.service`

Mihomo 进程由 `inextos-clash.service` 管理；单独的 `inextos-clash-mihomo.service` 是 TUN 捕获模式下使用的专用服务，默认不启动。

## 4. 安装后检查

```bash
dpkg -l inextos-clash
systemctl status inextos-clash --no-pager
systemctl status inextos-clash-helper --no-pager
sudo inextos-clash ports
```

正常情况下服务应为 `active (running)`，默认端口为：

```text
管理后端：127.0.0.1:18080
Mixed：   127.0.0.1:17890
Controller：127.0.0.1:9091
```

Controller 和 Mixed 代理端口只监听回环地址，浏览器不会直接接触 Mihomo 的 Controller secret。

## 5. 打开管理页面

### 5.1 本机访问

在路由器上：

```text
http://127.0.0.1:18080/
```

### 5.2 局域网访问

安装包默认的 `/etc/inextos-clash/app.yaml` 只有：

```yaml
server:
  listeners:
    - 127.0.0.1:18080
    - 192.168.100.1:18080
```

如果你的路由器 LAN 地址不是 `192.168.100.1`，需要把实际 LAN 地址加进去。例如路由器 LAN 为 `10.10.10.254` 和 `10.10.11.254` 时：

```yaml
server:
  listeners:
    - 127.0.0.1:18080
    - 10.10.10.254:18080
    - 10.10.11.254:18080

security:
  frame_ancestors:
    - "'self'"
    - http://10.10.10.254
    - http://10.10.11.254
```

修改前备份：

```bash
sudo cp -a /etc/inextos-clash/app.yaml \
  /etc/inextos-clash/app.yaml.bak-$(date +%Y%m%d-%H%M%S)
```

编辑后重启：

```bash
sudo systemctl restart inextos-clash
```

然后访问：

```text
http://<路由器LAN地址>:18080/
```

注意：

- `server.listeners` 必须保留 `127.0.0.1` 监听地址
- 监听端口必须在 `18080–18100` 范围内，所有 listener 使用同一端口
- 监听地址必须是明确的 IP 地址，不能使用 `0.0.0.0` 或主机名
- 如果通过反向代理或 iNextOS 桌面嵌入页面，请同时把来源地址加入 `security.frame_ancestors`

### 5.3 创建桌面图标 / 快捷方式

Debian 安装包不会自动在 iNextOS 桌面创建快捷方式，因为每台路由器的 LAN 地址不同，而且桌面快捷方式保存在 iNextOS 的用户布局中。安装完成后请手动添加一次：

1. 登录 iNextOS 桌面
2. 选择“添加桌面快捷方式”或“新建快捷方式”
3. 名称填写：`Clash`
4. 地址填写：
   ```text
   http://<路由器LAN地址>:18080/
   ```
   例如 `http://10.10.10.254:18080/`
5. 图标可以使用：
   - 安装包里自带的 `inextos-clash.png`
   - 或者图标 URL：
     ```text
     http://<路由器LAN地址>:18080/icon-128.png
     ```
6. 打开方式选择：`桌面内`（iframe）
7. 保存后刷新桌面；如果图标仍未出现，重新登录 iNextOS 桌面或清理浏览器缓存

安装包中的图标文件也位于：

```text
/usr/share/icons/hicolor/64x64/apps/inextos-clash.png
/usr/share/icons/hicolor/128x128/apps/inextos-clash.png
/usr/share/icons/hicolor/256x256/apps/inextos-clash.png
```

> 不要通过修改 iNextOS SQLite 数据库来批量创建快捷方式。不同设备上的桌面布局和 LAN 地址不同，手动在桌面界面添加快捷方式最稳妥，也便于以后自行删除或更换图标。

### 5.4 首次初始化管理员

- 从本机或局域网访问时，首次打开页面可以直接创建管理员
- 用户名：3–32 位 ASCII 字母、数字、点、下划线、连字符
- 密码：至少 8 位

如果从公网 HTTPS 入口首次初始化，需要先在路由器终端执行：

```bash
sudo inextos-clash setup-open
```

该授权窗口有效 10 分钟，创建首个管理员后立即关闭。公网入口通常是 HTTPS 反向代理入口，不是默认开启的。

## 6. 配置订阅与节点

进入管理页面后，在界面中添加：

- Mihomo 订阅
- 节点 / 代理组
- 分流规则
- 需要时再开启 TUN / LAN 接管 / DNS 接管

TUN、LAN 代理、DNS 接管默认全部关闭，首次安装不会改动路由器现有网络和 DNS。开启捕获功能前请确认：

- 当前可以通过 SSH 或管理页面访问路由器
- 了解四分钟自动回滚机制
- 开启后先在管理页面测试，再点击确认
- 如果需要停止捕获或恢复网络，使用页面的恢复功能，或在终端执行：

```bash
sudo inextos-clash network-rollback
```

更多网络安全和回滚说明见项目文档：

```text
docs/NETWORK.md
docs/TUN.md
docs/RECOVERY.md
```

## 6.1 DNS 域名策略（nameserver-policy）

在 Clash for iNextOS 的“网络代理”页面中，找到“DNS 域名策略”文本框，每行填写：

```text
域名 = 上游服务器
```

例如：

```text
*.bestvmr.com = https://909721-7tu6lwjvk9npao8x.alidns.com/dns-query
```

保存网络设置后，应用会把它写入 Mihomo 的 `dns.nameserver-policy`，重启后仍然保留。`server:` 前缀会自动去掉。

## 6.2 Custom YAML Override

在“网络代理”页面底部有“Custom YAML Override”文本框，可以粘贴自定义 Mihomo YAML 片段。应用会将它**深度合并**到自动生成的配置中：

- 顶层必须是 YAML mapping
- 嵌套 mapping 会递归合并
- 标量和列表会覆盖自动生成的值
- 不能覆盖应用管理的 `external-controller`、`secret`、`mixed-port`、`bind-address`、`allow-lan`、`mode`、`tun`
- 最大 64 KiB，保存时会校验 YAML
- 配置保存在运行时状态中，重启后仍然保留

示例：

```yaml
dns:
  nameserver-policy:
    "*.bestvmr.com":
      - "https://909721-7tu6lwjvk9npao8x.alidns.com/dns-query"

hosts:
  example.com: 1.2.3.4
```

如果只是想给单个域名指定 DNS，优先使用页面的“DNS 域名策略”；需要改更多 Mihomo YAML 字段时再使用 Custom YAML Override。

## 7. 常用管理命令

```bash
sudo inextos-clash ports
sudo inextos-clash status
sudo inextos-clash admin-status
sudo inextos-clash logs
sudo inextos-clash restart
sudo inextos-clash passwd
sudo inextos-clash username
sudo inextos-clash network-confirm
sudo inextos-clash network-rollback
sudo inextos-clash setup-open
```

查看日志：

```bash
sudo journalctl -u inextos-clash -f
```

## 8. 升级、卸载和备份

升级：

```bash
sudo apt install ./inextos-clash_<新版本>_amd64.deb
```

卸载：

```bash
sudo apt remove inextos-clash
```

卸载不会自动删除所有运行数据；如需清理配置与数据，请先确认备份，再手动处理 `/etc/inextos-clash` 和 `/var/lib/inextos-clash`。

备份可在 Web 页面中导出，备份中可能包含订阅地址、节点配置等敏感信息，请妥善保存。

## 9. 故障排查

### 页面返回 403 Forbidden

先检查 Web 资源权限：

```bash
sudo find /opt/inextos-clash/web -type d -exec chmod 755 {} +
sudo find /opt/inextos-clash/web -type f -exec chmod 644 {} +
sudo find /opt/inextos-clash/dashboard -type d -exec chmod 755 {} + 2>/dev/null || true
sudo find /opt/inextos-clash/dashboard -type f -exec chmod 644 {} + 2>/dev/null || true
```

再确认访问地址在 `server.listeners` 中，并且 `Host` 与监听地址完全一致。

### 页面提示 host is not allowed

说明你访问的 `IP:端口` 没有加入 `/etc/inextos-clash/app.yaml` 的 `server.listeners`，或修改后没有重启服务。加入后重启：

```bash
sudo systemctl restart inextos-clash
```

### 服务没有启动

```bash
sudo systemctl status inextos-clash --no-pager
sudo journalctl -u inextos-clash -n 80 --no-pager
```

### TUN / 局域网代理不通

先检查服务状态，再检查是否误开了四分钟回滚窗口。无法访问管理页面时，在路由器终端执行：

```bash
sudo inextos-clash network-rollback
```

## 10. x86_64 构建说明（维护者）

本包使用修改后的构建脚本 `packaging/build-amd64.sh` 生成，主要内容：

- 后端：Go 1.26.0，`GOOS=linux GOARCH=amd64 CGO_ENABLED=0`
- 前端：pnpm 构建 `web/`
- 内置 Mihomo：`v1.19.32` Linux amd64
- Debian 架构：`amd64`
- Zashboard：项目内置的 `v3.29.1` 静态资源

构建依赖：

```bash
go version   # 1.26.x
pnpm --version
dpkg-deb --version
```

构建流程：

```bash
pnpm --dir web install --frozen-lockfile
pnpm --dir web build

VERSION=1.0.0 \
PACKAGE_VERSION=1.0.0 \
TARGET_ARCH=amd64 \
GO_BIN=/path/to/go \
MIHOMO_BIN=/path/to/mihomo-linux-amd64 \
packaging/build-amd64.sh
```

生成的软件包位于：

```text
build/inextos-clash_1.0.0_amd64.deb
```

本发布包 SHA-256：

```text
cf25cc3d4f0d9cc00b4fd67b4a32bb50c99589e1bf79f5af52c0189026e8f856  inextos-clash_1.0.0_amd64.deb
```

## 11. 安全说明

- Web/API 服务以独立的 `inextos-clash` 用户运行
- 管理密码使用 Argon2id 存储
- Mihomo Controller 和 Mixed 端口默认只绑定回环地址
- 公共 HTTPS 入口需要单独配置反向代理和 `setup-open`
- 订阅地址、节点凭证、备份文件均属于敏感信息，请不要公开发布
- 未确认网络捕获结果前，不要关闭回滚保护
