# 账号系统 PRD（Product Requirements Document）

## 文档信息

- **文档版本**：v1.3.0
- **创建日期**：2026-01-29
- **最后更新**：2026-02-15
- **优先级**：低优先级（不影响核心行情查询与 AI 分析功能上线）
- **目标版本**：V1.0

---

## 项目背景与目标

### 背景

当前系统提供金融行情查询和 AI 智能分析服务，但缺乏用户身份识别与个性化能力。引入账号系统旨在：

1. **实现用户身份管理**：为每个用户提供唯一身份标识，支持个性化服务
2. **配额与权限控制**：基于用户订阅等级，控制 AI 分析调用频率与功能权限
3. **个性化数据管理**：支持用户保存自选列表、查询历史等个人数据
4. **商业化基础**：为后续付费订阅、会员体系等商业化功能提供基础

### 目标

- 所有业务接口（行情查询、AI 分析）需要用户登录后才能访问
- 基于用户订阅等级（free / pro / vip）提供差异化服务
- 实现 AI 调用配额管理，防止滥用
- 支持用户自选列表管理
- 为未来扩展（如查询历史、个性化推荐）预留接口

---

## 整体设计流程图

```mermaid
flowchart TB
    A["移动端 App"] --> B["登录/注册"]
    
    B --> B1["邮箱注册/登录"]
    B --> B2["第三方登录<br/>Facebook/Apple/Google"]
    
    B1 --> B1a["发送验证码邮件"]
    B1a --> B1b["输入验证码"]
    B1b --> B1c{"验证码正确?"}
    B1c -->|否| B1d["错误次数+1"]
    B1d --> B1e{"错误5次?"}
    B1e -->|是| B1f["锁定30分钟"]
    B1e -->|否| B1a
    B1c -->|是| B1g{"账号是否存在?"}
    B1g -->|否| B1h["自动注册"]
    B1g -->|是| C
    B1h --> C
    
    B2 --> B2a["获取第三方 Token"]
    B2a --> B2b["验证第三方 Token"]
    B2b --> B2c{"账号是否存在?"}
    B2c -->|否| B2d["自动注册"]
    B2c -->|是| B2e["直接登录"]
    B2d --> C
    B2e --> C
    
    C["获取 Token (JWT)"]
    C --> D["携带 Token 访问业务接口"]
    
    D --> E["行情查询接口<br/>/api/v1/quotes"]
    D --> F["AI 分析接口<br/>/api/v1/ai/analyze"]
    
    E --> G["认证中间件<br/>验证 Token"]
    F --> G
    
    G --> H{"Token 有效?"}
    H -->|否| I["返回 401 Unauthorized"]
    H -->|是| J{"接口类型"}
    
    J -->|行情查询| K["检查频率限制<br/>（基于用户等级）"]
    J -->|AI 分析| L["检查配额与订阅状态"]
    
    K --> M["执行业务逻辑"]
    L --> N{"配额充足?"}
    N -->|否| O["返回配额不足错误"]
    N -->|是| P["扣减配额"]
    P --> M
    
    M --> Q["返回结果"]
    
    style B fill:#e1f5ff
    style B2 fill:#e1f5ff
    style G fill:#fff4e1
    style L fill:#ffe1f5
```

---

## 业务需求

### 1. 用户注册与登录

#### 1.1 用户注册

- **功能描述**  
  新用户通过邮箱或第三方账号完成注册，系统验证后创建账户。

- **注册方式**
  - **邮箱注册**（主要方式）
    - **验证码注册流程**：
      1. 用户输入邮箱地址，调用 `POST /api/v1/auth/send-verification-code` 发送验证码邮件
      2. 用户输入收到的 6 位数字验证码
      3. 用户调用 `POST /api/v1/auth/register`，提供邮箱和验证码完成注册
    - 无需设置密码，后续通过验证码登录
  - **第三方账号注册**（推荐）
    - 支持 Facebook、Apple、Google 账号注册
    - 用户授权后，系统获取第三方账号信息并创建账户
    - 无需设置密码，后续通过第三方账号登录

- **业务规则**
  - 邮箱必须唯一，已注册用户不能重复注册
  - 第三方账号 ID 必须唯一（同一第三方平台）
  - 同一邮箱可以绑定多个第三方账号（如同时绑定 Google 和 Apple）
  - 验证码有效期：5 分钟
  - 验证码格式：6 位数字
  - 同一邮箱 60 秒内只能发送一次验证码
  - 每日发送上限：同一邮箱最多 10 次
  - 邮箱注册时，验证码验证成功后自动设置 `email_verified = true`
  - 第三方登录时，如果第三方平台已验证邮箱，则自动设置 `email_verified = true`
  - 注册成功后自动创建默认账户信息：
    - `plan`: `"free"`（免费套餐）
    - `subscription.status`: `"trial"`（试用状态，7 天试用期）
    - `ai_free_quota.total_free_calls`: 100（每月免费 100 次 AI 调用）
    - `watchlist.symbols`: `[]`（空自选列表）

- **输入内容**
  - 邮箱注册：
    ```json
    {
      "method": "email",
      "email": "user@example.com",
      "verification_code": "123456"
    }
    ```
  - 第三方账号注册（Facebook）：
    ```json
    {
      "method": "facebook",
      "access_token": "facebook_access_token"
    }
    ```
    **注意**：服务端通过 `access_token` 调用 Facebook Graph API 获取用户信息（包括 `user_id`），客户端无需传递 `user_id`
  - 第三方账号注册（Apple）：
    ```json
    {
      "method": "apple",
      "identity_token": "apple_identity_token",
      "authorization_code": "apple_authorization_code"
    }
    ```
  - 第三方账号注册（Google）：
    ```json
    {
      "method": "google",
      "id_token": "google_id_token",
      "access_token": "google_access_token"
    }
    ```

- **输出内容**
  ```json
  {
    "data": {
      "user_id": "usr_abc123",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "refresh_token_string",
      "expires_at": "2026-01-30T10:00:00Z",
      "is_new_user": true  // 是否为新注册用户
    },
    "error": null
  }
  ```

#### 1.2 用户登录

- **功能描述**  
  已注册用户通过邮箱验证码或第三方账号登录。

- **登录方式**
  - **验证码登录**（主要方式）
    - 邮箱 + 验证码
  - **第三方账号登录**（推荐）
    - Facebook 登录
    - Apple 登录
    - Google 登录

- **业务规则**
  - 验证码登录流程：
    1. 用户输入邮箱地址，调用 `POST /api/v1/auth/send-verification-code` 发送验证码邮件
    2. 用户输入收到的 6 位数字验证码
    3. 用户调用 `POST /api/v1/auth/login`，提供邮箱和验证码完成登录
  - 验证码错误 5 次后，账户锁定 30 分钟（防止暴力破解）
  - Token 有效期：7 天（可配置）
  - 支持 Token 刷新机制（通过 refresh_token）
  - 第三方登录时，如果账号不存在则自动注册（静默注册）

- **输入内容**
  - 验证码登录：
    ```json
    {
      "method": "email",
      "email": "user@example.com",
      "verification_code": "123456"
    }
    ```
  - 第三方账号登录（Facebook）：
    ```json
    {
      "method": "facebook",
      "access_token": "facebook_access_token"
    }
    ```
  - 第三方账号登录（Apple）：
    ```json
    {
      "method": "apple",
      "identity_token": "apple_identity_token",
      "authorization_code": "apple_authorization_code"
    }
    ```
  - 第三方账号登录（Google）：
    ```json
    {
      "method": "google",
      "id_token": "google_id_token"
    }
    ```

- **输出内容**
  ```json
  {
    "data": {
      "user_id": "usr_abc123",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "refresh_token_string",
      "expires_at": "2026-01-30T10:00:00Z",
      "is_new_user": false  // 登录时通常为 false
    },
    "error": null
  }
  ```

#### 1.3 发送验证码（邮箱注册/登录）

- **功能描述**  
  为邮箱注册或登录流程发送验证码邮件。

- **接口设计**
  - `POST /api/v1/auth/send-verification-code`
  - 请求体：
    ```json
    {
      "email": "user@example.com",
      "purpose": "register"  // 或 "login"
    }
    ```

- **响应内容**
  ```json
  {
    "data": {
      "sent": true,
      "expires_in": 300  // 验证码有效期（秒，5分钟）
    },
    "error": null
  }
  ```

- **业务规则**
  - 验证码格式：6 位数字（如：123456）
  - 验证码有效期：5 分钟
  - 同一邮箱 60 秒内只能发送一次
  - 每日发送上限：同一邮箱最多 10 次
  - 验证码存储在 Redis 中，键格式：`verification_code:{email}:{purpose}`，过期时间 5 分钟
  - 验证码验证成功后立即删除，防止重复使用
  - 邮件内容包含验证码和有效期提示

#### 1.4 第三方登录详细说明

- **Facebook 登录**
  - 客户端通过 Facebook SDK 获取 `access_token`
  - 服务端调用 Facebook Graph API 验证 token 并获取用户信息
  - 验证接口：`GET https://graph.facebook.com/me?access_token={access_token}`
  - 返回信息包括：`id`、`email`、`name`、`picture` 等
  - 如果用户不存在，使用 Facebook 返回的信息创建新账户
  - 如果用户已存在（通过 `provider_user_id` 匹配），直接登录

- **Apple 登录**
  - 客户端通过 Apple Sign In SDK 获取 `identity_token` 和 `authorization_code`
  - 服务端验证 `identity_token`（JWT 格式）的签名和有效性
  - 从 `identity_token` 中提取用户信息：`sub`（用户ID）、`email` 等
  - 注意：Apple 可能返回隐藏邮箱（如 `xxxxx@privaterelay.appleid.com`）
  - 如果用户不存在，创建新账户（邮箱可能为空或为隐藏邮箱）
  - 如果用户已存在，直接登录

- **Google 登录**
  - 客户端通过 Google Sign-In SDK 获取 `id_token`
  - 服务端验证 `id_token`（JWT 格式）的签名和有效性
  - 从 `id_token` 中提取用户信息：`sub`（用户ID）、`email`、`name`、`picture` 等
  - 验证接口：`GET https://oauth2.googleapis.com/tokeninfo?id_token={id_token}`
  - 如果用户不存在，使用 Google 返回的信息创建新账户
  - 如果用户已存在（通过 `provider_user_id` 匹配），直接登录

- **业务规则**
  - 第三方登录时，如果账号不存在则自动注册（静默注册）
  - 同一第三方平台的同一用户 ID 只能绑定一个账户
  - 同一邮箱可以绑定多个第三方账号（如同时绑定 Google 和 Apple）
  - 第三方账号的 access_token 需要加密存储
  - Token 验证失败时返回错误，不允许登录

#### 1.5 第三方账号绑定（待定）

- **功能描述**  
  已注册用户可以将第三方账号绑定到现有账户，实现多账号登录。

- **状态**：待定，V1 版本暂不实现

---

### 1.6 短信登录（待定）

- **功能描述**  
  通过手机号 + 短信验证码进行注册和登录。

- **状态**：待定，V1 版本暂不实现

- **待实现功能**
  - 手机号注册
    - 输入手机号
    - 发送短信验证码
    - 验证码校验通过后完成注册
    - 设置密码（可选）
  - 短信验证码登录
    - 手机号 + 短信验证码
  - 发送短信验证码接口
    - `POST /api/v1/auth/send-sms-code`
    - 频率限制：同一手机号 60 秒内只能发送一次
    - 验证码有效期：5 分钟
    - 每日发送上限：同一手机号最多 10 次

---

### 2. 账户信息管理

#### 2.1 获取当前账户信息

- **功能描述**  
  用户获取自己的账户详细信息，包括订阅状态、配额、自选列表等。

- **接口设计**
  - `GET /api/v1/account/me`
  - 需要认证：是（Header 中携带 `Authorization: Bearer <token>`）

- **输出内容**
  ```json
  {
    "data": {
      "user_id": "usr_abc123",
      "nickname": "张三",
      "avatar_url": "https://example.com/avatar.jpg",
      "phone": "+86-138****8000",  // 脱敏显示
      "email": "u***@example.com",  // 脱敏显示
      "email_verified": true,  // 邮箱是否已验证
      "created_at": "2026-01-20T10:00:00Z",
      "plan": "free",  // free / pro / vip
      "subscription": {
        "status": "active",  // active / expired / trial / cancelled
        "plan": "pro",
        "started_at": "2026-01-15T10:00:00Z",
        "expires_at": "2026-02-15T10:00:00Z",
        "auto_renew": true
      },
      "ai_free_quota": {
        "total_free_calls": 100,
        "used_free_calls": 45,
        "remaining_calls": 55,
        "reset_at": "2026-02-01T00:00:00Z",
        "period": "monthly"  // monthly / daily
      },
      "ai_pro_quota": {
        "total_pro_calls": 1000,  // pro 套餐额外配额
        "used_pro_calls": 120,
        "remaining_calls": 880,
        "reset_at": "2026-02-01T00:00:00Z"
      },
      "watchlist": {
        "symbols": ["AAPL", "600519.SS", "BTCUSDT"],
        "updated_at": "2026-01-28T15:30:00Z"
      },
      "settings": {
        "language": "zh-CN",
        "timezone": "Asia/Shanghai",
        "notifications_enabled": true
      },
      "oauth_accounts": [  // 绑定的第三方账号列表
        {
          "provider": "google",
          "email": "user@gmail.com",
          "connected_at": "2026-01-20T10:00:00Z"
        },
        {
          "provider": "apple",
          "email": null,  // Apple 可能隐藏邮箱
          "connected_at": "2026-01-25T10:00:00Z"
        }
      ]
    },
    "error": null
  }
  ```

#### 2.2 更新账户信息

- **功能描述**  
  用户更新昵称、头像等个人信息。

- **接口设计**
  - `PATCH /api/v1/account/me`
  - 需要认证：是

- **输入内容**
  ```json
  {
    "nickname": "新昵称",
    "avatar_url": "https://example.com/new_avatar.jpg"
  }
  ```

- **业务规则**
  - 昵称长度限制：2-20 个字符
  - 头像 URL 需要验证有效性（可选）

---

### 3. 订阅与套餐管理

#### 3.1 套餐类型

- **免费套餐（free）**
  - AI 免费配额：每月 100 次
  - 行情查询：无限制（但有频率限制，如每分钟 60 次）
  - 自选列表：最多 20 个标的
  - 功能限制：不支持推荐模式的高级知识库

- **专业套餐（pro）**
  - AI 免费配额：每月 100 次（基础）
  - AI 专业配额：每月 1000 次（额外）
  - 行情查询：无限制（频率限制放宽，如每分钟 200 次）
  - 自选列表：最多 100 个标的
  - 功能：支持所有知识库类型

- **VIP 套餐（vip）**
  - AI 免费配额：每月 100 次（基础）
  - AI 专业配额：每月 10000 次（额外）
  - 行情查询：无限制（频率限制进一步放宽）
  - 自选列表：无限制
  - 功能：支持所有知识库类型 + 优先响应

#### 3.2 订阅状态管理

- **试用状态（trial）**
  - 新用户注册后自动获得 7 天试用期
  - 试用期内享受 pro 套餐功能
  - 试用期结束后自动降级为 free 套餐

- **激活状态（active）**
  - 用户已付费订阅
  - 在订阅有效期内享受对应套餐功能

- **过期状态（expired）**
  - 订阅已过期
  - 自动降级为 free 套餐功能
  - 可续费恢复

- **取消状态（cancelled）**
  - 用户主动取消订阅
  - 当前计费周期结束后降级为 free 套餐

---

### 4. 配额管理

#### 4.1 AI 调用配额

- **配额类型**
  - **免费配额（ai_free_quota）**：所有用户都有，每月重置
  - **专业配额（ai_pro_quota）**：pro / vip 套餐用户才有，每月重置

- **配额消耗规则**
  - 每次调用 `/api/v1/ai/analyze` 接口消耗 1 次配额
  - 优先消耗免费配额，免费配额用完后消耗专业配额
  - 如果所有配额都用完，返回错误提示用户升级或等待重置

- **配额检查流程**
  1. 用户调用 AI 分析接口
  2. 认证中间件验证 Token，获取 `user_id`
  3. **并发控制**：使用数据库事务 + 行锁（`SELECT FOR UPDATE`）或 Redis 原子操作（`INCR/DECR`）防止并发请求导致配额超扣
  4. 查询用户当前配额状态（加锁）
  5. 检查是否有可用配额（免费 + 专业）
  6. 如果有配额，扣减并继续处理请求（在事务内完成）
  7. 如果无配额，返回错误：
     ```json
     {
       "data": null,
       "error": {
         "code": "QUOTA_EXCEEDED",
         "message": "AI 调用配额已用完，请升级套餐或等待配额重置",
         "details": {
           "reset_at": "2026-02-01T00:00:00Z",
           "upgrade_url": "https://app.example.com/upgrade"
         }
       }
     }
     ```

#### 4.2 配额重置机制

- **重置策略**：统一重置（每月 1 日 00:00:00 UTC）
  - 所有用户的配额在同一时间重置，便于管理和监控
  - 实现简单，避免按用户注册日期计算的复杂性
  - 用户体验统一，所有用户在同一天获得新配额

- **重置周期**
  - 免费配额：每月 1 日 00:00:00 UTC 重置
  - 专业配额：每月 1 日 00:00:00 UTC 重置

- **重置任务**
  - 通过定时任务（cron job）在每月 1 日 00:00:00 UTC 执行
  - 重置所有用户的 `used_free_calls` 和 `used_pro_calls` 为 0
  - 更新 `reset_at` 为下个月的重置时间
  - 支持批量重置，避免单点压力（分批处理，每批处理 1000 个用户）

---

### 5. 自选列表管理

#### 5.1 获取自选列表

- **接口设计**
  - `GET /api/v1/account/watchlist`
  - 需要认证：是

- **输出内容**
  ```json
  {
    "data": {
      "symbols": ["AAPL", "600519.SS", "BTCUSDT"],
      "updated_at": "2026-01-28T15:30:00Z"
    },
    "error": null
  }
  ```

#### 5.2 更新自选列表

- **接口设计**
  - `PUT /api/v1/account/watchlist`
  - 需要认证：是

- **输入内容**
  ```json
  {
    "symbols": ["AAPL", "MSFT", "600519.SS", "BTCUSDT"]
  }
  ```

- **输出内容**（与获取接口格式一致）
  ```json
  {
    "data": {
      "symbols": ["AAPL", "MSFT", "600519.SS", "BTCUSDT"],
      "updated_at": "2026-01-28T15:30:00Z"
    },
    "error": null
  }
  ```

- **业务规则**
  - 免费套餐：最多 20 个标的
  - 专业套餐：最多 100 个标的
  - VIP 套餐：无限制
  - 标的数量超过限制时返回错误
  - 需要验证标的代码有效性（可选，可调用 `finance-support` 验证）

#### 5.3 添加单个标的

- **接口设计**
  - `POST /api/v1/account/watchlist/symbols`
  - 需要认证：是

- **输入内容**
  ```json
  {
    "symbol": "AAPL"
  }
  ```

- **输出内容**（与获取接口格式一致）
  ```json
  {
    "data": {
      "symbols": ["AAPL", "600519.SS", "BTCUSDT"],
      "updated_at": "2026-01-28T15:30:00Z"
    },
    "error": null
  }
  ```

- **业务规则**
  - 如果标的已存在，返回成功（幂等）
  - 如果超过数量限制，返回错误

#### 5.4 删除单个标的

- **接口设计**
  - `DELETE /api/v1/account/watchlist/symbols/{symbol}`
  - 需要认证：是

- **输出内容**（与获取接口格式一致）
  ```json
  {
    "data": {
      "symbols": ["600519.SS", "BTCUSDT"],
      "updated_at": "2026-01-28T15:30:00Z"
    },
    "error": null
  }
  ```

- **业务规则**
  - 如果标的不存在，返回成功（幂等）

---

### 6. Token 管理与刷新

#### 6.1 Token 结构（JWT）

- **Payload 示例**
  ```json
  {
    "user_id": "usr_abc123",
    "plan": "pro",
    "iat": 1706529600,
    "exp": 1707134400,
    "type": "access"
  }
  ```

- **Token 有效期**
  - Access Token：7 天
  - Refresh Token：30 天

#### 6.2 Token 刷新

- **接口设计**
  - `POST /api/v1/auth/refresh`
  - 请求体：
    ```json
    {
      "refresh_token": "refresh_token_string"
    }
    ```

- **输出内容**
  ```json
  {
    "data": {
      "token": "new_access_token",
      "refresh_token": "new_refresh_token",
      "expires_at": "2026-02-05T10:00:00Z"
    },
    "error": null
  }
  ```

- **业务规则**
  - **滚动刷新机制**：刷新时返回新的 `access_token` 和新的 `refresh_token`
  - Refresh Token 只能使用一次，刷新后旧的 `refresh_token` 立即失效
  - 新的 `refresh_token` 有效期从刷新时重新计算（30 天）
  - 如果 Refresh Token 已过期或已被使用，需要重新登录
  - 刷新成功后，旧的 `access_token` 仍然有效直到其自然过期（避免用户正在进行的请求中断）

#### 6.3 登出

- **接口设计**
  - `POST /api/v1/auth/logout`
  - 需要认证：是

- **业务规则**
  - 将当前 Token 加入黑名单（可选，如果使用 JWT 黑名单机制）
  - 或标记 Refresh Token 为已使用（使其失效）

---

## API 设计（详细版）

### 认证相关接口

#### 1. 用户注册

- **URL**：`POST /api/v1/auth/register`
- **请求体**（邮箱注册）：
  ```json
  {
    "method": "email",
    "email": "user@example.com",
    "verification_code": "123456"  // 6位数字验证码
  }
  ```
- **请求体**（Facebook 注册）：
  ```json
  {
    "method": "facebook",
    "access_token": "facebook_access_token"
  }
  ```
  **注意**：服务端通过 `access_token` 调用 Facebook Graph API 获取用户信息，客户端无需传递 `user_id`
- **请求体**（Apple 注册）：
  ```json
  {
    "method": "apple",
    "identity_token": "apple_identity_token",
    "authorization_code": "apple_authorization_code",
    "user": {
      "email": "user@example.com",
      "name": {
        "firstName": "John",
        "lastName": "Doe"
      }
    }
  }
  ```
- **请求体**（Google 注册）：
  ```json
  {
    "method": "google",
    "id_token": "google_id_token",
    "access_token": "google_access_token"
  }
  ```
- **响应**：
  ```json
  {
    "data": {
      "user_id": "usr_abc123",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "refresh_token_string",
      "expires_at": "2026-01-30T10:00:00Z",
      "is_new_user": true
    },
    "error": null,
    "request_id": "..."
  }
  ```

#### 2. 用户登录

- **URL**：`POST /api/v1/auth/login`
- **请求体**（验证码登录）：
  ```json
  {
    "method": "email",
    "email": "user@example.com",
    "verification_code": "123456"  // 6位数字验证码
  }
  ```
- **请求体**（Facebook 登录）：
  ```json
  {
    "method": "facebook",
    "access_token": "facebook_access_token"
  }
  ```
- **请求体**（Apple 登录）：
  ```json
  {
    "method": "apple",
    "identity_token": "apple_identity_token",
    "authorization_code": "apple_authorization_code"
  }
  ```
- **请求体**（Google 登录）：
  ```json
  {
    "method": "google",
    "id_token": "google_id_token"
  }
  ```
- **响应**：同注册接口

#### 3. 发送验证码

- **URL**：`POST /api/v1/auth/send-verification-code`
- **请求体**：
  ```json
  {
    "email": "user@example.com",
    "purpose": "register"  // 或 "login"
  }
  ```
- **响应**：
  ```json
  {
    "data": {
      "sent": true,
      "expires_in": 300  // 验证码有效期（秒，5分钟）
    },
    "error": null
  }
  ```

#### 4. Token 刷新

- **URL**：`POST /api/v1/auth/refresh`
- **请求体**：
  ```json
  {
    "refresh_token": "refresh_token_string"
  }
  ```
- **响应**：同注册接口

#### 5. 用户登出

- **URL**：`POST /api/v1/auth/logout`
- **需要认证**：是
- **响应**：
  ```json
  {
    "data": {
      "logged_out": true
    },
    "error": null
  }
  ```

---

### 账户管理接口

#### 1. 获取当前账户信息

- **URL**：`GET /api/v1/account/me`
- **需要认证**：是
- **响应**：见“业务需求 2.1”章节

#### 2. 更新账户信息

- **URL**：`PATCH /api/v1/account/me`
- **需要认证**：是
- **请求体**：
  ```json
  {
    "nickname": "新昵称",
    "avatar_url": "https://example.com/avatar.jpg"
  }
  ```
- **响应**：
  ```json
  {
    "data": {
      "user_id": "usr_abc123",
      "nickname": "新昵称",
      "avatar_url": "https://example.com/avatar.jpg",
      "updated_at": "2026-01-29T10:00:00Z"
    },
    "error": null
  }
  ```

---

### 自选列表接口

#### 1. 获取自选列表

- **URL**：`GET /api/v1/account/watchlist`
- **需要认证**：是
- **响应**：见“业务需求 5.1”章节

#### 2. 更新自选列表

- **URL**：`PUT /api/v1/account/watchlist`
- **需要认证**：是
- **请求体**：
  ```json
  {
    "symbols": ["AAPL", "MSFT", "600519.SS"]
  }
  ```
- **响应**：同获取接口

#### 3. 添加标的

- **URL**：`POST /api/v1/account/watchlist/symbols`
- **需要认证**：是
- **请求体**：
  ```json
  {
    "symbol": "AAPL"
  }
  ```
- **响应**：同获取接口

#### 4. 删除标的

- **URL**：`DELETE /api/v1/account/watchlist/symbols/{symbol}`
- **需要认证**：是
- **响应**：同获取接口

---

## 数据模型设计

### 用户表（users）

```sql
CREATE TABLE users (
    user_id VARCHAR(64) PRIMARY KEY,
    email VARCHAR(128) UNIQUE,
    password_hash VARCHAR(255),  -- 可选，仅用于兼容旧数据或特殊场景，邮箱注册用户无需密码
    email_verified BOOLEAN DEFAULT false,  -- 邮箱是否已验证
    nickname VARCHAR(64),
    avatar_url VARCHAR(512),
    plan VARCHAR(16) NOT NULL DEFAULT 'free',  -- free / pro / vip
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP,
    verification_code_failed_count INT DEFAULT 0,  -- 验证码错误次数
    locked_until TIMESTAMP,  -- 账户锁定到期时间
    phone VARCHAR(32),  -- 待定：短信登录功能
    phone_verified BOOLEAN DEFAULT false,  -- 手机号是否已验证（为后续短信登录预留）
    INDEX idx_email (email),
    INDEX idx_phone (phone),
    INDEX idx_email_verified (email_verified)
);
```

### 第三方账号绑定表（oauth_accounts）

```sql
CREATE TABLE oauth_accounts (
    oauth_id VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    provider VARCHAR(16) NOT NULL,  -- facebook / apple / google
    provider_user_id VARCHAR(128) NOT NULL,  -- 第三方平台的用户ID
    email VARCHAR(128),  -- 第三方账号邮箱（可能为空，如 Apple 隐藏邮箱）
    access_token TEXT,  -- 加密存储
    refresh_token TEXT,  -- 加密存储（如果支持）
    token_expires_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    UNIQUE KEY uk_provider_user (provider, provider_user_id),
    INDEX idx_user_id (user_id),
    INDEX idx_provider (provider)
);
```

### 订阅表（subscriptions）

```sql
CREATE TABLE subscriptions (
    subscription_id VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    plan VARCHAR(16) NOT NULL,  -- free / pro / vip
    status VARCHAR(16) NOT NULL,  -- active / expired / trial / cancelled
    is_current BOOLEAN DEFAULT false,  -- 是否为当前有效订阅
    started_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP,
    auto_renew BOOLEAN DEFAULT false,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_expires_at (expires_at),
    INDEX idx_user_current (user_id, is_current)
);
```

**业务规则说明**：
- 一个用户同时只能有一个有效订阅（`is_current = true` 且 `status IN ('active', 'trial')`）
- 创建新订阅时，将旧订阅的 `is_current` 设置为 `false`
- 历史订阅记录保留在表中，用于审计和查询
- 查询用户当前订阅时，使用 `WHERE user_id = ? AND is_current = true AND status IN ('active', 'trial')`

### 配额表（quotas）

```sql
CREATE TABLE quotas (
    quota_id VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    quota_type VARCHAR(16) NOT NULL,  -- free / pro
    total_calls INT NOT NULL,
    used_calls INT NOT NULL DEFAULT 0,
    reset_at TIMESTAMP NOT NULL,
    period VARCHAR(16) NOT NULL DEFAULT 'monthly',  -- monthly / daily
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    UNIQUE KEY uk_user_quota_type (user_id, quota_type),
    INDEX idx_user_id (user_id),
    INDEX idx_reset_at (reset_at)
);
```

### 自选列表表（watchlists）

```sql
CREATE TABLE watchlists (
    watchlist_id VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    symbols JSON NOT NULL,  -- ["AAPL", "MSFT", ...]
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    UNIQUE KEY uk_user_id (user_id),
    INDEX idx_user_id (user_id)
);
```

### Token 黑名单表（token_blacklist，可选）

```sql
CREATE TABLE token_blacklist (
    token_id VARCHAR(64) PRIMARY KEY,
    token_jti VARCHAR(128) NOT NULL,  -- JWT ID
    user_id VARCHAR(64) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_jti (token_jti),
    INDEX idx_user_id (user_id),
    INDEX idx_expires_at (expires_at)
);
```

---

## 安全与权限控制

### 1. 认证机制

- **Token 格式**：JWT (JSON Web Token)
- **Token 存储**：客户端存储在安全存储中（如 iOS Keychain、Android Keystore）
- **Token 传输**：通过 HTTP Header 传输
  ```
  Authorization: Bearer <token>
  ```

### 2. 验证码安全

- **验证码生成**：使用加密安全的随机数生成器，生成 6 位数字验证码
- **验证码存储**：存储在 Redis 中，键格式 `verification_code:{email}:{purpose}`，过期时间 5 分钟
- **验证码验证**：
  - 验证成功后立即删除，防止重复使用
  - 验证码错误 5 次后，账户锁定 30 分钟
  - 锁定期间不允许发送新的验证码

### 3. 频率限制

- **实现方式**：使用 Redis 实现频率限制
  - **算法**：滑动窗口算法（Sliding Window）或固定窗口算法（Fixed Window）
  - **存储键格式**：`rate_limit:{user_id}:{endpoint}:{window}`（如 `rate_limit:usr_123:quotes:60s`）
  - **滑动窗口**：使用 Redis Sorted Set 存储请求时间戳，定期清理过期记录
  - **固定窗口**：使用 Redis INCR 和 EXPIRE，每个时间窗口一个计数器

- **登录失败限制**：5 次失败后锁定 30 分钟（仅密码登录）
  - 使用 Redis 存储失败次数和锁定时间
  - 键格式：`login_failed:{user_id}` 或 `login_failed:{email}`

- **验证码发送限制**：同一邮箱 60 秒内只能发送一次，每日最多 10 次
  - 使用 Redis 存储发送记录
  - 键格式：`verification_code_send:{email}`（如 `verification_code_send:user@example.com`）
  - 验证码存储键格式：`verification_code:{email}:{purpose}`（如 `verification_code:user@example.com:register`）

- **第三方登录验证**：需要验证第三方平台返回的 token 有效性，防止伪造

- **接口频率限制**（基于用户套餐）：
  - 免费套餐：行情查询 60 次/分钟，AI 分析受配额限制
  - 专业套餐：行情查询 200 次/分钟，AI 分析受配额限制
  - VIP 套餐：行情查询 500 次/分钟，AI 分析受配额限制
  - 超出限制时返回 HTTP 429 Too Many Requests，包含 `Retry-After` 头

### 4. 数据脱敏

- 在返回用户信息时，对敏感字段进行脱敏：
  - 手机号：`+86-138****8000`
  - 邮箱：`u***@example.com`

### 5. HTTPS 要求

- 所有接口必须通过 HTTPS 访问
- Token 传输必须加密

---

## 与现有业务接口的集成

### 1. 行情查询接口改造

- **原有接口**：`GET /api/v1/quotes`
- **改造要求**：
  - 添加认证中间件，验证 Token
  - 从 Token 中提取 `user_id` 和 `plan`
  - 基于用户套餐应用频率限制
  - 记录用户调用日志（可选，用于后续分析）

### 2. AI 分析接口改造

- **原有接口**：`POST /api/v1/ai/analyze`
- **改造要求**：
  - 添加认证中间件，验证 Token
  - 从 Token 中提取 `user_id`
  - **配额检查**：
    1. 查询用户当前配额状态
    2. 检查是否有可用配额（免费 + 专业）
    3. 如果有配额，扣减配额并继续处理
    4. 如果无配额，返回配额不足错误
  - 记录 AI 调用日志（用于配额扣减和统计分析）

### 3. 知识库类型接口

- **原有接口**：`GET /api/v1/ai/kb-types`
- **改造要求**：
  - 添加认证中间件
  - 根据用户套餐过滤知识库类型：
    - 免费套餐：只返回基础知识库
    - 专业/VIP 套餐：返回所有知识库

---

## 非功能需求

### 1. 性能要求

- **注册/登录接口**：P95 响应时间 < 500ms
- **账户信息查询**：P95 响应时间 < 200ms
- **配额检查**：P95 响应时间 < 50ms（需要优化数据库查询，可考虑缓存）

### 2. 可靠性

- **数据库可用性**：99.9%
- **Token 验证**：支持 Token 缓存，减少数据库查询
- **配额扣减**：使用数据库事务保证原子性，防止并发问题

### 3. 可扩展性

- **用户规模**：支持 100 万用户
- **并发登录**：支持 1000 QPS 的登录请求
- **配额重置**：支持批量重置，避免单点压力

### 4. 监控与日志

- **关键操作日志**：
  - 用户注册、登录、登出
  - 配额扣减、重置
  - 订阅状态变更
- **指标监控**：
  - 注册/登录成功率
  - Token 验证失败率
  - 配额使用率
  - 订阅转化率

---

## 开发阶段规划

### 第 1 阶段：基础认证与账户管理（MVP）

- [ ] 实现邮箱注册/登录接口
- [ ] 实现第三方登录（Facebook、Apple、Google）
- [ ] 实现 Token 签发与验证中间件
- [ ] 实现账户信息查询接口
- [ ] 数据库表结构设计与迁移（users、oauth_accounts）
- [ ] 验证码生成与验证（邮箱注册/登录）
- [ ] 验证码邮件发送机制
- [ ] 第三方账号验证与绑定逻辑

### 第 2 阶段：配额管理

- [ ] 配额表设计与初始化逻辑
- [ ] 配额查询与扣减接口
- [ ] AI 接口集成配额检查
- [ ] 配额重置定时任务
- [ ] 配额不足错误处理

### 第 3 阶段：订阅与套餐

- [ ] 订阅表设计与状态管理
- [ ] 套餐权限控制逻辑
- [ ] 试用期自动管理
- [ ] 订阅过期处理
- [ ] 频率限制基于套餐实现

### 第 4 阶段：自选列表

- [ ] 自选列表表设计
- [ ] 自选列表 CRUD 接口
- [ ] 套餐限制检查（数量限制）
- [ ] 标的有效性验证（可选）

### 第 5 阶段：优化与增强

- [ ] Token 刷新机制
- [ ] 登出与 Token 黑名单
- [ ] 验证码错误锁定机制
- [ ] 数据脱敏
- [ ] 监控与日志完善
- [ ] 性能优化（缓存、索引）

---

## 后续扩展方向

1. **短信登录**：支持手机号 + 短信验证码注册和登录（待定，与邮箱验证码登录流程一致）
2. **第三方账号绑定**：已注册用户可以将第三方账号绑定到现有账户
3. **更多第三方登录**：支持微信、Twitter 等第三方登录
4. **查询历史**：记录用户查询历史，支持历史回顾
5. **个性化推荐**：基于用户自选列表和历史行为，提供个性化推荐
6. **订阅支付**：集成支付系统，支持订阅购买与续费
7. **多设备管理**：支持用户管理登录设备，支持设备踢出
8. **账户安全**：支持二次验证（2FA）、登录通知等安全功能

---

## 附录

### A. 错误码定义

| 错误码 | HTTP 状态码 | 说明 |
|--------|------------|------|
| `AUTH_REQUIRED` | 401 | 需要认证 |
| `AUTH_INVALID_TOKEN` | 401 | Token 无效或已过期 |
| `AUTH_LOGIN_FAILED` | 401 | 登录失败（验证码错误） |
| `AUTH_ACCOUNT_LOCKED` | 403 | 账户已锁定（验证码错误次数过多） |
| `AUTH_VERIFICATION_CODE_INVALID` | 400 | 验证码无效或已过期 |
| `AUTH_VERIFICATION_CODE_EXPIRED` | 400 | 验证码已过期 |
| `AUTH_REFRESH_TOKEN_INVALID` | 401 | 刷新 Token 无效或已过期 |
| `AUTH_REFRESH_TOKEN_USED` | 401 | 刷新 Token 已被使用 |
| `QUOTA_EXCEEDED` | 403 | 配额已用完 |
| `SUBSCRIPTION_EXPIRED` | 403 | 订阅已过期 |
| `WATCHLIST_LIMIT_EXCEEDED` | 400 | 自选列表数量超过限制 |
| `OAUTH_INVALID_TOKEN` | 401 | 第三方登录 token 无效 |
| `OAUTH_PROVIDER_ERROR` | 502 | 第三方登录服务异常 |
| `EMAIL_VERIFICATION_EXPIRED` | 400 | 邮箱验证链接已过期 |
| `EMAIL_NOT_VERIFIED` | 403 | 邮箱未验证 |
| `VERIFICATION_CODE_RATE_LIMIT` | 429 | 验证码发送频率过高 |
| `USER_ALREADY_EXISTS` | 409 | 用户已存在 |
| `INVALID_INPUT` | 400 | 输入参数无效 |

### B. 配置项示例

```yaml
# config/account.yaml

auth:
  jwt_secret: "your-secret-key"
  access_token_expiry: 7d
  refresh_token_expiry: 30d

# 第三方登录配置
oauth:
  facebook:
    app_id: "your-facebook-app-id"
    app_secret: "your-facebook-app-secret"
    redirect_uri: "https://app.example.com/auth/facebook/callback"
  
  apple:
    client_id: "your-apple-client-id"
    team_id: "your-apple-team-id"
    key_id: "your-apple-key-id"
    private_key_path: "/path/to/apple-private-key.p8"
    redirect_uri: "https://app.example.com/auth/apple/callback"
  
  google:
    client_id: "your-google-client-id"
    client_secret: "your-google-client-secret"
    redirect_uri: "https://app.example.com/auth/google/callback"

verification:
  code_length: 6  # 验证码长度（6位数字）
  code_expiry: 5m  # 验证码有效期（5分钟）
  code_send_interval: 60s  # 发送间隔（60秒）
  code_daily_limit: 10  # 每日发送上限
  code_max_failures: 5  # 最大错误次数
  code_lock_duration: 30m  # 锁定时长（30分钟）

quota:
  free_monthly_calls: 100
  pro_monthly_calls: 1000
  vip_monthly_calls: 10000
  reset_day: 1  # 每月 1 日重置

subscription:
  trial_days: 7
  auto_renew: true

watchlist:
  free_max_symbols: 20
  pro_max_symbols: 100
  vip_max_symbols: -1  # 无限制

rate_limit:
  free_quotes_per_minute: 60
  pro_quotes_per_minute: 200
  vip_quotes_per_minute: 500
```

---

**文档结束**
