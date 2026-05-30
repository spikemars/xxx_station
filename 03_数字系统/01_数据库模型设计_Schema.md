---
type: technical
status: completed
created: 2026-05-30
updated: 2026-05-30
---

# 数据库模型设计 Schema

> 关联：[[商业计划书]] | [[银豹API_Webhook对接规范]] | [[小程序1.0_功能需求清单_PRD]]

## 一、实体关系概览（ER图描述）

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   users     │       │  bookings   │       │   spaces    │
│  (会员)     │──1:N──│  (预订)     │──N:1──│  (空间/工位) │
└─────────────┘       └─────────────┘       └─────────────┘
       │                     │                     │
       │                     │                     │
       ▼                     ▼                     ▼
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│ transactions│       │  nbc_points │       │ metadata_json│
│ (消费记录)  │       │  (能量积分)  │       │  (弹性字段)  │
└─────────────┘       └─────────────┘       └─────────────┘
       │
       │
       ▼
┌─────────────┐       ┌─────────────┐
│governance_  │       │  medals     │
│  votes      │       │(金属游牧币)  │
│ (村民投票)  │       └─────────────┘
└─────────────┘
```

**核心关系说明：**
- `users` 与 `bookings`：一个会员可以有多个预订（1:N）
- `users` 与 `transactions`：一个会员可以产生多笔消费（1:N）
- `spaces` 与 `bookings`：一个空间可以被多次预订（1:N）
- `transactions` 与 `nbc_points`：消费自动触发积分发放（N:1）
- `users` 与 `governance_votes`：会员可以参与投票（1:N）
- 所有核心表均预留 `metadata_json` 弹性字段，支撑未来功能扩展（如盲盒、皮肤、任务系统）

---

## 二、核心表设计（完整DDL）

> 以下DDL语句采用纯SQLite语法，可直接用 `sqlite3 nomad_station.db < script.sql` 执行。

### 2.1 users（会员表）

存储所有注册会员信息，支持微信授权与手机号登录。

```sql
CREATE TABLE users (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    openid              TEXT UNIQUE,
    unionid             TEXT,
    nickname            TEXT,
    avatar_url          TEXT,
    phone               TEXT UNIQUE,
    role                TEXT DEFAULT 'member',
    nbc_balance         INTEGER DEFAULT 0,
    total_nbc_earned    INTEGER DEFAULT 0,
    total_nbc_spent     INTEGER DEFAULT 0,
    medal_balance       INTEGER DEFAULT 0,
    vip_level           INTEGER DEFAULT 0,
    check_in_count      INTEGER DEFAULT 0,
    last_check_in_at    TEXT,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    last_login_at       TEXT,
    status              TEXT DEFAULT 'active',
    metadata_json       TEXT DEFAULT '{}',

    INDEX idx_openid (openid),
    INDEX idx_phone (phone),
    INDEX idx_role (role),
    INDEX idx_status (status)
);
```

**字段说明：**
- `openid`：微信授权登录后获取，用于小程序用户识别
- `nbc_balance`：实时NBC能量值余额，消费时扣减，积分时增加
- `medal_balance`：实体金属游牧币持有数，由NBC兑换而来
- `metadata_json`：存储扩展属性，如小程序皮肤ID、成就徽章、偏好标签等

---

### 2.2 spaces（空间/工位表）

定义可预订的空间单元，包括室内工位、户外天幕区、会议室等。

```sql
CREATE TABLE spaces (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    space_code          TEXT UNIQUE,
    space_name          TEXT,
    space_type          TEXT,
    zone                TEXT,
    description         TEXT,
    capacity            INTEGER DEFAULT 1,
    hourly_rate         REAL,
    daily_rate          REAL,
    monthly_rate        REAL,
    amenities           TEXT,
    images              TEXT,
    status              TEXT DEFAULT 'available',
    is_active           INTEGER DEFAULT 1,
    sort_order          INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    INDEX idx_space_code (space_code),
    INDEX idx_space_type (space_type),
    INDEX idx_zone (zone),
    INDEX idx_status (status)
);
```

**字段说明：**
- `space_code`：唯一编码，前端展示用，如 DESK-01
- `space_type`：区分工位类型，便于筛选与统计
- `hourly_rate/daily_rate/monthly_rate`：支持多种定价模式
- `amenities`：JSON数组，如 `["wifi", "电源", "空调", "投影"]`
- `metadata_json`：存储如"最近装修时间"、"设备序列号"等扩展信息

---

### 2.3 bookings（预订记录表）

记录用户的空间预订，包括工位、会议室、户外天幕等。

```sql
CREATE TABLE bookings (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    booking_no          TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    space_id            INTEGER NOT NULL,
    book_type           TEXT,
    start_time          TEXT NOT NULL,
    end_time            TEXT NOT NULL,
    duration_hours      REAL,
    duration_days       INTEGER,
    unit_price          REAL,
    total_amount        REAL NOT NULL,
    nbc_earned          INTEGER,
    status              TEXT DEFAULT 'pending',
    check_in_at         TEXT,
    check_out_at        TEXT,
    guest_count         INTEGER DEFAULT 1,
    remark              TEXT,
    source              TEXT,
    pos_order_id        TEXT,
    payment_status      TEXT DEFAULT 'unpaid',
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    cancelled_at        TEXT,
    cancel_reason       TEXT,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (space_id) REFERENCES spaces(id),

    INDEX idx_booking_no (booking_no),
    INDEX idx_user_id (user_id),
    INDEX idx_space_id (space_id),
    INDEX idx_status (status),
    INDEX idx_start_time (start_time),
    INDEX idx_end_time (end_time),
    INDEX idx_created_at (created_at)
);
```

**状态流转：**
```
pending（待确认）→ confirmed（已确认）→ checked_in（已入住）→ checked_out（已退房）
      ↓                   ↓
  cancelled（已取消）  no_show（未到）
```

---

### 2.4 transactions（消费记录表）

记录所有消费交易，自动触发NBC积分发放。

```sql
CREATE TABLE transactions (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    trans_no            TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    trans_type          TEXT NOT NULL,
    category            TEXT,
    amount              REAL NOT NULL,
    nbc_earned          INTEGER,
    nbc_spent           INTEGER,
    balance_after       INTEGER,
    related_order_no    TEXT,
    related_booking_id  INTEGER,
    pos_order_id        TEXT,
    pos_trade_no        TEXT,
    pos_payment_method  TEXT,
    trans_time          TEXT NOT NULL,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    discount_amount     REAL DEFAULT 0,
    coupon_code         TEXT,
    is_invoice_issued   INTEGER DEFAULT 0,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (user_id) REFERENCES users(id),

    INDEX idx_trans_no (trans_no),
    INDEX idx_user_id (user_id),
    INDEX idx_trans_type (trans_type),
    INDEX idx_category (category),
    INDEX idx_trans_time (trans_time),
    INDEX idx_pos_order_id (pos_order_id)
);
```

**NBC积分规则：** 消费金额（实付）每满1元 = 1NBC，四舍五入取整。

---

### 2.5 nbc_points（NBC能量积分明细表）

详细记录每笔NBC积分的增减流水，确保积分体系透明可查。

```sql
CREATE TABLE nbc_points (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    points_no           TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    action_type         TEXT NOT NULL,
    source_type         TEXT,
    source_id           TEXT,
    points              INTEGER NOT NULL,
    balance_before      INTEGER,
    balance_after       INTEGER,
    description         TEXT,
    expire_at           TEXT,
    is_expired          INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (user_id) REFERENCES users(id),

    INDEX idx_points_no (points_no),
    INDEX idx_user_id (user_id),
    INDEX idx_action_type (action_type),
    INDEX idx_source_type (source_type),
    INDEX idx_expire_at (expire_at),
    INDEX idx_created_at (created_at)
);
```

**积分有效期：** 默认2年（730天），过期前30天系统推送提醒。

---

### 2.6 medals（金属游牧币表）

管理实体金属游牧币的发放与兑换记录。

```sql
CREATE TABLE medals (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    medal_no            TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    medal_type          TEXT DEFAULT 'standard',
    edition             TEXT,
    nbc_cost            INTEGER NOT NULL,
    physical_code       TEXT,
    status              TEXT DEFAULT 'pending',
    issued_at           TEXT,
    redeemed_at         TEXT,
    redeemed_vote_id    INTEGER,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (user_id) REFERENCES users(id),

    INDEX idx_medal_no (medal_no),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_physical_code (physical_code)
);
```

**兑换规则：** 100 NBC = 1 枚标准金属游牧币。

---

### 2.7 governance_votes（村民投票表）

支持村民通过投掷实体游牧币进行空间治理决策。

```sql
CREATE TABLE governance_votes (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    vote_no             TEXT UNIQUE,
    title               TEXT NOT NULL,
    description         TEXT,
    vote_type           TEXT,
    options             TEXT NOT NULL,
    option_count        INTEGER,
    min_nbc_to_participate INTEGER DEFAULT 0,
    status              TEXT DEFAULT 'draft',
    start_time          TEXT,
    end_time            TEXT,
    total_votes         INTEGER DEFAULT 0,
    total_medals        INTEGER DEFAULT 0,
    winning_option      TEXT,
    result_description   TEXT,
    created_by          INTEGER NOT NULL,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (created_by) REFERENCES users(id),

    INDEX idx_vote_no (vote_no),
    INDEX idx_status (status),
    INDEX idx_start_time (start_time),
    INDEX idx_end_time (end_time)
);
```

---

### 2.8 vote_ballots（投票记录表）

详细记录每次投票中用户的游牧币投入情况。

```sql
CREATE TABLE vote_ballots (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    ballot_no           TEXT UNIQUE,
    vote_id             INTEGER NOT NULL,
    user_id             INTEGER NOT NULL,
    selected_option     TEXT NOT NULL,
    medal_ids           TEXT,
    medal_count         INTEGER NOT NULL,
    status              TEXT DEFAULT 'active',
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (vote_id) REFERENCES governance_votes(id),
    FOREIGN KEY (user_id) REFERENCES users(id),

    INDEX idx_vote_id (vote_id),
    INDEX idx_user_id (user_id),
    INDEX idx_selected_option (selected_option)
);
```

---

### 2.9 check_ins（打卡记录表）

记录用户到店打卡，支持打卡积分机制。

```sql
CREATE TABLE check_ins (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    check_in_no         TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    check_in_time       TEXT NOT NULL,
    check_in_method     TEXT,
    location            TEXT,
    nbc_earned          INTEGER DEFAULT 0,
    is_first_of_day     INTEGER DEFAULT 0,
    streak_count        INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',

    FOREIGN KEY (user_id) REFERENCES users(id),

    INDEX idx_user_id (user_id),
    INDEX idx_check_in_time (check_in_time)
);
```

---

### 2.10 webhooks（Webhook事件日志表）

记录所有银豹POS推送的Webhook事件，用于审计与调试。

```sql
CREATE TABLE webhooks (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    event_id            TEXT UNIQUE,
    event_type          TEXT NOT NULL,
    payload             TEXT,
    signature           TEXT,
    verification_status TEXT DEFAULT 'pending',
    processed_status    TEXT DEFAULT 'pending',
    retry_count         INTEGER DEFAULT 0,
    processed_at        TEXT,
    error_message       TEXT,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_event_id (event_id),
    INDEX idx_event_type (event_type),
    INDEX idx_created_at (created_at),
    INDEX idx_processed_status (processed_status)
);
```

---

## 三、索引策略

### 3.1 高频查询索引

| 表名 | 索引名称 | 索引字段 | 查询场景 |
|------|---------|---------|---------|
| users | idx_openid | openid | 微信登录、识别用户 |
| users | idx_phone | phone | 手机号登录、手机号查询 |
| bookings | idx_user_space_time | (user_id, space_id, start_time) | 用户某时段预订查询 |
| bookings | idx_space_available | (space_id, status, start_time, end_time) | 空间可用性查询 |
| transactions | idx_user_time | (user_id, trans_time) | 用户消费历史查询 |
| transactions | idx_pos_order | pos_order_id | 银豹订单关联查询 |
| nbc_points | idx_user_balance | (user_id, action_type) | 用户积分变动查询 |
| governance_votes | idx_active_voting | (status, start_time, end_time) | 当前有效投票查询 |

### 3.2 复合索引设计

```sql
-- 空间可用性检查（最常用）
CREATE INDEX idx_bookings_space_time ON bookings(space_id, status, start_time, end_time);

-- 用户消费趋势分析
CREATE INDEX idx_transactions_user_month ON transactions(user_id, trans_time);

-- 积分过期扫描（定期任务）
CREATE INDEX idx_nbc_expire ON nbc_points(action_type, expire_at);
```

---

## 四、数据迁移计划

### Phase 1：MVP阶段（SQLite）

以上DDL语句已采用纯SQLite语法，可直接执行。

**SQLite注意事项：**
- 自增主键必须是 `INTEGER PRIMARY KEY AUTOINCREMENT`（BIGINT在SQLite中不是自增类型）
- 所有 TEXT 类型存储字符串，程序层面解析JSON
- 外键约束默认关闭，需执行 `PRAGMA foreign_keys = ON` 启用
- 索引语法与标准SQL一致

**快速初始化脚本：**
```bash
# 创建数据库
sqlite3 nomad_station.db < init_schema.sql

# 验证表结构
sqlite3 nomad_station.db ".schema"

# 验证外键
sqlite3 nomad_station.db "PRAGMA foreign_keys = ON"
```

### Phase 2：生产阶段（PostgreSQL）

```sql
-- PostgreSQL 类型映射：
-- INTEGER PRIMARY KEY AUTOINCREMENT → SERIAL PRIMARY KEY
-- TEXT → VARCHAR 或 TEXT
-- REAL → NUMERIC 或 DECIMAL
-- INTEGER → INTEGER 或 BIGINT

-- 迁移示例
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    openid VARCHAR(128) UNIQUE,
    nbc_balance INTEGER DEFAULT 0,
    -- ...
);

-- 分区表设计（transactions 按月分区）
CREATE TABLE transactions (
    id BIGSERIAL,
    trans_time TIMESTAMP NOT NULL
) PARTITION BY RANGE (trans_time);

CREATE TABLE transactions_2026_06 PARTITION OF transactions
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- 时间序列优化
CREATE INDEX idx_transactions_ts ON transactions USING BRIN (trans_time);
```

### Phase 3：Supabase 迁移（如采用）

```sql
-- Supabase Row Level Security (RLS) 策略
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own profile"
    ON users FOR SELECT
    USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
    ON users FOR UPDATE
    USING (auth.uid() = id);
```

---

## 五、数据库配置建议

### 5.1 SQLite 配置（MVP）

```python
# config/database.py
import sqlite3
from contextlib import contextmanager

SQLITE_DB = "nomad_station.db"

@contextmanager
def get_connection():
    conn = sqlite3.connect(SQLITE_DB)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON")
    conn.execute("PRAGMA journal_mode = WAL")
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()
```

### 5.2 PostgreSQL 配置（生产）

```python
# config/database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "postgresql://user:password@localhost:5432/nomad_station"

engine = create_engine(DATABASE_URL, pool_size=20, max_overflow=30)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
```

---

## 六、完整初始化脚本

将以下内容保存为 `init_schema.sql`，可直接在SQLite中执行：

```sql
-- =====================================================
-- Nomad Station 数据库初始化脚本（SQLite兼容）
-- 执行方式：sqlite3 nomad_station.db < init_schema.sql
-- =====================================================

-- 用户表
CREATE TABLE users (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    openid              TEXT UNIQUE,
    unionid             TEXT,
    nickname            TEXT,
    avatar_url          TEXT,
    phone               TEXT UNIQUE,
    role                TEXT DEFAULT 'member',
    nbc_balance         INTEGER DEFAULT 0,
    total_nbc_earned    INTEGER DEFAULT 0,
    total_nbc_spent     INTEGER DEFAULT 0,
    medal_balance       INTEGER DEFAULT 0,
    vip_level           INTEGER DEFAULT 0,
    check_in_count      INTEGER DEFAULT 0,
    last_check_in_at    TEXT,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    last_login_at       TEXT,
    status              TEXT DEFAULT 'active',
    metadata_json       TEXT DEFAULT '{}'
);
CREATE INDEX idx_users_openid ON users(openid);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_status ON users(status);

-- 空间表
CREATE TABLE spaces (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    space_code          TEXT UNIQUE,
    space_name          TEXT,
    space_type          TEXT,
    zone                TEXT,
    description         TEXT,
    capacity            INTEGER DEFAULT 1,
    hourly_rate         REAL,
    daily_rate          REAL,
    monthly_rate        REAL,
    amenities           TEXT,
    images              TEXT,
    status              TEXT DEFAULT 'available',
    is_active           INTEGER DEFAULT 1,
    sort_order          INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}'
);
CREATE INDEX idx_spaces_code ON spaces(space_code);
CREATE INDEX idx_spaces_type ON spaces(space_type);
CREATE INDEX idx_spaces_zone ON spaces(zone);
CREATE INDEX idx_spaces_status ON spaces(status);

-- 预订表
CREATE TABLE bookings (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    booking_no          TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    space_id            INTEGER NOT NULL,
    book_type           TEXT,
    start_time          TEXT NOT NULL,
    end_time            TEXT NOT NULL,
    duration_hours      REAL,
    duration_days       INTEGER,
    unit_price          REAL,
    total_amount        REAL NOT NULL,
    nbc_earned          INTEGER,
    status              TEXT DEFAULT 'pending',
    check_in_at         TEXT,
    check_out_at        TEXT,
    guest_count         INTEGER DEFAULT 1,
    remark              TEXT,
    source              TEXT,
    pos_order_id        TEXT,
    payment_status      TEXT DEFAULT 'unpaid',
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    cancelled_at        TEXT,
    cancel_reason       TEXT,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (space_id) REFERENCES spaces(id)
);
CREATE INDEX idx_bookings_no ON bookings(booking_no);
CREATE INDEX idx_bookings_user ON bookings(user_id);
CREATE INDEX idx_bookings_space ON bookings(space_id);
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_start ON bookings(start_time);
CREATE INDEX idx_bookings_end ON bookings(end_time);

-- 交易表
CREATE TABLE transactions (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    trans_no            TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    trans_type          TEXT NOT NULL,
    category            TEXT,
    amount              REAL NOT NULL,
    nbc_earned          INTEGER,
    nbc_spent           INTEGER,
    balance_after       INTEGER,
    related_order_no    TEXT,
    related_booking_id  INTEGER,
    pos_order_id        TEXT,
    pos_trade_no        TEXT,
    pos_payment_method  TEXT,
    trans_time          TEXT NOT NULL,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    discount_amount     REAL DEFAULT 0,
    coupon_code         TEXT,
    is_invoice_issued   INTEGER DEFAULT 0,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_trans_no ON transactions(trans_no);
CREATE INDEX idx_trans_user ON transactions(user_id);
CREATE INDEX idx_trans_type ON transactions(trans_type);
CREATE INDEX idx_trans_category ON transactions(category);
CREATE INDEX idx_trans_time ON transactions(trans_time);
CREATE INDEX idx_trans_pos ON transactions(pos_order_id);

-- NBC积分表
CREATE TABLE nbc_points (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    points_no           TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    action_type         TEXT NOT NULL,
    source_type         TEXT,
    source_id           TEXT,
    points              INTEGER NOT NULL,
    balance_before      INTEGER,
    balance_after       INTEGER,
    description         TEXT,
    expire_at           TEXT,
    is_expired          INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_points_no ON nbc_points(points_no);
CREATE INDEX idx_points_user ON nbc_points(user_id);
CREATE INDEX idx_points_action ON nbc_points(action_type);
CREATE INDEX idx_points_source ON nbc_points(source_type);
CREATE INDEX idx_points_expire ON nbc_points(expire_at);

-- 游牧币表
CREATE TABLE medals (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    medal_no            TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    medal_type          TEXT DEFAULT 'standard',
    edition             TEXT,
    nbc_cost            INTEGER NOT NULL,
    physical_code       TEXT,
    status              TEXT DEFAULT 'pending',
    issued_at           TEXT,
    redeemed_at         TEXT,
    redeemed_vote_id    INTEGER,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_medals_no ON medals(medal_no);
CREATE INDEX idx_medals_user ON medals(user_id);
CREATE INDEX idx_medals_status ON medals(status);
CREATE INDEX idx_medals_physical ON medals(physical_code);

-- 投票表
CREATE TABLE governance_votes (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    vote_no             TEXT UNIQUE,
    title               TEXT NOT NULL,
    description         TEXT,
    vote_type           TEXT,
    options             TEXT NOT NULL,
    option_count        INTEGER,
    min_nbc_to_participate INTEGER DEFAULT 0,
    status              TEXT DEFAULT 'draft',
    start_time          TEXT,
    end_time            TEXT,
    total_votes         INTEGER DEFAULT 0,
    total_medals        INTEGER DEFAULT 0,
    winning_option      TEXT,
    result_description   TEXT,
    created_by          INTEGER NOT NULL,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    updated_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (created_by) REFERENCES users(id)
);
CREATE INDEX idx_votes_no ON governance_votes(vote_no);
CREATE INDEX idx_votes_status ON governance_votes(status);
CREATE INDEX idx_votes_start ON governance_votes(start_time);
CREATE INDEX idx_votes_end ON governance_votes(end_time);

-- 投票记录表
CREATE TABLE vote_ballots (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    ballot_no           TEXT UNIQUE,
    vote_id             INTEGER NOT NULL,
    user_id             INTEGER NOT NULL,
    selected_option     TEXT NOT NULL,
    medal_ids           TEXT,
    medal_count         INTEGER NOT NULL,
    status              TEXT DEFAULT 'active',
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (vote_id) REFERENCES governance_votes(id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_ballots_vote ON vote_ballots(vote_id);
CREATE INDEX idx_ballots_user ON vote_ballots(user_id);
CREATE INDEX idx_ballots_option ON vote_ballots(selected_option);

-- 打卡表
CREATE TABLE check_ins (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    check_in_no         TEXT UNIQUE,
    user_id             INTEGER NOT NULL,
    check_in_time       TEXT NOT NULL,
    check_in_method     TEXT,
    location            TEXT,
    nbc_earned          INTEGER DEFAULT 0,
    is_first_of_day     INTEGER DEFAULT 0,
    streak_count        INTEGER DEFAULT 0,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP,
    metadata_json       TEXT DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_checkins_user ON check_ins(user_id);
CREATE INDEX idx_checkins_time ON check_ins(check_in_time);

-- Webhook日志表
CREATE TABLE webhooks (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    event_id            TEXT UNIQUE,
    event_type          TEXT NOT NULL,
    payload             TEXT,
    signature           TEXT,
    verification_status TEXT DEFAULT 'pending',
    processed_status    TEXT DEFAULT 'pending',
    retry_count         INTEGER DEFAULT 0,
    processed_at        TEXT,
    error_message       TEXT,
    created_at          TEXT DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_webhooks_event ON webhooks(event_id);
CREATE INDEX idx_webhooks_type ON webhooks(event_type);
CREATE INDEX idx_webhooks_created ON webhooks(created_at);
CREATE INDEX idx_webhooks_processed ON webhooks(processed_status);
```

---

*文档版本：v1.1 | 最后更新：2026-05-30 | SQLite兼容版本*