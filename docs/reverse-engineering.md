# 逆向任务与笔记（校园喵）

> **状态**：阶段一（软件包逆向与只读接口摸底）完成，2026-11-28。
>
> **分析对象**：校园喵微信小程序，AppID `wxf92dbebf6ee92e72`，包版本目录 `36`。
>
> **结论**：核心时间线、帖子详情、评论、话题、学校、板块、热搜均可用**匿名 GET** 读取；业务接口为明文 JSON，无签名、无时间戳/nonce、无字段加密。只有搜索、资料库、课程评价、通知等用户功能需要登录态 `Sid`。

---

## 目标对象

- **名称**：校园喵（页面标题「校园社区」）
- **分享文案**：`点击👇链接自助投稿，帮你传达到校内所有互助群~`
- **小程序短链**：`#小程序://校园喵/fOeb7FjFVjZ0Rzv`
- **AppID**：`wxf92dbebf6ee92e72`（已确认）
- **目标学校 / 校区参数**：`school_id`，由 `GET /api/v1/school` 获取；实测 15 所学校，ID 为 `1..7, 9..16`（没有 8），**不连续**
- **使用边界**：严格只读，仅分析数据读取接口；不分析/不实现发帖、评论、点赞等写接口。仓库中不保存任何个人 `token` / `openid` / `cookie` / `Sid`。

---

## 逆向交付清单

- [x] **基础信息**：AppID、主包结构、解包方式
- [x] **域名与路由**：Base URL 与只读接口路径
- [x] **鉴权与签名**：匿名可读范围、`Sid` 头、无签名
- [x] **分页与过滤**：页码分页、`size`、`school_id` / `tag_id` / `with_top`
- [x] **加解密逻辑**：仅容器 `V1MMWX` 加密；API 全明文
- [x] **字段映射**：`Post` / `Comment` / `Topic` 映射及时间、图片规则
- [x] **脱敏样本**：`docs/fixtures/` 下 11 个 JSON

---

## 1. 解包要点

### 1.1 包定位

本机为 Flatpak 版 PC 微信 4.x，包路径形如：

```text
~/.var/app/com.tencent.WeChat/.xwechat/radium/users/<user-id>/applet/packages/wxf92dbebf6ee92e72/36/__APP__.wxapkg
```

实测文件：

- 大小：`1,975,323` 字节
- SHA-256：`4bfed78ea9e9ed7c6bcc4a02c1eb25e805e1b04fbbe085e84f40aae265850689`
- 版本目录：`36`
- 无分包：解包后只有主包，`app-config.json` 中没有 `subPackages` / `subpackages`

> 不同机器上的微信用户目录会不同，但 `packages/<AppID>/<版本>/__APP__.wxapkg` 结构一致。AppID 可由目录名确认，并可用「解密后是否得到 `0xBE` 魔数」反向验证。

### 1.2 `V1MMWX` 容器解密

文件开头是 6 字节明文 ASCII `V1MMWX`（十六进制 `56 31 4d 4d 57 58`），其后才是加密数据。实测流程：

1. 取 `V1MMWX` 之后的 **1024 字节**（不是文件最前面的 1024 字节）。
2. 计算密钥：

   ```text
   key = PBKDF2-HMAC-SHA1(password = AppID,
                          salt     = "saltiest",
                          iterations = 1000,
                          dkLen    = 32)
   ```

3. 使用 `AES-256-CBC` 解密，IV 为 ASCII `the iv: 16 bytes`，不做 PKCS#7 去填充。
4. 取解密结果的前 **1023** 字节。
5. 从偏移 `6 + 1024` 开始，剩余字节逐字节与 `ord(AppID[-2])` 异或。本例 AppID 倒数第二个字符是 `7`，即异或 `0x37`（55）。
6. `前 1023 字节 + 异或后的剩余字节` 就是标准 `wxapkg`。

解出的标准包 SHA-256：

```text
498bfdc4623d85933fbe7647be4a0bb49e69b832c8ed0746e0d2e9adc464ff88
```

首字节为 `0xBE`，可据此判断 AppID / 流程是否正确。

### 1.3 标准 `wxapkg` 解包

结构（大端）：

```text
u8   magic              // 0xBE
u32  info1
u32  index_info_length
u32  body_info_length
u8   last_mark          // 0xED
u32  file_count
repeat file_count:
  u32 name_length
  u8[name_length] name
  u32 offset           // 相对文件起点
  u32 size
```

本包实测头：

```text
magic=0xBE info1=0 index_len=13122 body_len=1962180 last=0xED count=280
```

按 `offset` / `size` 直接切出 280 个文件。注意偏移是相对整个解密后文件，而不是相对数据区。

### 1.4 解包结果

- 280 个文件，26 个页面，入口页 `pages/question/index/index.html`（「本校」时间线）
- TabBar：`本校` / `消息` / `个人`
- `app-config.json`：
  - `renderer`: `webview`
  - `componentFramework`: `glass-easel`
  - 无分包
- `app-service.js`：`1,055,709` 字节，SHA-256 `47a2ed9e7418808a8df48524f65c4f3ffab42770b2303b7c7b93842bc296e201`
- 代码为编译后的模块，形式为：

  ```js
  define("<HASH>.js", function (require, module, exports, ...) { ... },
    { currentFile: 'pages/question/index/index.js' });
  ```

- 页面模块可以通过 `currentFile:'pages/.../index.js'` 定位；公共模块用随机哈希文件名。
- 关键模块（本次构建）：
  - 配置域名：`46968E326C76CF2F20F0E635FB651ED2.js`
  - 简化请求封装：`0BC0A9646C76CF2F6DA6C163A7D51ED2.js`
  - 带 loading / 错误提示的请求封装：`B1807C836C76CF2FD7E61484CBA51ED2.js`
  - 登录态 / 学校态：`3CE488F06C76CF2F5A82E0F763851ED2.js`
  - 枚举常量：`B2E4D7D56C76CF2FD482BFD2F5751ED2.js`

### 1.5 REA 分析记录

使用 REA skill 的 JavaScript 应用静态分析器对解包目录做了一次整体清点：

```bash
npx -y rea-agents@latest analyze-javascript-application <解包目录> \
  --detail summary \
  --evidence_output <证据包路径> \
  --json
```

结果摘要：

- Evidence ID：`ev_3ac921e170a8e158da4d19c9b224bd3dcb9c006480c69f016c84af1cb967bc38`
- 相关文件 267 个，解析 JavaScript 120 个，解析失败 0
- 访问 AST 节点 695,450 个，findings 1,942 条
- 覆盖率为 `partial`：语义图达到别名/节点/unknown 预算上限，属于**静态清点**而非执行

限制与说明：

- REA 把 JS/HTML 当作惰性文本解析，不执行小程序运行时。
- REA 的 `route_inventory.routes` 为空：它面向 Node/Electron 应用，无法识别微信小程序的 `Page()` / `wx.request` 路由模型。
- 因此接口结论以「解包源码静态检索 + 真实 HTTP 请求验证」为准；REA 用于确认包完整性、文件规模、无解析失败和整体图清点，不把它的空路由清单当作「没有接口」。

---

## 2. 域名与核心只读接口

### 2.1 域名

| 用途 | 地址 |
| :--- | :--- |
| 业务 API | `https://xiaoyuancat.com/api/v1` |
| Web / 协议页 | `https://xiaoyuancat.com` |
| 图片 CDN | `https://img.xiaoyuancat.com` |

代码中其余域名是腾讯云 COS SDK、微信 beacon/trace、TDesign 字体等基础设施，不是业务数据接口。

### 2.2 匿名可读接口（核心）

以下接口均已用**无 Cookie、无 `Sid`、无 Referer** 的 `curl` 实测；在有效参数下返回 HTTP 200（`/search/hot` 无记录时例外，见下方补充）。

| 能力 | Method | Path | 关键参数 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 学校列表 | `GET` | `/school` | `page`, `size` | 返回 `list`、`total`；总数 15 |
| 学校详情 | `GET` | `/school/detail` | `id` | 返回学校对象 |
| 板块 / 分区导航 | `GET` | `/plate` | `school_id` | 返回 `list`、`total`；板块是外部/站内导航入口，不是帖子分类 |
| 热搜词 | `GET` | `/search/hot` | `school_id` | 返回 `hot` 与 `school`；该校没有热搜记录时 HTTP 404 |
| 时间线 | `GET` | `/question` | `page`, `size`, `school_id`, `with_top`, `tag_id` | 核心帖子列表；`word` 搜索需要登录 |
| 帖子详情 | `GET` | `/question/detail` | `id` | 返回单个帖子对象 |
| 热帖列表 | `GET` | `/question/hot_list` | `page`, `size`, `school_id` | 只有 `list`，没有 `total` |
| 一级评论 | `GET` | `/answer` | `page`, `size`, `subject_id`, `subject_kind=1` | `subject_id` 即帖子 id；根评论 `subject_answer_id=0` |
| 子评论 | `GET` | `/answer/children` | `page`, `size`, `subject_id`, `subject_kind=1`, `subject_answer_id` | `subject_answer_id` 为根评论 id |
| 话题列表 | `GET` | `/tag` | `page`, `size`, `school_id` | 返回 `list`、`total`；`word` 搜索需要登录 |
| 话题详情 | `GET` | `/tag/detail` | `id` | 返回话题对象 |
| 用户主页 | `GET` | `/user/detail` | `id` | 返回公开用户资料与学校 |
| 广告列表 | `GET` | `/ads` | `school_id` | 可选，返回广告配置 |
| 广告位 | `GET` | `/promotion` | `school_id`, `kind` | 可选，返回微信广告 unit id |
| 认证题目 | `GET` | `/exam` | `school_id` | 可选，返回答题认证题目（写答案接口不在本项目范围） |

补充：

- `/question` 的 `school_id` 必填；缺失返回 `40201 选择学校错误`。
- 不存在的 `school_id` 返回 HTTP 404 `{"code":404,"msg":"请求的内容不存在","data":null}`，不是空列表。
- `/answer` 的 `subject_kind` 只接受 `1`；缺失或其它值返回 `400 SubjectKind must be one of [1]`。
- `/tag` 的 `school_id` 必须大于 0。
- `/search/hot` 在 `school_id=15` 时返回 404（无热搜记录），在 `school_id=1/6` 时正常返回；属于「记录不存在」而不是接口不存在。

### 2.3 需要登录态的只读接口

这些接口匿名调用返回 HTTP 401 / `code=401`，不属于 `xym-reader` 的匿名只读范围：

| 能力 | Method | Path | 备注 |
| :--- | :--- | :--- | :--- |
| 搜索帖子 | `GET` | `/question?word=...` | 登录后才允许搜索 |
| 搜索评论 | `GET` | `/answer/search` | 登录 |
| 搜索话题 | `GET` | `/tag?word=...` | 登录 |
| 搜索用户 | `GET` | `/user` | 登录；按 `id` 或 `username` |
| 用户帖子列表 | `GET` | `/user/question` | 登录；匿名返回 `40201 选择学校错误` |
| 个人资料 | `GET` | `/user/profile` | 登录 |
| 会话续期 | `GET` | `/user/session` | 需要 `Sid` |
| 通知 | `GET` | `/notice`, `/notice/count` | 登录 |
| 资料库 | `GET` | `/paper`, `/paper/kind` | 登录 |
| 课程评价 | `GET` | `/course` | 登录 |
| 内容管理 | `GET` | `/question/manage` | 登录/管理员 |
| 分身 | `GET` | `/user/mask/list`, `/user/mask/status` | 登录 |

写接口（`POST/DELETE /question`、`/answer`、`/like`、`/subscribe`、`/notice/read`、`/paper/download`、`/user/login/*` 等）不在本项目分析范围。

### 2.4 客户端页面与接口对应

| 页面 | 主要接口 |
| :--- | :--- |
| `pages/question/index/index`（本校时间线） | `/search/hot`, `/plate`, `/question` |
| `pages/question/detail/index`（帖子详情） | `/question/detail`, `/answer`, `/question/hot_list` |
| `pages/tag/detail/index`（话题详情） | `/tag/detail`, `/question?tag_id=` |
| `pages/school/list/index`（学校列表） | `/school` |
| `pages/search/detail/index`（全站搜索） | `/question?word=`, `/answer/search`, `/tag?word=`, `/user`（均需登录） |
| `pages/user/home/index`（用户主页） | `/user/detail`, `/user/question` |
| `pages/paper/*`（资料库） | `/paper`, `/paper/kind`, `/school/detail`（需登录） |
| `pages/course/*`（课程评价） | `/course`, `/school/detail`（需登录） |

---

## 3. 请求头、鉴权与签名

### 3.1 匿名访问

核心只读接口**不需要任何鉴权**：

- 不需要 `Cookie`
- 不需要 `token` / `openid`
- 不需要 `Sid`
- 不需要 `Referer`
- 不需要自定义 `User-Agent`（实测 `curl` 默认 UA 即可）

### 3.2 登录态 `Sid`

登录后客户端只增加一个请求头：

```http
Sid: <session-sid>
```

- 头名精确为 `Sid`（首字母大写）。
- 匿名时不发该头。
- 该值来自 `POST /user/login/wechat` 返回的 `data.sid`，并缓存在 `wx.getStorageSync("session_sid")`。
- `GET /user/session` 用 `Sid` 续期；HTTP 401 时客户端清空登录态。
- 该头只影响用户功能；核心时间线/详情/评论/话题/学校不依赖它。

### 3.3 签名与防重放

未发现业务 API 的签名逻辑：

- 没有 `sign` / `signature` / `x-sign` 请求头
- 没有 `timestamp` / `nonce` 参数
- 没有 `Authorization` / `Bearer`
- 没有 `x-token`

源码中的 `MD5` / `HMAC-SHA1` / `q-signature` 都属于腾讯云 COS 上传 SDK，只用于发图片/文件，和只读 API 无关。

### 3.4 会话流程（仅记录，不实现）

```text
wx.login() -> js_code
POST /user/login/wechat {js_code}
  -> data: {sid, user: {...}}
GET  /user/session   Header: Sid
  -> 刷新用户态；401 则清空
POST /user/login/wechat_phone {js_code, code, school_id}
  -> 手机号登录
```

业务错误码在客户端的分支：

- `40104` / `40106`：弹窗提示
- `40100`：账号被封禁，跳转 `/pages/user/banned/index`
- `40110`：未选择学校，跳转学校列表

---

## 4. 加解密算法

### 4.1 包容器

只有 PC 微信的 `V1MMWX` 容器加密，见 1.2。解包后的 `app-service.js`、`app-config.json` 都是明文。

### 4.2 业务 API

**全明文 JSON，无字段加密。**

- 请求：GET query 参数；POST 为 JSON body（本项目不涉及）
- 响应：UTF-8 JSON，直接可读
- 没有 Base64 包裹、没有 AES、没有自定义二进制协议
- 图片是普通 HTTPS URL，没有签名参数、没有过期时间

因此 `xym-reader` 不需要实现任何解密逻辑。

---

## 5. 分页、过滤与置顶

### 5.1 分页

- 页码从 **1** 开始。
- 支持 `size` 参数；客户端默认/显式值：
  - `/question`：默认 10；首页不传 `size`
  - `/answer`：默认 10
  - `/answer/children`：客户端传 `size=10`
  - `/school`：默认 10
  - `/tag`：客户端传 `size=20`
  - `/paper`：客户端传 `size=20`
  - `/question/hot_list`：客户端传 `size=30`
- `total` 可靠性：
  - `/tag`、`/answer`、`/school` 返回可信 `total`
  - `/question` 的 `total` 实测恒为 `0`，**不要用 total 计算页数**，应以「返回空列表」作为结束条件
  - `/question/hot_list` 没有 `total`
- 没有服务端游标（cursor）；`TimelinePage.next_cursor` 可用 `page + 1`（列表非空时）或直接置 `None`。

### 5.2 时间线过滤

```http
GET /api/v1/question?page=1&size=20&school_id=6&with_top=1
```

- `school_id`：必填
- `page` / `size`：分页
- `with_top=1`：仅第 1 页，响应可能额外包含 `top_list`；为空时该字段可能被省略
- `tag_id`：按话题过滤；响应仍是 `list`，`total` 仍为 0
- `word`：帖子搜索；**需要登录**，匿名返回 401

客户端合并逻辑（可作为实现参考）：

```text
posts = top_list + list.filter(p => !p.top)
```

客户端用 `list.filter(p => !p.top)` 去掉列表中的置顶重复项；服务端是否同时在 `list` 返回置顶帖未观察到。实测当前 15 所学校的 `top_list` 都为空，因此「置顶帖原始字段」尚未观察到；`is_pinned` 建议按「是否出现在 `top_list`」或 `top == true` 判断。

### 5.3 评论分页

```http
GET /api/v1/answer?page=1&size=20&subject_id=<post_id>&subject_kind=1
GET /api/v1/answer/children?page=1&size=10&subject_id=<post_id>&subject_kind=1&subject_answer_id=<root_answer_id>
```

- 根评论：`subject_answer_id=0`
- 子评论：`subject_answer_id=<根评论 id>`
- `/answer` 的每个根评论带：
  - `children`：少量子评论预览（可能为 `null`）
  - `total`：该根评论的子评论总数
- 展开全部子评论时调用 `/answer/children`，按 `page` / `size` 分页。
- `answer_num` 是包含子评论的总数（实测帖子 2 条评论 = 1 根 + 1 子，`answer_num=2`）。

---

## 6. 数据模型与字段映射

对照 `../../dlxy-reader/src/model.rs` 与 `../../open-campus/server/src/sync/dlxy.rs`。

### 6.1 `Post`

| 目标字段 | 原始字段 | 转换规则 |
| :--- | :--- | :--- |
| `id` | `id` | 数字转字符串 |
| `author` | `user.username` | 空则回退 `"匿名同学"` |
| `author_id` | `user_id` | `u64` |
| `author_avatar` | `user.avatar` | 可空 |
| `title` | 无 | 置 `None`；该产品帖子没有标题 |
| `topic_id` | `tags[0].id` | 多话题时取第一个；无话题为 `None` |
| `content` | `content` | 原样；保留换行 |
| `tags` | `tags[].name` | `Vec<String>`；`tags` 可能为 `null` |
| `images` | `images` | **逗号分隔字符串**，按 `,` 切分并过滤空串 |
| `created_at` | `created_at` | RFC3339，带 `+08:00` |
| `updated_at` | `updated_at` | 同上；热帖会频繁更新 |
| `is_pinned` | `top_list` 成员 / `top` | 当前未观察到置顶样本；按 `top_list` 成员判断 |
| `like_count` | `like_num` | `u64` |
| `comment_count` | `answer_num` | 包含子评论 |
| `hot` | `hot_score` | 浮点；按需四舍五入/截断为 `u64` |
| `fresh_key` | 无 | 置 `0`；本产品不使用该机制 |
| `comments` | `/answer` + `/answer/children` | 见 6.2 |

额外可用字段（不进入现有 `Post`，但建议保留）：

- `view_num`：浏览量
- `share_image`：分享图 URL
- `cover_size`：`"宽x高"`，可为空串
- `subscribe_num`：订阅数
- `review_status`：审核状态（0 常见；热帖可见 3）
- `school`：列表/热帖接口返回 `{id,name,logo}`；详情接口只返回 `school_id`，没有嵌套 `school`
- `like` / `subscribe`：匿名时是 `{id:0, subject_id:0}`；登录态下的实际 id 本次未验证

### 6.2 `Comment`

| 目标字段 | 原始字段 | 转换规则 |
| :--- | :--- | :--- |
| `id` | `id` | 数字转字符串 |
| `post_id` | `subject_id` | 数字转字符串 |
| `parent_id` | `subject_answer_id` | `0` -> `None`；否则为根评论 id 字符串 |
| `reply_to` | `to_username` | 非空则使用；否则 `None` |
| `author` | `user.username` | 空则回退 `"匿名同学"` |
| `content` | `content` | 原样 |
| `like_count` | `like_num` | `u64` |
| `images` | `images` | 逗号分隔字符串，切分 |
| `created_at` | `created_at` | RFC3339 |

额外字段：

- `child_answer_id`：实测为 `0`；如未来出现更深层回复，可作为父评论线索
- `answer_num` / `total`：子评论数
- `children`：预览数组
- `is_notice`：通知标记
- `review_status`：审核状态
- `like`：匿名时 `{id:0, subject_id:0}`

### 6.3 `Topic` / 板块 / 学校

**话题 `Tag`**（映射到 `Topic`）：

| 目标字段 | 原始字段 | 说明 |
| :--- | :--- | :--- |
| `id` | `id` | `u64` |
| `name` | `name` | 话题名 |
| `order` | 无 / `related_num` | 服务端没有显式排序字段；可用 `related_num` 或 `id` 兜底 |

额外字段：`school_id`、`user_id`、`related_num`、`check_label`、`created_at`、`updated_at`。

**板块 `Plate`**（不是帖子分类）：

- `id`、`school_id`、`icon`、`name`、`badge`、`link`、`order_num`、时间
- `link` 可能是外链（`https://...`）、站内页面（`/pages/...`）或其它小程序（`wx...::/...`）
- 帖子没有 `plate_id`，所以不要把板块当成帖子的分区外键

**学校 `School`**：

- `id`、`name`、`logo`
- `verify_switch`、`admin_wechat_qrcode`、`admin_wechat_number`、`room_qrcode`
- `paper_manual_url`、`course_manual_url`
- 时间字段

### 6.4 时间、图片与空值

**时间**：

- 所有时间是 RFC3339 / ISO 8601，例如 `2026-11-28T18:45:29+08:00`
- 统一带 `+08:00` 时区；`chrono::DateTime<Utc>` 可直接反序列化
- `updated_at` 可能因热度计算频繁变化，不适合作为内容变更的唯一依据

**图片**：

- CDN：`https://img.xiaoyuancat.com`
- 实测无 Referer 直接 GET 返回 200（`image/jpeg` 等）
- `images` 是**逗号分隔字符串**，不是 JSON 数组；可能为空串
- `share_image` 是单张分享图（通常是带文案/水印的 JPEG）
- `cover_size` 是 `"宽x高"`，可能为空串
- 未观察到签名参数或过期时间；长期可用性未做压力验证

**空值**：

- `tags` 在 `/question/hot_list` 中可能为 `null`；时间线/详情中通常是数组
- `images`、`cover_size`、`to_username` 可能是空串
- `children` 可能是 `null` 或数组
- `total` 可能是 `0`
- 详情接口没有嵌套 `school` 对象

---

## 7. 响应结构与错误码

### 7.1 统一信封

```json
{
  "code": 200,
  "msg": "ok",
  "data": {}
}
```

- 成功：HTTP 200，`code=200`，`msg` 可能是 `"ok"` 或 `"获取成功"`
- 列表：`data.list`，部分有 `data.total`
- 详情：`data` 直接是对象

### 7.2 错误

| HTTP | `code` | 场景 |
| :--- | :--- | :--- |
| 400 | `400` | 参数校验失败（如 `SubjectKind must be one of [1]`、`SchoolID must be greater than 0`） |
| 400 | `40201` | 选择学校错误（`school_id` 缺失或不匹配） |
| 401 | `401` | 未登录 / 无权限（搜索、用户帖子、资料库等） |
| 404 | `404` | 学校/帖子/热搜记录不存在 |

错误响应 `data` 为 `null`。客户端还会处理 `40104`、`40106`、`40100`、`40110` 等业务码，但只读匿名接口不需要。

---

## 8. 脱敏样本

以下文件均为**手工脱敏**的稳定结构样本，字段名、类型、空值形态与真实响应一致；内容、用户名、头像、图片域名、ID 已替换为示例值，可直接用于离线反序列化单测。

| 文件 | 覆盖内容 |
| :--- | :--- |
| [`fixtures/schools.json`](fixtures/schools.json) | `/school` 列表与 `total` |
| [`fixtures/timeline.json`](fixtures/timeline.json) | `/question` 的 `top_list` + `list`，含多图/话题 |
| [`fixtures/post-detail.json`](fixtures/post-detail.json) | `/question/detail` 单个帖子 |
| [`fixtures/answers.json`](fixtures/answers.json) | `/answer` 根评论 + `children` 预览 + `total` |
| [`fixtures/answer-children.json`](fixtures/answer-children.json) | `/answer/children` 子评论分页 |
| [`fixtures/tags.json`](fixtures/tags.json) | `/tag` 话题列表与 `total` |
| [`fixtures/tag-detail.json`](fixtures/tag-detail.json) | `/tag/detail` 话题对象 |
| [`fixtures/plates.json`](fixtures/plates.json) | `/plate` 板块导航 |
| [`fixtures/search-hot.json`](fixtures/search-hot.json) | `/search/hot` 的 `hot` + `school` |
| [`fixtures/hot-list.json`](fixtures/hot-list.json) | `/question/hot_list`，`tags:null`、`review_status:3` |
| [`fixtures/user-detail.json`](fixtures/user-detail.json) | `/user/detail` 公开用户资料 |

样本说明见 [`fixtures/README.md`](fixtures/README.md)。

---

## 9. 未决问题与边界

1. **`/user/question` 匿名不可用**：即使传入真实用户 id 和正确 `school_id`，仍返回 `40201 选择学校错误`；推测需要登录态 + 会话中的学校上下文，未继续分析。
2. **搜索全部需要登录**：`/question?word=`、`/answer/search`、`/tag?word=`、`/user` 均返回 401，因此 `xym-reader` 的匿名搜索能力应标记为不可用。
3. **`/question` 的 `total` 恒为 0**：不能用于计算页数；只能按空列表停止。
4. **置顶帖样本缺失**：当前 15 所学校的 `top_list` 都为空，`top` 字段的真实形态未观察到；实现时按 `top_list` 成员判断 `is_pinned` 最稳妥。
5. **板块不是分区**：`/plate` 是导航入口（外链、站内页、其它小程序），帖子只有 `tags`，没有 `plate_id`。
6. **审核状态语义**：时间线帖子 `review_status=0`，热帖可见 `3`；客户端枚举为 `Reviewing=1`、`ReviewBanned=2`、`ReviewPassed=3`，但服务端 0 的含义未在文档中确认。
7. **限流/风控未测**：未做高频请求、异常 UA、空 Referer 的边界测试；实现时应保留可配置延迟与退避。
8. **图片长期有效性未测**：只验证了当前可直接访问，未验证 CDN 是否会清理或限制。
9. **写接口未分析**：发帖、评论、点赞、订阅、通知已读、资料下载、登录等均不在只读库范围内。
10. **登录凭据不落库**：本项目不保存 `Sid`、`openid`、`cookie`，也不实现登录流程。

---

## 10. 复现命令

### 10.1 匿名读取

```bash
# 学校列表
curl -s 'https://xiaoyuancat.com/api/v1/school?page=1&size=20'

# 时间线（示例学校 id=1）
curl -s 'https://xiaoyuancat.com/api/v1/question?page=1&size=10&school_id=1&with_top=1'

# 帖子详情
curl -s 'https://xiaoyuancat.com/api/v1/question/detail?id=383859'

# 一级评论
curl -s 'https://xiaoyuancat.com/api/v1/answer?page=1&size=10&subject_id=383848&subject_kind=1'

# 子评论
curl -s 'https://xiaoyuancat.com/api/v1/answer/children?page=1&size=10&subject_id=383848&subject_kind=1&subject_answer_id=1067451'

# 话题
curl -s 'https://xiaoyuancat.com/api/v1/tag?page=1&size=20&school_id=1'
curl -s 'https://xiaoyuancat.com/api/v1/tag/detail?id=32265'

# 板块 / 热搜 / 热帖
curl -s 'https://xiaoyuancat.com/api/v1/plate?school_id=1'
curl -s 'https://xiaoyuancat.com/api/v1/search/hot?school_id=1'
curl -s 'https://xiaoyuancat.com/api/v1/question/hot_list?page=1&size=10&school_id=1'
```

### 10.2 解包伪代码

```python
import hashlib, struct

raw = open(wxapkg_path, "rb").read()
assert raw[:6] == b"V1MMWX"

key = hashlib.pbkdf2_hmac("sha1", appid.encode(), b"saltiest", 1000, 32)
head = aes_256_cbc_decrypt(raw[6:6+1024], key, b"the iv: 16 bytes")[:1023]
tail = bytes(b ^ ord(appid[-2]) for b in raw[6+1024:])
data = head + tail
assert data[0] == 0xBE

p = 1
info1, index_len, body_len = struct.unpack_from(">III", data, p); p += 12
assert data[p] == 0xED; p += 1
count = struct.unpack_from(">I", data, p)[0]; p += 4

for _ in range(count):
    nlen = struct.unpack_from(">I", data, p)[0]; p += 4
    name = data[p:p+nlen].decode(); p += nlen
    off, size = struct.unpack_from(">II", data, p); p += 8
    write_file(name, data[off:off+size])
```

### 10.3 REA（可选）

```bash
npx -y rea-agents@latest analyze-javascript-application <解包目录> \
  --detail summary \
  --evidence_output /tmp/xym-rea-evidence.json \
  --json
```

需要 Node.js `>=26.12.1` 或 `22.23.4+` / `24.22.1+`。REA 只做静态清点；接口结论仍以第 2 节和真实请求为准。
