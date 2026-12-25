# sniplite for Kylin / ARM64 (unofficial build)

这是基于开源项目 [MrTangLuyao/sniplite](https://github.com/MrTangLuyao/sniplite)（v1.7.6，MIT License）移植的 **Linux（银河麒麟 V10 / ARM64）非官方构建**。
本仓库只发布编译好的安装包，不包含源代码。

## 发布说明
- 安装包：`sniplite_<版本>_arm64.deb`
- 上游项目与版权归原作者所有，本项目按 MIT License 分发，许可证文本见安装包内 `/usr/share/doc/sniplite/copyright`
- 如遇问题请在本仓库的 Issues 反馈，不要向上游项目提交本移植版的问题

## 安装
```bash
sudo apt install ./sniplite_<版本>_arm64.deb
```
安装后可从开始菜单打开，登录桌面后自动启动托盘与全局快捷键。

## 卸载
```bash
sudo apt remove sniplite
```
