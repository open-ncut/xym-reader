# 使用指南

导入名 `xym_reader`。用 `SyncConfig` 配参数，`XymClient` 拉数据，公开类型都在根目录导出。

## 快速开始

```rust
use std::num::NonZeroUsize;

use xym_reader::{Error, SyncConfig, XymClient};

fn main() -> Result<(), Error> {
    let mut config = SyncConfig::default();
    config.school_id = 1;                 // 先用 fetch_schools() 查真实 id
    config.pages = NonZeroUsize::new(2).unwrap();
    config.with_comments = true;

    let client = XymClient::new(config)?;
    let page = client.fetch_timeline(None, None)?;

    for post in &page.posts {
        println!("#{} {}: {}", post.id, post.author, post.content);
    }
    Ok(())
}
```

## 常用方法

| 方法 | 作用 |
| :--- | :--- |
| `fetch()` | 按配置拉时间线，只返回帖子 |
| `fetch_timeline(start_page, since_id)` | 页码翻页 / 增量拉取 |
| `fetch_timeline_with_progress(...)` | 带进度回调的拉取 |
| `fetch_post_detail(id)` | 拉单帖详情和全部评论 |
| `fetch_post_comments(id)` | 只拉单帖全部评论 |
| `fetch_topics()` | 拉第一页话题（默认 100 条） |
| `fetch_topic_page(page, size)` | 分页拉话题 |
| `fetch_topic_detail(id)` | 拉话题详情 |
| `fetch_hot_posts()` | 拉第一页热帖（默认 30 条） |
| `fetch_hot_page(page, size)` | 分页拉热帖 |
| `fetch_schools()` | 拉全部学校 |
| `fetch_school_detail(id)` | 拉学校详情 |
| `fetch_plates()` | 拉板块 / 分区导航 |
| `fetch_search_hot()` | 拉热搜词与所属学校 |

## 常用配置（默认值）

| 字段 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `school_id` | `1` | 学校 id；不同学校内容不同 |
| `tag_id` | `None` | 只拉某个话题的帖子 |
| `pages` | `1` | 每次调用拉几页 |
| `page_size` | `20` | 时间线 / 评论每页大小 |
| `with_top` | `true` | 从第 1 页开始时请求 `with_top=1`；设置 `tag_id` 时不请求置顶 |
| `with_comments` | `false` | 拉时间线时顺带评论 |
| `all_comment_pages` | `true` | 翻完根评论和子评论 |
| `max_comment_pages` | `20` | 每帖根评论页数上限 |
| `max_child_comment_pages` | `20` | 每个根评论的子评论页数上限 |
| `skip_invalid` | `false` | 跳过坏帖/坏评论而不是整次失败 |
| `max_retries` | `2` | 超时、断连、429、5xx 重试次数 |
| `delay` | `500ms` | 请求间隔 |
| `timeout` | `15s` | 单次 HTTP 超时 |

`endpoints.api_base` 可改，默认 `https://xiaoyuancat.com/api/v1`。

## 分页与增量

时间线是**页码分页**，不是游标：

```rust
let first = client.fetch_timeline(None, None)?;
if let Some(next) = first.next_page {
    let second = client.fetch_timeline(Some(next), None)?;
}
```

增量拉取：

```rust
let page = client.fetch_timeline(None, Some(last_seen_id))?;
```

`since_id` 的语义：

- 非置顶帖 `id <= since_id` 时跳过，并停止继续翻页。
- 置顶帖即使 id 很旧也会保留。
- `next_page` 为 `None` 表示本次已到末尾或已触达 `since_id`。

## 评论

`fetch_post_detail` / `fetch_post_comments` 会：

1. 分页拉根评论；
2. 对每个 `total > children.len()` 的根评论继续拉 `/answer/children`；
3. 扁平化为 `Vec<Comment>`，按 `created_at` 升序排序；
4. `parent_id` 指向根评论 id；`reply_to` 来自 `to_username`。

`all_comment_pages = false` 时只使用 `/answer` 返回的 `children` 预览。

## 字段说明

- `images` 已从逗号分隔字符串拆成 `Vec<String>`。
- `created_at` / `updated_at` 是 UTC 的 `DateTime<Utc>`，服务端原始时区为 `+08:00`。
- `hot` 是 `hot_score` 四舍五入后的整数。
- `title` 恒为 `None`；校园喵帖子没有标题。
- `topic_id` 取第一个话题 id，`tags` 保留全部话题名。
- `fresh_key` 恒为 `0`，仅为兼容 `dlxy-reader` 的模型。
- `school_id`、`view_count`、`share_image`、`cover_size`、`review_status` 保留原始信息。

## 错误与重试

- `Error::is_retryable()` 对超时、连接失败、429、5xx 返回 `true`。
- 401、404、参数错误和 JSON 解析错误不重试。
- HTTP 401/404 如果响应体是标准 JSON，会映射成 `Error::Api`，保留服务端 `code` / `msg`。

## 异步项目注意

底层是阻塞请求，在 Tokio 中请用 `tokio::task::spawn_blocking` 包一层。
