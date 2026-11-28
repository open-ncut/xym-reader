# xym-reader

读取「校园喵」校园墙小程序帖子的 Rust 只读库，仿照 [`../dlxy-reader`](../dlxy-reader) 构建，并计划接入 [`../open-campus`](../open-campus)。

## 目标信息

- **目标小程序**：校园喵
- **小程序短链**：`#小程序://校园喵/fOeb7FjFVjZ0Rzv`
- **AppID**：`wxf92dbebf6ee92e72`（已确认）
- **API**：`https://xiaoyuancat.com/api/v1`
- **鉴权**：核心只读接口支持匿名访问；搜索/资料库/通知等用户功能需要 `Sid` 登录态
- **使用边界**：仅做只读数据拉取（时间线、帖子详情、评论、话题/分区等），不做发帖、点赞、评论等写操作；不提交任何个人 `token` / `openid` / `cookie`。

## 当前阶段

1. **阶段一（已完成，2026-11-28）**：小程序软件包逆向与接口摸底，详见 [docs/reverse-engineering.md](docs/reverse-engineering.md)；脱敏样本见 [docs/fixtures/](docs/fixtures/)。
2. **阶段二（已完成，2026-11-28）**：Rust 只读库，包含 `model.rs` / `error.rs` / `client.rs`、TUI 示例和离线测试。使用说明见 [docs/api.md](docs/api.md)，实现说明见 [docs/how-it-works.md](docs/how-it-works.md)。
3. **阶段三（已完成，2026-11-28）**：接入 `open-campus/server`（`open-campus/server/src/sync/xym.rs`），使用 `source = 'xym'` 做命名空间隔离，并新增 `/admin/sync/xym`、`/admin/sync/xym/status`、`/xrpc/app.bsky.feed.getFeed?.../xym`。

## 快速开始

```rust
use xym_reader::{SyncConfig, XymClient};

let mut config = SyncConfig::default();
config.school_id = 1;
config.with_comments = true;

let client = XymClient::new(config).unwrap();
let page = client.fetch_timeline(None, None).unwrap();
for post in page.posts {
    println!("#{} {}", post.id, post.content);
}
```

## 示例

```bash
# 时间线
cargo run --example fetch -- --school-id 1 --pages 1

# 单帖详情 + 评论
cargo run --example detail -- --post-id 383848 --school-id 1

# 学校 / 话题 / 板块 / 热帖 / 热搜
cargo run --example meta -- 1

# TUI
just demo --school-id 1 --pages 2 --with-comments
```

## 参考实现

- 同构参考库：[`../dlxy-reader`](../dlxy-reader)
- 逆向记录范本：[`../dlxy-reader/docs/reverse-engineering.md`](../dlxy-reader/docs/reverse-engineering.md)
- 上游同步接入范本：[`../open-campus/server/src/sync/dlxy.rs`](../open-campus/server/src/sync/dlxy.rs)
