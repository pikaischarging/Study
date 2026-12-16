# Ubuntu 命令速查：与 RHEL 8 对比

适合熟悉 RHEL 8、刚开始使用 Ubuntu 的用户。命令以 Ubuntu Server 和 RHEL 8 常见默认配置为准；不同版本、云镜像或企业策略可能略有差异。

## 先记住这 6 个差异


| 任务      | Ubuntu                                | RHEL 8                                                               |
| ------- | ------------------------------------- | -------------------------------------------------------------------- |
| 软件包管理   | `apt` / `apt-get`，底层包格式 `.deb`        | `dnf`（兼容 `yum`），底层包格式 `.rpm`                                         |
| 安装软件    | `sudo apt install 包名`                 | `sudo dnf install 包名`                                                |
| 更新软件    | `sudo apt update && sudo apt upgrade` | `sudo dnf check-update` 后 `sudo dnf upgrade`（或直接 `sudo dnf upgrade`） |
| 防火墙常用前端 | `ufw`（不一定预装或启用）                       | `firewalld`，常用 `firewall-cmd`                                        |
| 强制访问控制  | 通常是 AppArmor                          | SELinux，RHEL 通常默认启用                                                  |
| 网络配置    | 常见 Netplan；桌面/部分系统用 NetworkManager    | NetworkManager，常用 `nmcli`                                            |


两者很多基础命令相同：`ls`、`cd`、`grep`、`find`、`ssh`、`systemctl`、`journalctl`、`ip`、`tar`、`chmod` 等。命令差异通常集中在软件包、网络配置、防火墙、SELinux/AppArmor 和服务默认值。

## 1. 软件包管理

### Ubuntu：APT

```bash
sudo apt update                 # 更新软件包索引，不等于升级软件
sudo apt upgrade                # 升级已安装的软件
sudo apt install nginx          # 安装软件
sudo apt remove nginx           # 卸载软件，保留部分配置
sudo apt purge nginx            # 卸载软件并删除系统级配置
sudo apt autoremove             # 移除不再需要的依赖
apt search nginx                # 搜索软件包
apt show nginx                  # 查看软件包信息
apt list --installed            # 列出已安装软件包
```

### RHEL 8：DNF

```bash
sudo dnf check-update           # 检查可用更新；有更新时返回码可能非 0
sudo dnf upgrade                # 升级软件
sudo dnf install nginx          # 安装软件
sudo dnf remove nginx           # 卸载软件
sudo dnf autoremove             # 移除不再需要的依赖
sudo dnf search nginx           # 搜索软件包
sudo dnf info nginx             # 查看软件包信息
sudo dnf list installed         # 列出已安装软件包
```

### 常见包名可能不同

Ubuntu 与 RHEL 的软件包名称、拆分方式和仓库内容不保证相同。比如开发工具集合常见写法是 Ubuntu 的 `build-essential` 与 RHEL 的 `Development Tools` 软件组。先用 `apt search` 或 `dnf search` 确认，不要只把系统名机械替换。

添加第三方软件源时，Ubuntu 常见 `.deb` 仓库或 PPA；RHEL 常见 RPM 仓库或模块流。不要混用两边的仓库或包文件。

## 2. 服务管理：大部分相同

Ubuntu 和 RHEL 8 都通常使用 systemd：

```bash
sudo systemctl status ssh       # 查看服务状态（Ubuntu 的 SSH 服务名常为 ssh）
sudo systemctl status sshd      # RHEL 常见服务名为 sshd
sudo systemctl start nginx      # 启动
sudo systemctl stop nginx       # 停止
sudo systemctl restart nginx    # 重启
sudo systemctl enable nginx     # 设置开机启动
sudo systemctl disable nginx    # 取消开机启动
sudo systemctl enable --now nginx  # 设置开机启动并立即启动
```

注意：软件包名、服务名不一定一样。Ubuntu 上 OpenSSH 服务常叫 `ssh`，RHEL 上常叫 `sshd`。不确定时可运行 `systemctl list-unit-files | grep -i ssh`。

## 3. 日志与故障排查

```bash
sudo journalctl -u nginx                 # 查看指定服务日志
sudo journalctl -u nginx -n 100          # 最近 100 行
sudo journalctl -u nginx -f               # 实时跟踪
sudo journalctl -b                        # 本次启动以来的系统日志
sudo journalctl -p err -b                 # 本次启动的错误级别日志
```

传统日志文件位置有差异：Ubuntu 常见 `/var/log/syslog`、`/var/log/auth.log`；RHEL 常见 `/var/log/messages`、`/var/log/secure`。现代系统也可优先用 `journalctl`。

```bash
df -h             # 文件系统空间
du -sh /路径      # 目录占用
free -h           # 内存
uptime            # 运行时间和负载
ps aux            # 进程
ss -tulpn         # 监听端口
```

## 4. 网络与主机名

查看网络状态的常见命令：

```bash
ip addr                              # 查看网卡和 IP 地址
ip route                             # 查看路由表和默认网关
hostnamectl                          # 查看主机名及系统信息
resolvectl status                    # 查看 DNS 状态（系统使用 systemd-resolved 时）
```

### Ubuntu Server：Netplan 静态 IP 示例

Ubuntu Server 常用 Netplan；配置文件一般在 `/etc/netplan/`。先确认文件名和网卡名，不要直接照抄示例中的 `ens33` 或地址：

```bash
ls /etc/netplan/                     # 查看 Netplan 配置文件
ip link                              # 查找网卡名，例如 ens33、enp0s3
sudo cp /etc/netplan/01-netcfg.yaml /etc/netplan/01-netcfg.yaml.bak  # 修改前备份（替换成实际文件名）
sudoedit /etc/netplan/01-netcfg.yaml # 用编辑器修改配置
```

配置示例（将网卡名、IP、网关、DNS 替换成网络管理员提供的值；YAML 缩进必须正确）：

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 8.8.8.8]
```

```bash
sudo netplan generate                  # 检查配置能否生成
sudo netplan try                       # 临时应用并等待确认；未确认通常会回滚，远程操作优先用此命令
sudo netplan apply                     # 应用配置（确认配置正确后使用）
ip addr                                # 检查新 IP
ip route                               # 检查默认路由
```

若使用 DHCP，可将网卡配置简化为 `dhcp4: true`，并移除静态地址、路由和 DNS 配置。远程 SSH 修改网络可能导致断连；先备份并确保有控制台或备用连接。

### Ubuntu 使用 NetworkManager 时：nmcli 示例

只有系统启用了 NetworkManager 时才适用；`nmcli: command not found` 或没有对应连接时，通常应检查 Netplan，而不是盲目套用以下命令。

```bash
nmcli device status                    # 查看网卡状态及其是否由 NetworkManager 管理
nmcli connection show                  # 列出已保存的网络连接
nmcli connection show "Wired connection 1"  # 查看指定连接详情（替换为实际连接名）
sudo nmcli connection modify "Wired connection 1" ipv4.method auto  # 将连接改为 DHCP
sudo nmcli connection up "Wired connection 1"  # 重新启用连接以应用配置，远程操作可能断连
```

NetworkManager 静态 IPv4 示例（替换连接名、网卡 IP、网关和 DNS）：

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "192.168.1.1 8.8.8.8"  # 设置静态 IP、网关和 DNS
sudo nmcli connection up "Wired connection 1"  # 重新启用连接并应用设置
```

RHEL 8 常见做法也是 `nmcli`；Ubuntu Server 则更常见 Netplan，实际以 `nmcli device status` 和 `/etc/netplan/` 配置为准。不要同时用 Netplan 和 nmcli 管理同一接口。

## 5. 防火墙

### Ubuntu：UFW 常用操作

Ubuntu 常见的简化防火墙前端是 UFW。先查看状态；如果未安装，可在已配置软件源且允许安装软件的环境中运行 `sudo apt install ufw`。

```bash
sudo ufw status verbose                 # 查看 UFW 状态、默认策略和规则
sudo ufw allow 22/tcp                   # 允许 TCP 22（SSH）；远程操作前先放行
sudo ufw allow 80/tcp                   # 允许 TCP 80（HTTP）
sudo ufw allow 443/tcp                  # 允许 TCP 443（HTTPS）
sudo ufw deny 23/tcp                    # 拒绝 TCP 23（示例端口）
sudo ufw delete deny 23/tcp             # 删除刚才的拒绝规则
sudo ufw enable                         # 启用 UFW；启用前先确认 SSH 已放行
sudo ufw reload                         # 重新加载规则
sudo ufw disable                        # 停用 UFW
```

### 对应的 RHEL 8：firewalld

以下操作大致对应上面的 UFW 操作。RHEL 上应使用 `firewall-cmd` 管理 firewalld；Ubuntu 上则优先使用 UFW，除非系统明确配置了 firewalld。

```bash
sudo firewall-cmd --state                               # 查看 firewalld 是否运行
sudo firewall-cmd --list-all                            # 查看当前默认区域的规则
sudo firewall-cmd --permanent --add-port=22/tcp         # 永久开放 TCP 22
sudo firewall-cmd --permanent --add-port=80/tcp         # 永久开放 TCP 80
sudo firewall-cmd --permanent --remove-port=23/tcp      # 永久移除 TCP 23 规则
sudo firewall-cmd --reload                              # 重新加载永久规则
```

UFW 常用 `allow/deny` 写端口规则；firewalld 可按服务名或端口配置，且 `--permanent` 规则通常需 `--reload` 后生效。防火墙规则可能切断远程连接：SSH 操作前先确认已允许 SSH（常见 TCP 22），并核对实际防火墙及默认区域，不要同时盲目配置多个防火墙前端。

## 6. 用户、权限与提权

基础命令大体相同：

```bash
whoami
id 用户名
sudo 命令
sudo -i                         # 进入 root 登录 shell
sudo passwd 用户名
sudo useradd -m 用户名
sudo usermod -aG sudo 用户名    # Ubuntu 常见管理员组
sudo usermod -aG wheel 用户名   # RHEL 常见管理员组
```

Ubuntu 常见管理员组是 `sudo`，RHEL 常见是 `wheel`；实际权限取决于 `/etc/sudoers` 和 `/etc/sudoers.d/` 配置。修改 sudoers 应使用 `sudo visudo`，不要直接用普通编辑器覆盖文件。

## 7. 磁盘与挂载

```bash
lsblk -f                 # 查看磁盘、分区和文件系统
blkid                    # 查看 UUID 和文件系统类型
findmnt                  # 查看挂载信息
df -h                    # 查看空间使用
```

永久挂载通常需要修改 `/etc/fstab`，Ubuntu 和 RHEL 都是如此。建议用 UUID 而非易变的设备名；改完先执行 `sudo mount -a` 检查配置，避免重启后无法启动。操作分区、格式化或挂载前务必确认设备名和数据备份。

## 8. 系统版本、内核与重启

```bash
cat /etc/os-release       # 查看发行版及版本
uname -r                  # 查看内核版本
sudo reboot               # 重启
sudo shutdown -h now      # 立即关机
```

## 9. Ubuntu 到 RHEL 8 的速记替换

```text
apt update                 → dnf check-update
apt upgrade                → dnf upgrade
apt install 包名           → dnf install 包名
apt remove 包名            → dnf remove 包名
ufw status                 → firewall-cmd --list-all
/var/log/syslog            → /var/log/messages（也可查 journalctl）
/var/log/auth.log          → /var/log/secure（也可查 journalctl）
管理员组 sudo              → 管理员组 wheel
```

这只是常见操作的对照，不代表所有命令可以逐字替换；尤其仓库、包名、服务名、网络配置和安全策略需要在目标机器上确认。

## 安全使用建议

* 先用 `man 命令` 或 `命令 --help` 查看参数，例如 `man apt`、`nmcli --help`。
* 涉及 `sudo`、删除文件、改防火墙、网络或磁盘时，先确认目标和影响范围。
* 远程改网络或防火墙前，确保有备用登录方式或控制台。
* 不要将网上针对 RHEL 的 SELinux 关闭建议直接套用到 Ubuntu，也不要将 Ubuntu 的 AppArmor 操作照搬到 RHEL。

