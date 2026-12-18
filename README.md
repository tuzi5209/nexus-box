# NEXUS BOX v0.1.0 — 原型测试包

原创 SSH 中文管理程序，无网页面板。Python 3 标准库 + 官方 Xray-core / sing-box 按需安装。**这是开发预览，不是经过实机认证的生产发行版。请先使用可重装的空白测试 VPS。**

## 安装
适用目标：systemd、AMD64 / ARM64、Python 3.9+ 的 Linux（Debian 12/13、Ubuntu 22.04/24.04 是计划测试目标，并未真正部署验证）。需要 openssl、系统 CA、可访问 GitHub API/Release。首次使用会下载对应内核，开机服务使用独立 nexus-* 名称；不自动调整防火墙、SSH 或 BBR。不要在已经使用其他代理的机器上直接安装，端口可能冲突。

把 ZIP 通过 SFTP 上传到 VPS，完整解压，从解压目录运行：
```sh
unzip Nexus-Box-v0.1.0-preview.zip
cd nexus-box
sudo bash install.sh
sudo nexus
```
1. 菜单 1：输入自己的公网 IPv4 或域名、选择实际出口网卡、设置显示用流量额度。
2. 菜单 2：创建节点。先尝试 REALITY 或 HY2。保留随机密码与短 ID，不要分享私钥。服务器或运营商防火墙需自行放行节点端口。
3. 菜单 3：查看链接。HY2 自签名仅适合确实支持且启用 SHA256 固定验证的客户端；如果客户端忽略 pin，不能依赖该链接保护身份。优先使用可信证书。
4. 菜单 6：设置订阅。公网模式必须提供已有、匹配地址且受信任的证书与密钥。默认本机 HTTP 不公开，不能直接用于手机的公网订阅。菜单 7 输出私密 URL。不要公开 URL 或放到公共仓库。
5. 菜单 5：网卡流量历史。订阅刷新返回 Base64 节点列表和 Subscription-Userinfo 响应头（含 upload、download、total、expire）。
6. 如需无域名可信证书，可使用菜单 10 的实验性 Certbot IP 证书入口，需要事先安装官方 Certbot 5.4+、公网 IP、TCP 80 可达、联系邮箱并确认 Let's Encrypt 条款。签发后把输出的完整证书和密钥路径用于菜单 2/6。Certbot 必须由系统配置自动续期；部署 hook 只尝试重启本项目的已启动 TLS 服务。未实际申请证书或验证续期。若续期路径/权限错误，需手动处理。证书可通过现有证书文件或 Certbot 提供，本项目不保证签发成功。
7. 菜单 9 备份状态文件（含密钥，保留 root-only；不涵盖外部证书文件）。卸载：从源码目录 sudo bash uninstall.sh，保留 /etc/nexus-box 数据；不会卸载其他软件。

## 实现状态
- 已编写：REALITY Vision、实验性 XHTTP REALITY、HY2、AnyTLS（可信 TLS），IPv4 入站。
- Xray/sing-box 官方 Release、架构/版本与官方 SHA-256 校验，缺可信摘要即停止，不使用第三方镜像。HTTPS 连接、限制重定向，不执行下载的第三方 shell。下载后的可执行文件在哈希校验后执行版本检查。只安装缺失内核，内核升级/正式版本迁移尚未实现。
- SNI 自动随机候选并从 VPS 进行 TLS 1.3/H2 可达性检测；此检测不代表完全满足 REALITY 官方所有目标要求。SNI 首装后固定。手动输入同样验证。
- 节点配置通过官方核心的 config test/check 再重启服务，错误时尝试恢复旧配置和服务状态；未做真实故障注入验证。
- 服务通过 systemd 管理，各自独立配置；服务仍以 root 身份运行但限制部分能力、禁止新增权限。代理默认拒绝若干私网地址与危险端口，但未经完整安全审计，不应用作任意多租户公共服务。
- 流量采用所选网卡 rx/tx 计数，自安装后每约 15 秒记录到 root-only JSON。UTC 月累计，包含 SSH、代理两方向及所有网卡相关流量，**不是代理有效载荷、每用户计费、服务商账单**；转发会在网卡上产生进出两程，计数口径需明确。采样间重启或计数器重置可能丢失最后区间；跨月误差上限约一个采样周期；改变网卡会重新累计。额度仅显示，不限制、不停用。0 表示未设额度，部分客户端显示习惯不同。实时速率是最近采样平均。
- 单一私密订阅 token，可轮换；尚无每用户独立订阅、流量限速、流量封禁、到期策略；不开放管理 API。HTTPS 服务使用现有可信证书，默认只绑定 localhost；证书续期后可能需重新加载服务。HTTP 请求不记录订阅 token。
- 待开发：TUIC、VLESS Encryption、FinalMask、用户级计量/限速、自动流量停用、二维码、交互配置修改、恢复操作入口、安装器升级、完整安全审计及实机测试。首次安装如果失败会留下部分文件，需检查并手动清理；不宜覆盖现有文件。升级/迁移策略留给后续版本。

## 本地开发验证
```sh
cd nexus-box
python3 -m unittest discover -s tests -v
bash -n install.sh uninstall.sh renew-hook.sh
python3 -m compileall -q nexus
```
测试不需要 root，不下载二进制，不修改系统。当前环境 GitHub 直接克隆受限制，没有实际部署 VPS，未验证小火箭导入。测试仅验证本地逻辑；官方内核 config check 和服务启动将在真实安装时执行。

## 官方文档
- Xray: https://github.com/XTLS/Xray-core ; https://xtls.github.io/en/config/transports/reality.html
- sing-box: https://github.com/SagerNet/sing-box ; https://sing-box.sagernet.org/configuration/inbound/hysteria2/
- Hysteria2 URI: https://v2.hysteria.network/docs/developers/URI-Scheme/
- Certbot IP 证书: https://letsencrypt.org/2026/03/11/shorter-certs-certbot

尚未发布 GitHub；源码为本轮原创开发，依赖官方下载的各内核并适用其自身开源许可证。若公开发布需另行确定本项目许可证和完成发布前审查。
