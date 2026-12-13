# 手机远程控屏 · 自建 RustDesk 中继 · 三端分工执行手册

> **这份文档给 AI 用。** 它把一个完整的「自建中继 + 远程控屏」工程拆成三段互不干扰的任务，每段可以交给不同地方的 AI 独立执行。
> 所有 IP、密钥、设备 ID 均为占位符，实际值由上一段产出、下一段消费，文档本身不含任何真实凭据。

---

# 0. 这份文档怎么用

## 两种使用方式

### 方式 A：三台机器，三个 AI（并行/接力）

把对应章节分别丢给三处的 AI，并告诉它身份：

| 给谁 | 丢哪一段 | 告诉它什么 |
|---|---|---|
| 服务器上的 AI | 「第一部分 · 中继服务器端」 | "你是中继服务器管理员，按这部分执行" |
| 手机/模拟器上的 AI | 「第二部分 · 被控端」 | "你是被控端操作员，这是服务器地址和 Key：…" |
| 主机上的 AI | 「第三部分 · 控制端」 | "你是控制端操作员，这是服务器地址、Key、设备 ID、密码：…" |

信息按这个顺序传递：

```
第一部分产出 ──┬─> RELAY_SERVER_IP + RELAY_KEY ──┬─> 第二部分的输入
               │                                 └─> 第三部分的输入
               │
第二部分产出 ──┴─> DEVICE_ID + ONE_TIME_PASSWORD ──> 第三部分的输入
```

### 方式 B：一台主机，一个 AI（串行，走 SSH）

如果主机已经能 SSH 登录中继服务器和被控端（例如被控端是开了 SSH 的模拟器），那**一个 AI 在主机上就能跑完全程**：

```
主机（AI 在此执行）
  ├─ ssh root@RELAY_SERVER_IP  ──> 执行第一部分
  ├─ ssh DEVICE_SHELL          ──> 执行第二部分
  └─ 本机执行                 ──> 执行第三部分
```

这种情况下**不需要**在文档里写「主机怎么连上手机」——SSH 通道已经存在，AI 直接远程执行第二部分的命令即可。详见第 5 章。

---

# 1. 角色分工总表

| 角色 | 典型设备 | 你要做的事 | 你要产出 |
|---|---|---|---|
| **中继服务器** | 任意有公网 IP 的 Linux VPS | 部署 hbbs + hbbr，开端口 | `RELAY_SERVER_IP`、`RELAY_KEY` |
| **被控端** | **电脑里的 Android 虚拟机**（MuMu 等模拟器） | 装 RustDesk，配服务器，授权录屏和触控 | `DEVICE_ID`、`ONE_TIME_PASSWORD` |
| **控制端** | **你的真手机**（或任何装了 RustDesk 的设备：另一台电脑、平板） | 装 RustDesk，配服务器，发起连接 | 连接成功 |

---

# 2. 第一部分 · 中继服务器端

> **给服务器上的 AI 的指令**：你是这台公网 Linux 服务器的管理员。它的唯一职责是给「电脑里的虚拟机」和「你的真手机」牵线搭桥。请按本章完成 RustDesk 中继服务部署，最后输出两个值给下一环节：服务器公网 IP 和服务器 Key。

## 2.1 前置检查

```bash
# 确认系统与架构
uname -m                     # 期望 x86_64
cat /etc/os-release | head -3
free -m | head -2            # 至少 512 MB 可用内存
ss -lntup | grep -E '2111[5-9]' || echo "端口空闲"
```

**要求**：x86_64 架构、≥512 MB 内存、21115–21117 端口未被占用。

## 2.2 下载服务端二进制

```bash
mkdir -p /opt/rustdesk && cd /opt/rustdesk

# 海外机器直连 GitHub
curl -L -o rd.zip \
  https://github.com/rustdesk/rustdesk-server/releases/download/1.1.14/rustdesk-server-linux-amd64.zip

# 国内机器用镜像
curl -L -o rd.zip \
  https://ghproxy.net/https://github.com/rustdesk/rustdesk-server/releases/download/1.1.14/rustdesk-server-linux-amd64.zip

unzip -o rd.zip
chmod +x amd64/hbbs amd64/hbbr
```

**验证**：`ls -l amd64/` 能看到 `hbbs`、`hbbr`、`rustdesk-utils` 三个文件。

## 2.3 部署 systemd 服务

把下面的 `RELAY_SERVER_IP` 换成**本机公网 IP**（不是内网 IP）：

```bash
cat > /etc/systemd/system/hbbs.service <<'EOF'
[Unit]
Description=RustDesk ID Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/rustdesk
ExecStart=/opt/rustdesk/amd64/hbbs -r RELAY_SERVER_IP:21117
Restart=always
RestartSec=5
LimitNOFILE=100000

[Install]
WantedBy=multi-user.target
EOF

cat > /etc/systemd/system/hbbr.service <<'EOF'
[Unit]
Description=RustDesk Relay Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/rustdesk
ExecStart=/opt/rustdesk/amd64/hbbr
Restart=always
RestartSec=5
LimitNOFILE=100000

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now hbbs hbbr
sleep 3
```

**`-r` 参数**：告诉 hbbs「中继服务器在哪」，客户端拿到的就是这个地址。

## 2.4 验证服务运行

```bash
systemctl is-active hbbs hbbr
# 期望：两行都 active

ss -lntup | grep -E '2111[5-9]'
# 期望看到：
# udp  :21116  hbbs
# tcp  :21115  hbbs
# tcp  :21116  hbbs
# tcp  :21117  hbbr
```

## 2.5 取出 Key

```bash
cat /opt/rustdesk/id_ed25519.pub
```

输出的单行字符串就是 **`RELAY_KEY`**，后面两端都要填。

## 2.6 开放端口

**系统防火墙**：

```bash
# firewalld（CentOS / OpenCloudOS / RHEL 系）
firewall-cmd --permanent --add-port=21115/tcp
firewall-cmd --permanent --add-port=21116/tcp
firewall-cmd --permanent --add-port=21116/udp
firewall-cmd --permanent --add-port=21117/tcp
firewall-cmd --reload

# ufw（Ubuntu / Debian 系）
ufw allow 21115/tcp
ufw allow 21116/tcp
ufw allow 21116/udp
ufw allow 21117/tcp
```

**云厂商安全组**（必须做，否则外网进不来）：

| 云 | 操作入口 |
|---|---|
| 阿里云 / 腾讯云 CVM | 控制台 → 实例 → 安全组 → 入站规则 |
| 腾讯云轻量 | 控制台 → 轻量应用服务器 → 防火墙 |
| 华为云 | 控制台 → 弹性云服务器 → 安全组 |

添加四条入站规则，源 `0.0.0.0/0`：

```
TCP 21115
TCP 21116
UDP 21116     ← 最容易漏，漏了会「连上几秒就断」
TCP 21117
```

**验证（必须在另一台机器上测，不能在服务器本机测）**：

```bash
# Linux / macOS
for p in 21115 21116 21117; do
  nc -zv RELAY_SERVER_IP $p && echo "TCP $p OK"
done

# Windows PowerShell
foreach ($p in 21115,21116,21117) {
  "$p => " + (Test-NetConnection -ComputerName RELAY_SERVER_IP -Port $p -InformationLevel Quiet)
}
```

三条都通才算完成。

## 2.7 本部分交付物

```yaml
RELAY_SERVER_IP: <公网 IP>
RELAY_KEY:       <id_ed25519.pub 的内容>
端口状态:        21115/tcp 21116/tcp 21116/udp 21117/tcp 全部外网可达
```

**交付后的长期动作**：定期 `journalctl -u hbbs | grep update_pk` 观察有哪些设备注册上来，出现不认识的 ID 要排查。

---

# 3. 第二部分 · 被控端（电脑里的 Android 虚拟机）

> **给被控端 AI 的指令**：你负责**电脑里的一台 Android 虚拟机**（MuMu / 雷电 / 逍遥等模拟器）。这台虚拟机是最终被人远程看到的画面，请按本章安装 RustDesk、指向指定中继服务器、授权屏幕录制与输入控制，最后输出设备 ID 和当前密码。
>
> 注意：这里说的「设备」指虚拟机内部看到的 Android 系统，不是物理手机。adb 相关命令都是对这台虚拟机执行。

## 3.1 前置输入

从第一部分拿到：

```yaml
RELAY_SERVER_IP: <公网 IP>
RELAY_KEY:       <服务器 Key>
```

## 3.2 安装 RustDesk（选对架构）

```bash
# 先查设备架构
adb shell getprop ro.product.cpu.abilist
```

选包规则：

| 设备类型 | 架构 | 下载哪个 |
|---|---|---|
| 绝大多数真机 | `arm64-v8a` | `rustdesk-<ver>-aarch64-signed.apk` |
| x86 模拟器 | `x86_64` | `rustdesk-<ver>-x86_64-signed.apk` |
| 不确定 | — | `rustdesk-<ver>-universal-signed.apk` |

下载源：

```
https://github.com/rustdesk/rustdesk/releases
```

**装错架构的后果**：模拟器上装 arm64 包，会走 houdini 转译，启动可能直接崩溃或性能极差。

```bash
adb install -r rustdesk.apk
adb shell pm list packages | grep carriez
# 期望：package:com.carriez.flutter_hbb
```

## 3.3 指向中继服务器

打开 RustDesk → 右下角齿轮（设置）→ **ID/中继服务器**：

```
ID 服务器：   RELAY_SERVER_IP
中继服务器：  RELAY_SERVER_IP
API 服务器：  （留空）
Key：        RELAY_KEY
```

点「确认」，退回主界面。

**验证（在服务器上执行）**：

```bash
journalctl -u hbbs -n 30 --no-pager | grep update_pk
# 期望出现类似：
# INFO [src/peer.rs:102] update_pk <设备ID> [::ffff:<设备公网IP>]:<端口>
```

看到这条说明设备已注册到服务器。没看到就是 Key 或 IP 填错了。

## 3.4 授权屏幕录制（Android 14+ 要过三层）

进「共享屏幕」页，点「屏幕录制」开关，依次会弹：

**第 1 层 · App 警告**
> 「开启录屏权限将自动开启服务，允许其他设备向此设备请求建立连接」

点「确认」。

**第 2 层 · 反诈提示（仅首次）**
红色全屏「你可能被骗了！」，勾选「下次不再显示」，等倒计时结束点「同意」。

**第 3 层 · 系统 MediaProjection**
> 「要与 RustDesk 共享屏幕吗？」

下拉里选 **「共享整个屏幕」**，然后点「共享屏幕」。

**验证（这步最关键，不通过后面连上也黑屏）**：

```bash
adb shell dumpsys media_projection
# 成功：Media Projection:
#       (com.carriez.flutter_hbb, uid=10xxx): TYPE_SCREEN_CAPTURE
# 失败：Media Projection:
#       null
```

**`null` 的典型症状**：主机能连上（服务端日志显示 `got paired`），但客户端收到空流立即断开，表现为「连上就断、反复重连」。这不是网络问题，不是密码问题。

## 3.5 授权输入控制（无障碍）

让主机能点击屏幕，必须启用 RustDesk 的 InputService。

**方式 A · UI 操作**
共享屏幕页 → 「输入控制」开关 → 跳转系统无障碍设置 → 找到 RustDesk → 开启。

**方式 B · root 直接写（有 root 时更快）**

```bash
adb shell su -c 'settings put secure enabled_accessibility_services com.carriez.flutter_hbb/com.carriez.flutter_hbb.InputService'
adb shell su -c 'settings put secure accessibility_enabled 1'
```

**验证**：

```bash
adb shell dumpsys accessibility | grep "Bound services"
# 期望：Bound services:{Service[label=RustDesk Input, ..., capabilities=33, ...]}
```

**注意**：RustDesk 进程重启后，这两条 settings 会被系统清掉，需要重写。

## 3.6 授予其他权限

共享屏幕页里的开关：

| 开关 | 作用 | 建议 |
|---|---|---|
| 传输文件 | 允许主机访问设备文件 | 开 |
| 音频录制 | 传输设备声音 | 按需 |
| 允许同步剪贴板 | 双向复制粘贴 | 开 |

## 3.7 防止后台被清理

```bash
# 电池优化白名单
adb shell su -c 'dumpsys deviceidle whitelist +com.carriez.flutter_hbb'

# 验证
adb shell su -c 'dumpsys deviceidle whitelist' | grep carriez
```

真机还需在系统设置里：应用管理 → RustDesk → 省电策略 → **无限制**，并允许「后台弹出界面」「自启动」。

各厂商入口：

| 系统 | 路径 |
|---|---|
| 小米 HyperOS | 设置 → 应用设置 → 应用管理 → RustDesk → 省电策略 / 权限 → 后台弹出界面 |
| 华为 HarmonyOS | 设置 → 应用 → 应用启动管理 → RustDesk → 手动管理（全开） |
| OPPO ColorOS | 设置 → 电池 → 应用耗电管理 → RustDesk → 允许后台运行 |
| vivo OriginOS | 设置 → 电池 → 后台高耗电 → RustDesk → 允许 |

## 3.8 记录连接凭据

回到「共享屏幕」页顶部：

```
你的设备
  ID          DEVICE_ID
  一次性密码   ONE_TIME_PASSWORD
```

- **DEVICE_ID**：固定不变，存在本地配置里
- **ONE_TIME_PASSWORD**：每次重启 App 会变

## 3.9 本部分交付物

```yaml
DEVICE_ID:           <设备 ID>
ONE_TIME_PASSWORD:   <当前显示的一次性密码>
屏幕录制状态:         TYPE_SCREEN_CAPTURE
输入控制状态:         Bound services 含 RustDesk Input
```

---

# 4. 第三部分 · 控制端（真手机 / 任意装了 RustDesk 的设备）

> **给控制端 AI 的指令**：你在一台**真手机**上（或任何要用来控制那台虚拟机的设备——另一台电脑、平板都行）。请按本章安装 RustDesk、指向同一台中继服务器、连接目标虚拟机，最后验证画面与触控。
>
> 关键点：控制端和被控端可以完全不在一台机器上。只要双方都指向同一台中继服务器，任何装了 RustDesk 的设备都能连上这台虚拟机。

## 4.1 前置输入

```yaml
RELAY_SERVER_IP:     <公网 IP>
RELAY_KEY:           <服务器 Key>
DEVICE_ID:           <被控端 ID>
ONE_TIME_PASSWORD:   <被控端当前密码>
```

## 4.2 安装 RustDesk

按控制端设备类型选包：

| 控制端 | 装什么 |
|---|---|
| **Android 真手机** | `rustdesk-<ver>-aarch64-signed.apk`（绝大多数手机）或 `universal` |
| Windows 电脑 | `rustdesk-<ver>-x86_64.exe`（便携版，免安装） |
| macOS | `.dmg` |
| Linux | `.deb` / `.AppImage` |
| 另一台 Android 虚拟机 | 按该虚拟机的 ABI 选（x86_64 / arm64） |

下载源：

```
https://github.com/rustdesk/rustdesk/releases
```

**手机端安装要点**：

- 安卓包从上述 releases 页下，或用应用商店搜 RustDesk
- 装好后首次打开要授予「屏幕录制」以外的常规权限（通知、网络）——控制端**不需要**屏幕录制和投屏权限，那些是被控端才需要的
- 小米 HyperOS / 华为 HarmonyOS 等系统要把 RustDesk 加到后台白名单，否则连接过程中可能被系统掐断

## 4.3 指向同一台中继服务器

**UI 方式**：设置 → ID/中继服务器 → 填 `RELAY_SERVER_IP` 和 `RELAY_KEY`。

**改配置文件方式**（Windows 路径 `%APPDATA%\RustDesk\config\RustDesk2.toml`）：

```toml
rendezvous_server = 'RELAY_SERVER_IP:21116'
nat_type = 1
serial = 0
unlock_pin = ''

[options]
custom-rendezvous-server = 'RELAY_SERVER_IP'
relay-server = 'RELAY_SERVER_IP'
key = 'RELAY_KEY'
```

改完重启 RustDesk。

**为什么主机也要配**：RustDesk 的 ID 撮合靠同一台 hbbs。主机不指向这台服务器，就找不到被控端的 ID。

**验证（在服务器上执行）**：

```bash
journalctl -u hbbs -n 50 --no-pager | grep update_pk
# 应该看到两条记录：一条是被控端 ID，一条是主机 ID
```

## 4.4 发起连接

主界面顶部「控制远程桌面」输入框：

```
输入 DEVICE_ID → 点箭头
```

等待 3–8 秒（首次走中继稍慢）→ 弹出密码框 → 输入 `ONE_TIME_PASSWORD`。

## 4.5 验证链路

在服务器上观察中继日志：

```bash
journalctl -u hbbr -n 20 --no-pager | tail -10
# 期望看到：
# New relay request <uuid> from [::ffff:<被控端IP>]:<port>
# RelayRequest <uuid> got paired
# Both are raw
```

`got paired` 说明通道建立成功。

## 4.6 验收清单

| 编号 | 检查项 | 期望 |
|---|---|---|
| A1 | 服务器 hbbs/hbbr 运行 | `systemctl is-active` 都 active |
| A2 | 端口外网可达 | 三个 TCP 都通 |
| A3 | 被控端已注册 | `update_pk` 有设备记录 |
| A4 | 主机已注册 | `update_pk` 有主机记录 |
| A5 | 屏幕录制就绪 | `dumpsys media_projection` → `TYPE_SCREEN_CAPTURE` |
| A6 | 输入控制就绪 | `dumpsys accessibility` → `Bound services` |
| A7 | 中继配对成功 | `journalctl -u hbbr` → `got paired` |
| A8 | 画面可见 | 主机窗口显示被控端桌面 |
| A9 | 触控可用 | 主机点击 → 设备有响应 |

---

# 5. 方式 B · 单 AI 串行执行（主机走 SSH）

如果主机已经能 SSH 登录中继服务器和被控端，**一个 AI 就能在主机上跑完全程**，无需三台机器三个 AI。

## 5.1 前提

```bash
# 主机能 SSH 到服务器
ssh root@RELAY_SERVER_IP 'echo ok'

# 主机能 SSH 到被控端（模拟器场景示例）
ssh device 'echo ok'
```

**这里不展开「怎么建立 SSH 通道」**——那是另一个工程。本手册假设通道已就绪。

## 5.2 执行方式

AI 在主机上按顺序执行：

```bash
# ── 第一步：远程部署中继服务器 ──
ssh root@RELAY_SERVER_IP 'bash -s' < section2_deploy.sh
RELAY_KEY=$(ssh root@RELAY_SERVER_IP 'cat /opt/rustdesk/id_ed25519.pub')

# ── 第二步：远程配置被控端 ──
ssh device "su -c 'settings put secure ...'"     # 无障碍
# 屏幕录制需人工点三次（MediaProjection 系统弹窗无法脚本化）
ssh device 'pm install /sdcard/rustdesk.apk'

# ── 第三步：本机配置并连接 ──
# 改本机 RustDesk2.toml，填入 RELAY_SERVER_IP 和 RELAY_KEY
# 启动 RustDesk，输入 DEVICE_ID 和密码
```

## 5.3 唯一无法自动化的环节

**MediaProjection 授权**（被控端的第 3.4 节）。

这是 Android 14+ 的系统安全机制：

- 每次应用重启都要重新确认
- 弹窗由 `com.android.systemui` 渲染，无法通过 adb 跳过
- root 也绕不过（系统级签名校验）

**能自动化的部分**：

- `enabled_accessibility_services` 写入（root）
- 电池白名单
- 配置文件改写
- App 安装与启动

**所以方式 B 的流程是**：AI 跑完所有能自动化的步骤，最后提示人工在被控端屏幕上点三次（屏幕录制 → 确认 → 系统弹窗选「共享整个屏幕」）。

## 5.4 模拟器特有的两个坑

如果被控端是 MuMu 等模拟器，还有两件事：

**① 多 display 问题**

每个 app 启动会被分配到不同的 display，`input tap` 必须带 `-d <displayId>`：

```bash
adb shell dumpsys window windows | grep -A3 "carriez.*MainActivity" | grep mDisplayId
# 每次启动结果不同：mDisplayId=5 / 7 / 9 / 11 ...

adb shell input -d 9 tap 540 939     # 正确
adb shell input -d 8 tap 540 939     # 打到空处，无反应
```

**② 系统弹窗在 display 0**

MediaProjection 的授权框固定显示在 display 0，不在 app 所在的 display：

```bash
# 先确认焦点
adb shell dumpsys window | grep mCurrentFocus
# ...MediaProjectionPermissionActivity

# 显式对 display 0 点击
adb shell input -d 0 tap 793 1538
```

---

# 6. 故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| 主机连接一直转圈 | 被控端未注册到服务器 | 查被控端 Key/IP；服务器上 `grep update_pk` |
| 提示 ID 不存在 | 两端连的不是同一台服务器 | 核对两端 `custom-rendezvous-server` |
| 连上几秒就断 | UDP 21116 未放行 | 安全组补 UDP 规则 |
| 连上但黑屏 | 媒体投影未授权 | `dumpsys media_projection` 应为 `TYPE_SCREEN_CAPTURE` |
| 有画面但点不动 | 无障碍未绑定 | `dumpsys accessibility` 查 `Bound services` |
| 画面卡顿 | 中继带宽不足 | 升级服务器带宽或换更近的机房 |
| 被控端重启后连不上 | App 被杀 / 授权丢失 | 重新打开 App，重走 3.4、3.5 |
| 服务器日志有 `got paired` 但无画面 | 同「连上但黑屏」 | 同上 |
| `Failed to connect to xxx:21116` | 安全组或防火墙 | 外网 `Test-NetConnection` 验证 |

---

# 7. 安全注意

**凭据管理**

- `RELAY_KEY` 等同于「允许往你的服务器注册设备」，不要公开、不要截图外发
- 服务端私钥 `/opt/rustdesk/id_ed25519` 不要拷贝或外传
- 被控端一次性密码每次重启会变，不要改成固定弱密码

**服务器侧**

- 只开必要端口，21118/21119（Web 客户端）不用就别开
- 定期看 `journalctl -u hbbs | grep update_pk`，出现陌生 ID 立即排查
- 不要把 hbbs 暴露在无认证的 Web 面板上（它本身没有管理界面）

**被控端侧**

- 长期不用的设备不要把 RustDesk 设成开机自启
- 共享屏幕前注意屏幕内容（通知、消息会一起传过去）

**文档本身**

- 本手册所有 IP、Key、设备 ID 都是占位符，不含任何真实凭据
- 把你的实际值填进去之后，**那份填好的文档就是敏感文件**，不要外传

---

# 附：本手册的技术前提

```
中继服务器   任意 Linux x86_64，≥512 MB 内存，有公网 IP
             RustDesk Server 1.1.x（hbbs + hbbr，systemd 托管）
             开放端口 21115/tcp、21116/tcp+udp、21117/tcp
被控端       Android 8.0+（真机或模拟器）
             RustDesk Android 与设备架构匹配（arm64 / x86_64 / universal）
             需授予 MediaProjection + 无障碍
控制端       Windows / macOS / Linux
             RustDesk 桌面版
```

按本手册拆分执行，三段可以并行推进，也可以由一个 AI 串行跑完（方式 B）。
