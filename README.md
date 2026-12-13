# 自建 RustDesk 中继 · 手机远程控屏

用自己的服务器做 RustDesk 中继，把「手机/电脑（控制端）」和「电脑里的 Android 虚拟机/被控设备（被控端）」接起来，免费远程控屏。

主机通过 SSH 连服务器和被控端，整套流程可以在主机上交给 AI 跑完，摆不平的只有被控端那一次系统投屏授权，必须有人上手点三下。

```
手机 / 电脑（控制端） ── 中继服务器 ── 电脑里的 Android 虚拟机 / 被控设备（被控端）
```

## 仓库内容

| 文件 | 用途 |
| --- | --- |
| `RustDesk-1.5.5-arm64.apk` | 控制端手机安装的 RustDesk 安装包（官方 1.5.5 aarch64 构建，29 MB）。仓库根目录一份，[Releases v1.5.5](https://github.com/chiller-slacker/rustdesk-selfhost-remote-screen/releases/tag/v1.5.5) 里也挂了一份 |
| `手机远程控屏-自建中继服务器-AI复现指南.md` | 给 AI 执行的手册，分服务器 / 被控端 / 控制端三段，IP、Key、设备 ID 全是占位符 |
| `使用说明.txt` | 给人看的整体流程和排查顺序，纯文本，手机上也能直接看 |
| `LICENSE` | 本仓库文档的授权（MIT） |

## 三步走完

1. **服务器**：一台有公网 IP 的 Linux，跑 `hbbs` + `hbbr`，放行 `21115/tcp`、`21116/tcp`、`21116/udp`、`21117/tcp`，记下公网 IP 和 `id_ed25519.pub` 里的 Key。
2. **被控端**：装 RustDesk（模拟器用 x86_64 包，真机用 arm64 包），设置里填服务器 IP 与 Key，开屏幕录制（系统弹窗选「共享整个屏幕」）和输入控制（无障碍）。记下设备 ID 和一次性密码。
3. **控制端**：装本仓库的 apk，同样填服务器 IP 与 Key，首页输入被控端 ID，弹窗填密码，连上。

控制端只填服务器信息，不需要屏幕录制和无障碍授权，那些是被控端的事。

## 连不上先看这几条

| 现象 | 优先检查 |
| --- | --- |
| 一直转圈 | 两端是否指向同一台服务器；`journalctl -u hbbs \| grep update_pk` 有没有注册记录 |
| 提示 ID 不存在 | 两端「ID 服务器」填得是否一致 |
| 连上几秒自动断 | 安全组里的 `UDP 21116` 是否放行 |
| 连上但黑屏 | 被控端投屏授权是否生效，`dumpsys media_projection` 应为 `TYPE_SCREEN_CAPTURE` |
| 有画面点不动 | 被控端无障碍未绑定，`dumpsys accessibility` 查 `Bound services` |

完整排查表和命令都在 AI 指南与 `使用说明.txt` 里。

## 安全提醒

- 服务器 Key 等同于「允许设备注册到这台服务器」，不要公开、不要截图外发。
- 服务端私钥 `/opt/rustdesk/id_ed25519` 不要外传。
- 一次性密码每次重启 App 会变，不要为了省事改成固定弱密码。
- 共享屏幕时，被控端的通知和消息会一起传过去。

## 授权

仓库内的文档与说明文字以 MIT 协议发布，见 `LICENSE`。

`RustDesk-1.5.5-arm64.apk` 是 RustDesk 官方发布的安装包，版权归 [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) 所有，遵循 AGPL-3.0，此处仅作分发。需要其他架构或更新版本，请直接到官方 releases 下载。
