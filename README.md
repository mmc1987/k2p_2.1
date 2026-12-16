# K2P OpenWrt 固件构建（k2p_2.1）

GitHub Actions 自动编译 Phicomm K2P（ramips/mt7621）LEDE 固件。基于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 模板。

## 本仓库身份

| 项 | 值 |
|---|---|
| 管理地址 | 192.168.2.1 |
| WAN | PPPoE（tx220323lqc3 / 11111111） |
| 2.4G WiFi | CMCC / 1234567890 / HT20（ra0） |
| 5G WiFi | ASUS_5G / XLGG1987 / VHT80（rax0） |
| root 密码 | mmc1987..（哈希内置） |
| 固件文件名前缀 | `k2p_2.1-YYYYmmdd-HHMM-` |

注意：光猫为路由模式时 PPPoE 拨不上，需改 DHCP（实体机曾临时改过；仓库默认仍为 PPPoE，见"已知问题"）。

姊妹仓库 [k2p_7.1](https://github.com/mmc1987/k2p_7.1)：192.168.7.1 / DHCP / ASUS + 纪屁屁。**两仓库仅用户配置不同，其余必须保持一致。**

## 源码与架构选择

- 源码：`mmc1987/lede` 分支 `fix/iwinfo-ra-backend`（coolsnowwolf/lede 的 fork）
- 内核 5.10 + **mt7615d_dbdc 闭源驱动 → 2.4G/5G 双频并发（DBDC）**
- 旧 swconfig 架构（eth0=LAN、eth1=WAN），**不是 DSA**
- 为什么不用 coolsnowwolf master：master 已把 K2P 迁到 DSA + mt7615e 开源驱动，只能单频；fork 保留双频，并带 iwinfo/rpcd 对 ra0 接口的修复
- feeds（packages/luci/routing/telephony）跟随 coolsnowwolf 滚动分支，zerotier 为**新格式**（global + network 段）

## 定制机制（重要）

所有定制通过 `files/etc/uci-defaults/99-*` 脚本：首启时系统按实际硬件生成正确配置，脚本只注入差异值，执行后自删除，**恢复出厂后会自动重跑**。

⚠️ 不要在 `files/etc/config/` 内置静态 network/wireless——历史教训：内置的旧架构配置在源码迁移后失效，导致刷机后网络全断。

| 文件 | 作用 |
|---|---|
| `99-custom-network` | LAN IP、WAN 模式 |
| `99-custom-wireless` | SSID/密码/带宽（mt_dbdc 格式，ra0/rax0） |
| `99-custom-zerotier` | 启用 + 加入网络 8056c2e21cfb5ca1 + 身份持久化（config_path） |
| `99-custom-services` | 删 DDNS 示例条目并停服务、dnsmasq 缓存 1000、关 ttyd |
| `99-root-password` | root 密码哈希 |
| `files/etc/firewall.user` | ZeroTier 的 fw3 放行规则（zt+ 入站 + LAN 双向转发；zerotier 包自带钩子只支持 fw4） |
| `.config` | 包选择（已移除 vlmcsd/openvpn/vsftpd/filetransfer/ssr-plus 等） |
| workflow `FW_TAG` | 固件命名标识 |

## 私有配置注入（ZeroTier 身份）

ZeroTier 节点身份（identity.secret，节点 `4b59652750`，与现网设备一致）存于私有仓库 [mmc1987/Openwrt_etc](https://github.com/mmc1987/Openwrt_etc) 的 **`k2p_2.1` 分支**（main 分支为 x86 配置，各分支互不混用）。workflow 的 "Load private files overlay" 步骤用 token 克隆该分支，注入 `files/etc/config/zero/`。

- 所需 secret：`CONFIG_REPO_TOKEN` 或 `ACTIONS_TRIGGER_PAT`（对 Openwrt_etc 有读权限的 PAT）；克隆失败立即中止编译
- `99-custom-zerotier` 设 `config_path='/etc/config/zero'` + `copy_config_path='1'`：每次启动 zerotier 从内置目录复制身份，**重启/恢复出厂/breed 重刷/sysupgrade 均不丢身份**
- **Release 为 draft**：固件含身份私钥，公开发布即可被冒充节点
- 身份取自实机现有节点，刷机后 **my.zerotier.com 无需重新授权**
- 身份文件永远不得提交进本公开仓库

## 编译

### 云端（GitHub Actions，推荐）

- 触发：Actions → **OpenWrt Builder** → Run workflow（push 不会自动触发；update-checker 检测到上游更新会 dispatch）
- 流程：初始化环境 → 克隆 fork 源码 → 更新/安装 feeds → 载入本仓库 `.config` 与 `files/` → `make defconfig` → 下载源码包 → `make` 编译 → 固件重命名 → 发布 Release
- 耗时约 1 小时；失败时进对应 run 看日志（重点看 Compile the firmware 步骤）
- 产物：Releases 中的 `k2p_2.1-时间戳-ramips-mt7621-phicomm_k2p-squashfs-sysupgrade.bin`（另有 initramfs 版），sha256sums 按新文件名生成

### 本地

依赖（Ubuntu/Debian，勿用 macOS 直接编译）：

```sh
sudo apt install build-essential clang flex bison g++ gawk gettext git \
  libncurses5-dev libssl-dev python3-distutils rsync unzip zlib1g-dev file wget
```

步骤：

```sh
git clone https://github.com/mmc1987/lede -b fix/iwinfo-ra-backend
cd lede
./scripts/feeds update -a
./scripts/feeds install -a
cp /path/to/k2p_2.1/.config .config
cp -r /path/to/k2p_2.1/files .
make defconfig
make download -j8
make -j$(nproc)        # 失败时改用 make -j1 V=s 看详细错误
```

产物在 `bin/targets/ramips/mt7621/`。

### .config 维护

- 目标机型：ramips/mt7621/phicomm_k2p，由 `make menuconfig` 生成
- 源码更新后 `make defconfig` 会自动修正失效符号（不存在的包被丢弃、新包默认不选）
- 改包选择：本地 menuconfig 调整后提交新 `.config`；或直接编辑符号行（`=y` ↔ `# ... is not set`）

## 刷机（breed）

1. ⚠️ **闪存布局必须选 K2P 对应的正确选项**——选错会红蓝灯循环重启（曾因此误判为固件问题，排查良久）
2. 建议先"恢复出厂设置"擦掉旧配置层，再刷入 sysupgrade.bin
3. 刷后电脑接 LAN 口自动获取 IP，浏览器进 192.168.2.1，root / mmc1987..

## 维护规则

- **共性改动两仓库同步，身份文件（network/wireless 脚本、FW_TAG）各自保留**
- **ZeroTier 身份只在私有仓库 Openwrt_etc 的 k2p_2.1 分支；本仓库不得出现身份文件；Release 必须 draft**
- 改 root 密码：`openssl passwd -1 '新密码'` 生成哈希替换进 99-root-password（macOS 自带 LibreSSL 不支持 -5/-6）
- 仓库公开：PPPoE 账号、WiFi 密码为明文（root 是哈希），介意暴露可转私有
- 本仓库另有 `snapshot-2024-07` 分支：2024 年 7 月冻结快照（5.4 内核 + 同期 feeds），Run workflow 选该分支即可构建；不含后续功能

## 已知问题

- **光猫路由模式时 PPPoE 拨不上**（PADO 超时）：改用 DHCP 或把光猫改桥接
- LuCI 旧版无线页面保存时可能丢掉 htmode 选项（驱动按默认值跑）
- ZeroTier：身份已持久化（私有分支注入，与现网节点一致），刷机/重启/恢复出厂均无需重新授权；远端访问 LAN 仍需加托管路由 `192.168.x.0/24 → 路由器 ZT IP`
- 128MB 内存偏紧（可用 ~15MB 属正常）；再腾余量可关 nlbwmon/arpbind/oui
- 无害日志噪音：`mt7621-pci Parsing DT failed`、`l1profile.dat Error 2`

## 致谢

模板 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)（MIT），源码 [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)。