<div align="center">
  <img src="docs/nb-panel-logo.png" alt="NP-Master" height="100">
  <h1>NP-Master</h1>
  <p><strong>NP 主控端 · 一键安装管理脚本</strong></p>
  <p>
    <a href="https://github.com/lima-droid/NP-Master/releases">
      <img src="https://img.shields.io/github/v/release/lima-droid/NP-Master?style=flat-square&label=Version&color=2496ed" alt="Release">
    </a>
    <a href="https://github.com/lima-droid/NP-Master">
      <img src="https://img.shields.io/github/stars/lima-droid/NP-Master?style=flat-square&label=Stars&color=ffc107" alt="Stars">
    </a>
    <a href="https://github.com/lima-droid/NP-Master/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/lima-droid/NP-Master?style=flat-square&label=License&color=success" alt="License">
    </a>
    <a href="https://github.com/lima-droid/NP-Master/actions">
      <img src="https://img.shields.io/github/actions/workflow/status/lima-droid/NP-Master/release.yml?style=flat-square&label=Build&color=ff69b4" alt="Build">
    </a>
    <a href="https://github.com/lima-droid/NP-Master">
      <img src="https://img.shields.io/github/last-commit/lima-droid/NP-Master?style=flat-square&label=Updated&color=blueviolet" alt="Last Commit">
    </a>
  </p>
</div>

---

## 📦 一键安装

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/lima-droid/NP-Master/main/scripts/np.sh) -i
```

> 仅装了 wget 的机器：先落盘再执行，`wget -qO /tmp/np.sh https://raw.githubusercontent.com/lima-droid/NP-Master/main/scripts/np.sh && bash /tmp/np.sh -i`。
> 支持 Linux / Docker 环境，包含经典版、稳定版、最新版三版本。

---

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🎯 **三版本支持** | 经典版(v1.10.3) / 稳定版(v1.16.0) / 最新版(v1.17.0) |
| 🔄 **版本切换** | `np -t` 一键切换，无需重装 |
| 🚀 **离线安装** | GitHub 离线包模式，双击安装 |
| 🐧 **全平台** | Debian / Ubuntu / CentOS / Alpine / OpenWRT / Arch |
| 🔒 **TLS 加密** | 自签 / 自定义证书 |
| 🌐 **内网穿透** | 支持内网穿透配置 |
| 🐳 **Docker 检测** | 自动识别 Docker 容器环境 |

---

## 🚀 快速使用

| 命令 | 说明 |
|------|------|
| `np` | 🎛️ 交互式菜单 |
| `np -i` | 📥 安装 |
| `np -u` | 🗑️ 卸载 |
| `np -v` | ⬆️ 升级内核 |
| `np -t` | 🔄 切换版本 |
| `np -o` | ▶️ 启动 / ⏹️ 停止服务 |
| `np -k` | 🔑 更换 API Key |
| `np -c` | 🌐 更换内网穿透 |
| `np -s` | 📊 查看 API 信息 |
| `np -p` | 🚧 端口转发规则 |
| `np -h` | ❓ 帮助 |

> `np -v` 会先从 GitHub 拉取最新内核，网络不可用时自动使用本地缓存（`/root/np`）。

---

## 📋 系统要求

- 🐧 **Linux**（发行版不限）
- 🖥️ **x86_64 / amd64**（官方目前仅发布 x86_64 内核二进制）
- 👑 **root 权限**
- 📡 **wget** 或 **curl**

---

## ⭐ Stargazers

[![Stargazers](https://img.shields.io/github/stars/lima-droid/NP-Master?style=for-the-badge&logo=github&color=gold)](https://github.com/lima-droid/NP-Master)
