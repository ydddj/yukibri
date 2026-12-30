# YukiBri

**YukiBri** 是面向飞牛 NAS（fnOS `trim.music`）的**零侵入、纯 Rust、全静态双架构（`linux-amd64` + `linux-arm64`）单二进制协议桥接应用**，用于将飞牛官方音乐客户端与用户自行部署的 **Yuki Core（`v0.13.4+`）** 中枢透明桥接。

> 定位红线：YukiBri 是**极薄、纯中立协议桥**，绝不内置商业音源运行时、JS 沙盒、爬虫、破解逻辑或商业平台域名；不修改飞牛音乐二进制、曲库物理文件或系统数据库；停用/卸载或执行 `yukibri-restore` 即可零停机瞬间还原官方直连。

## 核心特性

- **零侵入原子接管 & 自愈**：仅通过 Linux UDS `renameat2(RENAME_NOREPLACE)` 原子接管 `/run/trim_music.socket`；内置 `supervisor/worker` 双模守护与自动还原；冲突检测（`Foreign` 第三方桥接）fail-closed `exit=2`；内置 `yukibri-restore` 零依赖应急恢复命令。
- **纯 Yuki Core 唯一上游**：完整对接 Yuki Core `v0.13.4+` 标准 HTTP API（支持 `Authorization: Bearer <API Token>` 优先与 `POST /api/auth/login` Cookie 会话自动续期），覆盖曲库录音/艺术家/专辑/歌单、受权插件来源检索与预览流、封面与歌词，以及熔断降级。
- **飞牛本地优先（`fnos_local_first`）**：在播放 Yuki 结果前优先匹配飞牛官方音乐本地无损/Hi-Res 曲库（含副标题/繁简归一、版本词隔离、单字中文歌手保护、纯符号歌名 fail-closed 精确匹配、时长容差、加密容器拦截及 Range 防拼接路由锁定）。
- **用户隔离与数据安全**：按飞牛官方登录态验证后的 `user.guid` 隔离本地收藏与播放历史（SQLite WAL `0600`）；凭据独立存于 `0600` `secrets.json`（`flock` 原子写）；全链路脱敏日志；真实出网前执行 DNS/SSRF 防护（放行局域网/回环 Yuki Core，拦截云元数据与回环管理口）。
- **极简轻量管理页**：零外部 CDN、零 `innerHTML`、零内联 `<script>`、严格 CSP，视觉与主题系统遵循 Yuki 统一设计规范（Claude Dark 默认 + GitHub Dark / Light / System）。

## 环境变量

YukiBri 仅使用 `YUKIBRI_*` 命名空间，详见 [`.env.example`](.env.example)：

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `YUKIBRI_DATA_DIR` | 配置、凭据与 SQLite 持久化目录（`0700`） | `/var/apps/yukibri/var` |
| `YUKIBRI_STATE_DIR` | 运行时状态、锁与 `ownership.json` 目录（`0700`） | `/run/yukibri` |
| `YUKIBRI_TARGET_SOCKET` | 飞牛官方音乐入口 UDS | `/run/trim_music.socket` |
| `YUKIBRI_UPSTREAM_SOCKET` | 接管后保存的官方上游 UDS | `/run/trim_music_upstream.socket` |
| `YUKIBRI_ADMIN_TOKEN` | 本机回环调试访问管理面的可选 Bearer Token | 空 |
| `YUKIBRI_LOG` | 日志级别过滤 | `info,yukibri=info` |

## 构建与打包

```bash
# 代码质量与测试
cargo clippy --all-targets -- -D warnings
cargo test

# 管理面静态安全与回归门禁
node --check static/app.js static/theme-init.js
node tests/ui_regression.mjs

# 双架构全静态 musl .fpk 打包（产出 dist/yukibri-<ver>-{x86_64,arm64}.fpk 与 SHA256SUMS）
YUKIBRI_BUILD_UPDATE_PUBLIC_KEY_B64="<32字节Ed25519公钥Base64>" scripts/build-fpk.sh --arch all

# 验包与校验和核对
python3 scripts/verify-fpk.py dist/yukibri-0.1.11-x86_64.fpk --exec-smoke --require-update-pubkey "<32字节Ed25519公钥Base64>"
python3 scripts/verify-fpk.py dist/yukibri-0.1.11-arm64.fpk --require-update-pubkey "<32字节Ed25519公钥Base64>"
(cd dist && sha256sum -c SHA256SUMS)
```

## 应急还原

若需手动立即恢复飞牛官方音乐直连，可在 NAS 终端以 root 执行：

```bash
yukibri-restore
```

## 开源许可

本项目采用 [MIT License](LICENSE) 开源，不引入任何 GPL / AGPL 依赖。
