---
type: technical
status: completed
created: 2026-05-30
updated: 2026-05-30
---

# 银豹 API / Webhook 对接规范

> 关联：[[数据库模型设计_Schema]] | [[小程序1.0_功能需求清单_PRD]]

## 一、接口概览

### 1.1 基础信息

| 配置项 | 值 |
|-------|-----|
| 基础URL（生产） | `https://posapi.pos-Pal.com` |
| 基础URL（沙箱） | `https://sandbox.pos-Pal.com` |
| 协议版本 | v2 |
| 数据格式 | JSON |
| 字符编码 | UTF-8 |

### 1.2 接口清单

| 接口名称 | 方法 | 路径 | 说明 |
|---------|------|------|------|
| 订单查询 | GET | `/api/v2/orders/{order_id}` | 根据订单ID查询订单详情 |
| 订单列表 | GET | `/api/v2/orders` | 查询订单列表（支持分页、日期范围） |
| 创建订单 | POST | `/api/v2/orders` | 创建新订单（线下预订） |
| 会员查询 | GET | `/api/v2/members/{member_id}` | 查询会员信息 |
| 会员注册 | POST | `/api/v2/members` | 注册新会员 |
| 积分查询 | GET | `/api/v2/members/{member_id}/points` | 查询会员积分余额 |
| 积分增减 | POST | `/api/v2/members/{member_id}/points` | 增减会员积分 |
| 商品查询 | GET | `/api/v2/products` | 查询商品列表 |
| 退单 | POST | `/api/v2/orders/{order_id}/refund` | 发起退单 |

---

## 二、认证方式

### 2.1 API密钥认证

银豹API采用 `API Key + Secret` 方式进行认证。

**请求头格式：**
```
X-API-Key: <your_api_key>
X-Timestamp: <unix_timestamp_ms>
X-Signature: <hmac_sha256_signature>
```

### 2.2 签名生成算法

```python
import hashlib
import hmac
import time

def generate_signature(api_secret: str, method: str, path: str, body: str = "") -> str:
    """
    生成银豹API签名
    
    参数:
        api_secret: API密钥
        method: HTTP方法 (GET/POST)
        path: 请求路径（不含域名）
        body: 请求体（JSON字符串，无请求体时为空字符串）
    
    返回:
        HMAC-SHA256签名（十六进制字符串）
    """
    # 构建签名字符串
    timestamp = str(int(time.time() * 1000))
    sign_string = f"{method}\n{path}\n{timestamp}\n{body}"
    
    # 计算签名
    signature = hmac.new(
        api_secret.encode('utf-8'),
        sign_string.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return signature

def make_auth_headers(api_key: str, api_secret: str, method: str, path: str, body: str = "") -> dict:
    """生成完整的认证请求头"""
    timestamp = str(int(time.time() * 1000))
    signature = generate_signature(api_secret, method, path, body)
    
    return {
        "X-API-Key": api_key,
        "X-Timestamp": timestamp,
        "X-Signature": signature,
        "Content-Type": "application/json"
    }
```

**签名字符串格式：**
```
{method}\n{path}\n{timestamp}\n{body}
```

示例：
```
POST\n/api/v2/orders\n1748691234567\n{"user_id":"123","amount":100}
```

---

## 三、OpenAPI 接口详细规范

### 3.1 订单查询

**请求：**
```http
GET /api/v2/orders/{order_id}
Headers:
  X-API-Key: your_api_key
  X-Timestamp: 1748691234567
  X-Signature: abc123...
```

**响应：**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "order_id": "ORD20260530001",
    "order_no": "PS20260530001234",
    "status": "paid",
    "payment_status": "paid",
    "total_amount": 88.50,
    "paid_amount": 88.50,
    "discount_amount": 0,
    "payment_method": "wechat",
    "payment_time": "2026-05-30T14:30:00+08:00",
    "items": [
      {
        "product_id": "P001",
        "product_name": "手冲咖啡（耶加雪菲）",
        "quantity": 2,
        "unit_price": 28.00,
        "subtotal": 56.00
      },
      {
        "product_id": "P002",
        "product_name": "瑞士卷（原味）",
        "quantity": 1,
        "unit_price": 32.50,
        "subtotal": 32.50
      }
    ],
    "customer": {
      "member_id": "M10001",
      "openid": "oxxxxxx",
      "nickname": "游牧村民"
    },
    "created_at": "2026-05-30T14:25:00+08:00",
    "updated_at": "2026-05-30T14:30:00+08:00"
  }
}
```

### 3.2 订单列表查询

**请求：**
```http
GET /api/v2/orders?start_date=2026-05-01&end_date=2026-05-31&page=1&page_size=50
Headers:
  X-API-Key: your_api_key
  X-Timestamp: 1748691234567
  X-Signature: abc123...
```

**响应：**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "total": 1234,
    "page": 1,
    "page_size": 50,
    "items": [
      {
        "order_id": "ORD20260530001",
        "order_no": "PS20260530001234",
        "status": "paid",
        "total_amount": 88.50,
        "payment_time": "2026-05-30T14:30:00+08:00",
        "customer": {
          "openid": "oxxxxxx"
        }
      }
    ]
  }
}
```

### 3.3 会员积分增减

**请求：**
```http
POST /api/v2/members/{member_id}/points
Headers:
  X-API-Key: your_api_key
  X-Timestamp: 1748691234567
  X-Signature: abc123...
Body:
{
  "action": "earn",
  "points": 88,
  "reason": "消费赠送",
  "order_no": "PS20260530001234",
  "notify": true
}
```

**参数说明：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| action | string | 是 | `earn`=增加，`spend`=消耗 |
| points | int | 是 | 积分数量（正整数） |
| reason | string | 否 | 变动原因描述 |
| order_no | string | 否 | 关联订单号 |
| notify | boolean | 否 | 是否发送通知（默认false） |

**响应：**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "member_id": "M10001",
    "points_before": 1000,
    "points_change": 88,
    "points_after": 1088
  }
}
```

---

## 四、Webhook 事件清单

### 4.1 事件类型概览

| 事件类型 | 触发时机 | 说明 |
|---------|---------|------|
| `order.created` | 新订单创建 | 顾客下单但未支付 |
| `order.paid` | 订单支付完成 | 支付成功，需要发放NBC积分 |
| `order.refunded` | 订单退款 | 退款成功，扣回积分或冻结积分 |
| `order.cancelled` | 订单取消 | 订单被取消 |
| `member.registered` | 新会员注册 | 新会员绑定成功 |
| `points.changed` | 积分变动 | 会员积分发生变化 |

### 4.2 Webhook 配置

**回调地址配置：**
```
https://your-domain.com/api/v1/webhooks/pos
```

**回调超时：** 10秒内必须返回200，否则最多重试3次

### 4.3 事件Payload示例

#### order.paid（订单支付完成）

```json
{
  "event_id": "evt_20260530001",
  "event_type": "order.paid",
  "timestamp": "2026-05-30T14:30:00+08:00",
  "data": {
    "order_id": "ORD20260530001",
    "order_no": "PS20260530001234",
    "status": "paid",
    "total_amount": 88.50,
    "paid_amount": 88.50,
    "payment_method": "wechat",
    "payment_time": "2026-05-30T14:30:00+08:00",
    "items": [
      {
        "product_id": "P001",
        "product_name": "手冲咖啡（耶加雪菲）",
        "quantity": 2,
        "unit_price": 28.00,
        "subtotal": 56.00
      },
      {
        "product_id": "P002",
        "product_name": "瑞士卷（原味）",
        "quantity": 1,
        "unit_price": 32.50,
        "subtotal": 32.50
      }
    ],
    "customer": {
      "member_id": "M10001",
      "openid": "oxxxxxx",
      "nickname": "游牧村民"
    }
  }
}
```

#### order.refunded（订单退款）

```json
{
  "event_id": "evt_20260530002",
  "event_type": "order.refunded",
  "timestamp": "2026-05-30T15:00:00+08:00",
  "data": {
    "order_id": "ORD20260530001",
    "order_no": "PS20260530001234",
    "refund_amount": 88.50,
    "refund_reason": "顾客要求",
    "refund_time": "2026-05-30T15:00:00+08:00",
    "original_points_earned": 88
  }
}
```

---

## 五、签名验证机制

### 5.1 Webhook签名验证

银豹Webhook使用 `X-Signature` 请求头传递签名，签名算法与API完全一致：签名字符串 = `POST\n/webhook\n{timestamp}\n{body}`，使用 HMAC-SHA256 计算。

**验证流程：**
1. 提取请求头 `X-Timestamp` 和 `X-Signature`
2. 验证时间戳是否在5分钟以内（防止重放攻击）
3. 使用相同算法计算签名，与 `X-Signature` 比对

```python
import hmac
import hashlib
import time
from typing import Optional

class PosWebhookValidator:
    def __init__(self, webhook_secret: str):
        self.webhook_secret = webhook_secret
        self.timestamp_tolerance = 300  # 5分钟
    
    def verify(self, timestamp: str, body: str, signature: str) -> tuple[bool, Optional[str]]:
        """
        验证Webhook签名
        
        返回:
            (is_valid, error_message)
        """
        # 1. 时间戳校验（防止重放攻击）
        try:
            request_time = int(timestamp)
            current_time = int(time.time() * 1000)
            if abs(current_time - request_time) > self.timestamp_tolerance * 1000:
                return False, "时间戳已过期"
        except ValueError:
            return False, "无效的时间戳格式"
        
        # 2. 计算签名（与 API 签名算法一致）
        sign_string = f"POST\n/webhook\n{timestamp}\n{body}"
        expected_signature = hmac.new(
            self.webhook_secret.encode('utf-8'),
            sign_string.encode('utf-8'),
            hashlib.sha256
        ).hexdigest()
        
        # 3. 签名比对（使用恒定时间比较，防止时序攻击）
        if not hmac.compare_digest(expected_signature, signature):
            return False, "签名验证失败"
        
        return True, None
    
    def verify_from_request(self, headers: dict, raw_body: bytes) -> tuple[bool, Optional[str]]:
        """从Flask/FastAPI请求中验证"""
        timestamp = headers.get('X-Timestamp', '')
        signature = headers.get('X-Signature', '')
        body_str = raw_body.decode('utf-8')
        
        return self.verify(timestamp, body_str, signature)
```

### 5.2 完整Webhook处理示例（FastAPI）

```python
from fastapi import FastAPI, Request, HTTPException
from pydantic import BaseModel
from typing import Optional
import json

app = FastAPI()

# 配置（从环境变量或配置文件读取）
WEBHOOK_SECRET = "your_webhook_secret"
webhook_validator = PosWebhookValidator(WEBHOOK_SECRET)

class WebhookPayload(BaseModel):
    event_id: str
    event_type: str
    timestamp: str
    data: dict

@app.post("/api/v1/webhooks/pos")
async def handle_pos_webhook(request: Request):
    # 1. 获取原始请求体（用于验签）
    raw_body = await request.body()
    
    # 2. 验证签名
    is_valid, error_msg = webhook_validator.verify_from_request(
        dict(request.headers),
        raw_body
    )
    
    if not is_valid:
        raise HTTPException(status_code=401, detail=error_msg)
    
    # 3. 解析Payload
    payload = json.loads(raw_body.decode('utf-8'))
    event_type = payload.get('event_type')
    event_data = payload.get('data', {})
    
    # 4. 根据事件类型处理
    if event_type == "order.paid":
        await handle_order_paid(event_data)
    elif event_type == "order.refunded":
        await handle_order_refunded(event_data)
    elif event_type == "order.created":
        await handle_order_created(event_data)
    else:
        # 未知事件类型，记录日志但不报错
        print(f"Unknown event type: {event_type}")
    
    # 5. 返回200确认接收
    return {"code": 0, "message": "received"}

async def handle_order_paid(data: dict):
    """处理订单支付完成事件"""
    order_no = data.get('order_no')
    total_amount = data.get('total_amount')
    openid = data.get('customer', {}).get('openid')
    
    # 计算NBC积分（消费1元=1NBC）
    nbc_earned = int(total_amount)
    
    # 1. 查找或创建用户
    user = await get_or_create_user(openid)
    
    # 2. 记录消费交易
    trans = await create_transaction(
        user_id=user.id,
        trans_type='consumption',
        amount=total_amount,
        related_order_no=order_no
    )
    
    # 3. 发放NBC积分
    await award_nbc_points(
        user_id=user.id,
        points=nbc_earned,
        source_type='consumption',
        source_id=trans.id,
        description=f'消费满{nbc_earned}元赠送'
    )

async def handle_order_refunded(data: dict):
    """处理订单退款事件"""
    order_no = data.get('order_no')
    refund_amount = data.get('refund_amount')
    original_points = data.get('original_points_earned', 0)
    
    # 扣回积分（等比例扣回）
    refund_nbc = int(original_points * (refund_amount / data.get('total_amount', refund_amount)))
    
    if refund_nbc > 0:
        await deduct_nbc_points(
            user_id=await get_user_by_order(order_no),
            points=refund_nbc,
            source_type='refund',
            source_id=order_no,
            description=f'退款扣回积分'
        )
```

---

## 六、银豹POS集成方案

### 6.1 集成架构

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   iPad银豹POS   │      │  手机收银App    │      │   小程序前端    │
│                 │      │                 │      │                 │
└────────┬────────┘      └────────┬────────┘      └────────┬────────┘
         │                          │                         │
         │    ┌─────────────────────┼─────────────────────┐   │
         │    │              银豹云API                     │   │
         │    │  ┌─────────┐  ┌─────────┐  ┌─────────────┐ │   │
         │    │  │订单推送  │  │会员管理  │  │ 积分同步    │ │   │
         │    │  └────┬────┘  └────┬────┘  └──────┬──────┘ │   │
         │    └───────┼────────────┼──────────────┼────────┘   │
         └────────────┼────────────┼──────────────┼────────────┘
                      │            │              │
                      ▼            ▼              ▼
              ┌─────────────────────────────────────────┐
              │           Nomad Station 后端             │
              │  ┌─────────┐  ┌─────────┐  ┌──────────┐  │
              │  │Webhook  │  │积分服务  │  │用户服务   │  │
              │  │处理器   │  │         │  │          │  │
              │  └────┬────┘  └────┬────┘  └─────┬────┘  │
              └───────┼────────────┼──────────────┼──────┘
                      │            │              │
                      ▼            ▼              ▼
              ┌─────────────────────────────────────────┐
              │             SQLite / PostgreSQL          │
              │  users | spaces | bookings | transactions │
              └─────────────────────────────────────────┘
```

### 6.2 iPad POS集成配置

**银豹后台设置：**
1. 登录银豹商户后台
2. 进入「系统设置」→「开放平台」
3. 申请API密钥（App ID + App Secret）
4. 配置Webhook回调地址
5. 开启订单推送、会员推送事件

**关键配置项：**
```
回调地址: https://your-domain.com/api/v1/webhooks/pos
签名密钥: <生成的签名密钥>
推送事件: order.created, order.paid, order.refunded
```

### 6.3 手机收银App对接

银豹手机App同样通过OpenAPI与后台通信，无需额外对接。
只需确保：
1. 会员注册时同步调用 `/api/v2/members` 接口
2. 消费后通过Webhook接收订单数据
3. 积分查询可在App中展示（需调用 `/api/v2/members/{id}/points`）

### 6.4 订单自动关联用户

当顾客在POS使用微信支付时，银豹会记录 `openid`。
系统通过Webhook接收订单后，根据 `openid` 自动关联用户并发放NBC积分。

**映射逻辑：**
```python
async def link_order_to_user(pos_data: dict):
    openid = pos_data.get('customer', {}).get('openid')
    
    if openid:
        user = await db.users.find_one({"openid": openid})
        if not user:
            # 创建新用户（如果银豹已注册会员则跳过）
            user = await db.users.create({
                "openid": openid,
                "nickname": pos_data.get('customer', {}).get('nickname', '游牧村民'),
                "medal_balance": 0
            })
        
        # 关联订单
        await db.transactions.update_one(
            {"pos_order_no": pos_data.get('order_no')},
            {"$set": {"user_id": user.id}}
        )
```

---

## 七、错误码说明

| 错误码 | 说明 | 处理建议 |
|-------|------|---------|
| 10001 | API密钥无效 | 检查API密钥配置 |
| 10002 | 签名验证失败 | 检查签名算法实现 |
| 10003 | 时间戳过期 | 检查服务器时间同步 |
| 20001 | 订单不存在 | 检查订单ID是否正确 |
| 20002 | 会员不存在 | 检查会员ID或先注册 |
| 30001 | 积分不足 | 提示用户积分不足 |
| 30002 | 积分操作失败 | 记录日志，人工处理 |

**错误响应格式：**
```json
{
  "code": 10001,
  "message": "API密钥无效",
  "data": null
}
```

---

## 八、联调环境

| 环境 | 地址 | 说明 |
|------|------|------|
| 沙箱环境 | `https://sandbox.pos-Pal.com` | 用于开发测试 |
| 生产环境 | `https://posapi.pos-Pal.com` | 正式对接 |

**联调检查清单：**
- [ ] 获取API密钥和签名密钥
- [ ] 确认Webhook回调地址可访问
- [ ] 测试签名验证流程
- [ ] 测试订单支付Webhook接收
- [ ] 测试积分增减接口
- [ ] 模拟退款Webhook接收
- [ ] 验证NBC积分正确发放与扣回

**银豹技术支持：**
- 技术对接人：[待定]
- 技术支持邮箱：tech@pos-Pal.com
- 技术支持电话：400-xxx-xxxx

---

*文档版本：v1.0 | 最后更新：2026-05-30*
