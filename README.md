# Codex 本机模型接入套件（MiniMax / WorkBuddy）

把本机已登录的 MiniMax 和 WorkBuddy 模型接进 Codex++ 与 Codex，供另一台 Mac 一键安装使用。

## 包含的压缩包

| 文件 | 作用 | 前置条件 |
| --- | --- | --- |
| `minimax-codex-kit.zip` | 把本机 MiniMax 登录里的 `MiniMax-M4`、`MiniMax-M3.1-Flash`、`DeepSeek-Flash` 接入 Codex++ 聚合菜单 | Node.js、python3、Codex++、MiniMax Code 已安装并登录 |
| `workbuddy-codex-kit.zip` | 把 WorkBuddy 的 21 个模型接入 Codex++ 聚合菜单，并添加 `workbuddy` MCP 工具；服务后台无窗口运行，不需要打开 WorkBuddy App | Node.js、python3、Codex++、Codex、WorkBuddy 桌面版已安装并登录过一次 |

两个包都不包含任何账号密码、令牌或登录文件，只包含安装脚本和说明，**请在需要使用的 Mac 上运行安装**。

## 安装

### MiniMax

```bash
unzip minimax-codex-kit.zip
cd minimax-codex-kit
python3 install.py
```

装完重启 Codex App，模型菜单里就能看到 MiniMax 相关模型。后台代理会自动续期登录：MiniMax Code 打开时走它的官方登录租约，没打开时自动刷新并写回登录文件，遇到 401 自动换票重试一次，开机后无需手动重置。卸载用 `python3 uninstall.py`。

### WorkBuddy

```bash
unzip workbuddy-codex-kit.zip
cd workbuddy-codex-kit
python3 install.py
```

装完重启 Codex App，模型菜单里就能看到 21 个 `workbuddy-*` 模型，并在 Codex 里多出 `workbuddy` 工具。WorkBuddy 只需安装并登录过一次，平时不用一直开着 WorkBuddy App；后台无窗口服务会自动检测登录、备份有效登录状态，意外掉线时自动回滚最近一次有效登录并重启。卸载用 `python3 uninstall.py`。

## 文件校验（SHA-256）

```text
55a14eae3f7254b944d088b797162844578c654cd0b1ad1876c336f2d58d9da9  minimax-codex-kit.zip
05b51d3fdf6106d2cc92b4bca10a78270c4cad91b1307cf3ffac38c61b33e0d4  workbuddy-codex-kit.zip
```
