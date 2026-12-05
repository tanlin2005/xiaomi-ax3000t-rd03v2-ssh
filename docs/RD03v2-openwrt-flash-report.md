# RD03v2 从原厂固件到 OpenWrt 的完整刷写实录

> 本文是一次**真实单机**的完整记录：AX3000T 高通版（RD03v2）在 MiWiFi 2.0.28 上取得 root，随后备份全分区并刷入 OpenWrt。
> 记录目的是补上「SSH 拿到 root 之后还能做什么、有哪些机型专属的坑」，同时也留下了本项目 `unlock_ax3000t.py` 在**本机**触发失败的现场数据。
> 所有凭据、SN、MAC 均已脱敏。

---

## 0. 适用范围与前提

| 项目 | 说明 |
| :--- | :--- |
| 机型 | AX3000T 高通版（RD03v2），机身标签可能写作 RD03 / RD03v2 |
| 原厂固件 | 2.0.28（2.0.12 同理，但本记录只覆盖 2.0.28） |
| 目标系统 | [ADCDS/openwrt-xiaomi-ax3000t-rd03v2](https://github.com/ADCDS/openwrt-xiaomi-ax3000t-rd03v2) `v2.1.4`（`qualcommax/ipq50xx`，内核 `6.18.55`） |
| 操作端 | macOS + Python 3.13（Windows 下用 PowerShell 等价命令即可） |
| 风险 | 刷写阶段断电可能变砖；**官方 OpenWrt 不支持 RD03v2**，切勿刷官方镜像 |

> 只做 SSH 解锁、不换系统的用户，看到第 1 节即可停止。

---

## 1. 阶段一：取得 root

本项目 `unlock_ax3000t.py` 是首选路径，按 README 走完「恢复出厂 → 不走向导 → 网线直连 → 选 1」即可。

### 1.1 本机的实际情况：HTTP 成功，Type-7 未生效

本机在该版本（上游 HEAD `c43a175`）上的表现：

- 出厂免密登录返回 `code=0`、token 正常；
- `set_wifi_without_restart` 两次写入全部成功，**回读确认注入串已持久化**到 Wi-Fi 的 `encryption` 字段；
- 但 Type-7 触发之后，路由器**从未回连**本地载荷服务（`StagerServer.triggered == False`），客户端侧出现 `ConnectionResetError` / `UNEXPECTED_EOF_WHILE_READING`。

已排除：回调 IP 误判（VPN 抢路由 → `198.18.0.1`）、槽位被取凭据连接占用、设备非向导态、固件版本不支持、主机端口被拦、注入未写入。

### 1.2 可用的替代路径（同一台机器验证通过）

改用 `ADCDS/xiaomi-openwrt-install` 的 `install.py`，走同一条 Type-7 路径成功：

```bash
git clone https://github.com/ADCDS/xiaomi-openwrt-install
cd xiaomi-openwrt-install
pip3 install -r requirements.txt
python3 install.py --device rd03v2 --stage preflight
```

关键日志（脱敏节选）——注意 TLS 握手前的三次失败：

```text
[1] hardware=RD03v2 rom=2.0.28 inited=0
[1] tcp/19553 open -- cab_meshd is in CAP mode
    (TLS 1/4: SSLEOFError; slot busy, waiting 15s)
    (TLS 2/4: SSLEOFError; slot busy, waiting 15s)
    (TLS 3/4: SSLEOFError; slot busy, waiting 15s)
[2] TLS up (TLSv1.2, no client cert)
[2] type-4 auth sent (forged constant-key HMAC)
[2] type-5 -> ST_RUNNING; waiting for the sync config
[2] leaked web_passwd256 = <redacted>
[2] admin session minted
[4] TLS up (TLSv1.2)
[4] type-4 auth sent
[4] type-5 -> ST_RUNNING
[4] type-7 sent -> cap_init -> mimesh_init eval (root)
[+] ROOT CALLBACK: /<token>/pwned?uid=0_user=root_host=XiaoQiang
```

**对本项目的可复用结论**：`cab_meshd` 的单会话槽位在 TCP 关闭后不会立即释放。若「取凭据」和「发 Type-7」是两条先后紧邻的连接，第二次握手会被拒。可行的做法是**同一条会话内完成 auth → running → type-7**，或在重连前等待 15–30 秒并重试（实测第 4 次、约 45 秒后成功）。

拿到 root 后先确认身份，再往下走：

```bash
nvram get model          # 期望输出 RD03v2
nvram get flash_type     # 本机 0x11 -> ESMT F50D1G41LB
cat /proc/mtd            # 分区表，务必留存
```

---

## 2. 阶段二：预检（不写入任何内容）

推荐直接用 `install.py` 的只读阶段，把机型、NAND、分区与启动槽一次性读全：

```bash
python3 install.py --device rd03v2 --stage preflight
```

本机输出要点：

```text
[1] nvram model = 'RD03v2'
[1] nvram flash_type = 0x11 -> ESMT F50D1G41LB
[1] NAND ECC: stock runs 8-bit ECC (page 2048+128 B)
[1] rootfs:   mtd18 31457280 B
[1] rootfs_1: mtd19 31457280 B
[1] running slot = rootfs, flag_boot_rootfs = 0, flag_last_success = 0
[1] image fits rootfs_1 (31457280 B)
```

要点：

- `flag_last_success` 才是选槽依据，`flag_boot_rootfs` 只是记录结果；
- 空闲槽 `rootfs_1` 可以在系统运行时安全写入，这是后面 pivot 的基础；
- **8-bit ECC** 机器会触发门禁，需要显式 `--allow-untested-8bit-nand` 才继续（见第 4 节）。

---

## 3. 阶段三：全分区只读备份

在动任何固件槽之前，先做整片备份（本机 26 个分区、约 202 MB）：

```bash
mkdir -p backups/full_nand && cd backups/full_nand
for i in $(seq 0 25); do
  name=$(awk -v n="mtd$i" '$1==n":"{gsub(/"/,"",$4);print $4}' /proc/mtd)
  [ -n "$name" ] && dd if=/dev/mtd$i of=$(printf '%02d' $i)-$name.bin bs=65536 conv=noerror,sync
done
sha256sum *.bin > SHA256SUMS.txt
```

**踩过的坑**：`cfg` / `user` / `plugin` 三个 UBI 卷因 `/data` 已挂载，`dd` 会报
`can't open '/dev/mtd23': Resource busy`。改为从 UBI 字符设备读：

```bash
# 先确认卷号与 LEB 数
ubinfo -a
# 例：/dev/ubi1_1 58 个 LEB、ubi1_2 149 个、ubi1_3 229 个
dd if=/dev/ubi1_1 of=cfg-ubi.bin bs=126976 conv=noerror,sync
```

备份里必须包含 `0:APPSBLENV`、`0:ART`、`bdata`、`0:APPSBL`——这四个是恢复出厂无线校准与引导环境的依据。

---

## 4. 阶段四：pivot（写入空闲槽）

本机 NAND 为 **8-bit ECC**，因此预检会拒绝，需要显式放行：

```bash
python3 install.py --device rd03v2 --stage pivot --allow-untested-8bit-nand
```

pivot 做三件事：把 RAM 版 initramfs 写进**空闲槽** `rootfs_1`（mtd19）、清零失败计数、切换启动标志。写入完成后读回校验：

```text
md5(readback) == md5(image)   # 本机一致
```

此时原厂系统仍在 `rootfs`（mtd18）完好，拔电重启可回到原厂——这是整条流程唯一的安全网，**在 sysupgrade 之前不要动它**。

---

## 5. 阶段五：sysupgrade（不可逆）

从 RAM 系统执行，写入 ADCDS 发布页的 `squashfs-sysupgrade.bin`：

```bash
sysupgrade -n /tmp/openwrt-qualcommax-ipq50xx-xiaomi_mi-router-ax3000t-v2-squashfs-sysupgrade.bin
```

刷后布局（本机实测）：

| MTD | 名称 | 大小 |
| :--- | :--- | :--- |
| mtd18 | `ubi_kernel` | `0x02400000`（36 MiB） |
| mtd19 | `rootfs` | `0x05180000`（81.5 MiB） |

---

## 6. 阶段六：验证（必须做两次启动）

1. **软重启**：`reboot`，确认版本、时区、Wi-Fi 配置保留；
2. **断电冷启动**：拔电 10 秒再上电，确认能自启（`uptime` 归零、`boot_id` 变化）。

本机两次均通过：`OpenWrt SNAPSHOT r0+38072`，`Asia/Shanghai`，无线接口存在但默认 `disabled`（需手动启用 SSID）。

常用核对命令：

```bash
ubus call system board
uci show wireless | grep -E 'ssid|disabled'
ip -br a
df -h
```

---

## 7. 回滚路径

| 方式 | 前提 | 说明 |
| :--- | :--- | :--- |
| 小米路由器修复工具 | Windows + 原厂 `miwifi_rd03v2_*.bin` | 断电重上电后由工具自动 TFTP 推送 |
| 手动 TFTP | 电脑设 `192.168.31.2/24` | 开机瞬间向 `192.168.31.1` 推送固件 |
| 全分区备份 | UART / 编程器 | 仅极端情况，不要把网页刷写当作恢复手段 |

---

## 8. 本机硬件事实（供后续适配参考）

| 项目 | 实测值 |
| :--- | :--- |
| SoC / 5G | IPQ5018 / QCN6122 |
| 交换机 | AN8855（`AN8855 91337 0 - Live`） |
| NAND | ESMT F50D1G41LB，128 MB，`flash_type=0x11` |
| 页 / ECC | 2048 + 128 B，8-bit |
| DTS 型号 | `qcom,ipq5018-mp03.3` |
| OpenWrt 网口 | `br-lan` = `lan2/lan3/lan4`，`wan` 为独立 netdev |
| 可用内存 | 170.4 MiB / 256 MB |
| 待机温度 | CPU 60 °C，SoC 59 °C |

---

## 9. 免责与脱敏

- 本文不含任何可直接登录设备的凭据；SN、MAC、密码、stok/token、`web_passwd256` 摘要均已脱敏。
- 硬件存在批次差异，**不要把他机的 MTD 编号当成自己机器的编号**，一切以本机 `cat /proc/mtd` 与预检输出为准。
- 刷机风险自负；本文只记录一次成功与一次失败，不构成任何保证。
