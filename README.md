# YukiBri

**YukiBri** 是面向飞牛 fnOS（`trim.music`）的纯中立本地音乐协议桥接器，用于将本地 [Yuki](https://github.com/ydddj/yuki) 音乐库无缝接入飞牛音乐客户端。

> 本仓库为公开分发仓库，仅包含发版制品清单、Ed25519 签名与校验和，不包含私有源码。

## 安装与自动更新

- 最新正式版 **`.fpk`** 制品（`x86_64` / `arm64`）请前往 [GitHub Releases](https://github.com/ydddj/yukibri/releases/latest) 下载并通过飞牛应用中心「手动安装」。
- 自 `v0.1.5` 起，YukiBri 内置 Ed25519 + SHA-256 双重验签自动更新能力，管理台可直接检查并原位无损升级。
- 校验清单：`update.json`、`update.json.sig` 与 `SHA256SUMS` 随每个正式版本同步发布。
