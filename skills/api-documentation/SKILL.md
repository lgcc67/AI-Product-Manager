---
name: "api-documentation"
description: "帮助理解和编写 API 文档，辅助与开发团队协作。当用户需要理解 API、编写接口文档、测试接口或评估技术方案时调用。Invoke when user asks for API understanding, API documentation, interface testing, or technical evaluation."
---

# API 文档助手

## 功能说明

本技能帮助 AI 产品经理理解 API 接口、编写接口文档，用于：
- 理解后端接口设计
- 编写和评审 API 文档
- 进行接口测试验证
- 评估技术方案可行性
- 与开发团队高效沟通

## API 基础知识

### 什么是 API
API（Application Programming Interface，应用程序接口）是不同软件系统之间交互的约定。作为产品经理，你需要理解：
- 前端如何调用后端服务
- 第三方服务如何接入
- AI 模型如何通过 API 提供服务

### 常见 API 类型
| 类型 | 说明 | 使用场景 |
|------|------|----------|
| REST API | 基于 HTTP 协议，使用 JSON 格式 | 最常用的 Web API |
| GraphQL | 灵活查询，按需获取数据 | 复杂数据关系场景 |
| WebSocket | 全双工通信，实时推送 | 即时通讯、实时数据 |
| gRPC | 高性能，基于 Protocol Buffers | 微服务内部通信 |
| SDK | 封装好的开发工具包 | 快速集成第三方服务 |

### HTTP 方法
| 方法 | 含义 | 使用场景 |
|------|------|----------|
| GET | 获取资源 | 查询数据 |
| POST | 创建资源 | 提交数据、创建记录 |
| PUT | 更新资源（完整） | 修改全部字段 |
| PATCH | 更新资源（部分） | 修改部分字段 |
| DELETE | 删除资源 | 删除记录 |

### HTTP 状态码
| 状态码 | 含义 | 说明 |
|--------|------|------|
| 200 | 成功 | 请求正常处理 |
| 201 | 已创建 | 资源创建成功 |
| 400 | 请求参数错误 | 客户端请求有误 |
| 401 | 未授权 | 需要登录或权限不足 |
| 403 | 禁止访问 | 无权限访问 |
| 404 | 资源不存在 | 请求的资源找不到 |
| 500 | 服务器内部错误 | 服务端发生异常 |
| 502 | 网关错误 | 上游服务异常 |
| 503 | 服务不可用 | 服务暂时不可用 |

## API 文档标准格式

### REST API 文档模板

```markdown
# [API 名称] 接口文档

## 接口概述
- 接口名称：
- 接口路径：
- 请求方法：GET/POST/PUT/DELETE
- 接口版本：v1
- 更新时间：

## 接口说明
描述接口的功能、使用场景和业务逻辑

## 请求参数

### 路径参数（Path Parameters）
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| | | | |

### 查询参数（Query Parameters）
| 参数名 | 类型 | 必填 | 默认值 | 说明 |
|--------|------|------|--------|------|
| | | | | |

### 请求体（Request Body）
```json
{
  "field1": "string",      // 字段说明
  "field2": 123,           // 字段说明
  "field3": true           // 字段说明
}
```

### 请求头（Headers）
| 参数名 | 必填 | 说明 |
|--------|------|------|
| Content-Type | 是 | application/json |
| Authorization | 是 | Bearer {token} |

## 响应参数

### 成功响应（200 OK）
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "12345",
    "name": "示例名称",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

### 错误响应
```json
{
  "code": 1001,
  "message": "参数错误：name 不能为空",
  "data": null
}
```

## 错误码说明
| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 0 | 成功 | - |
| 1001 | 参数错误 | 检查请求参数 |
| 1002 | 未授权 | 检查 Token 是否有效 |
| 1003 | 资源不存在 | 检查资源 ID |

## 请求示例

### cURL 示例
```bash
curl -X POST "https://api.example.com/v1/users" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-token" \
  -d '{
    "name": "张三",
    "email": "zhangsan@example.com"
  }'
```

### Python 示例
```python
import requests

url = "https://api.example.com/v1/users"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer your-token"
}
data = {
    "name": "张三",
    "email": "zhangsan@example.com"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

## 接口变更记录
| 版本 | 日期 | 变更内容 | 负责人 |
|------|------|----------|--------|
| v1.0 | | 初始版本 | |
```

## AI 产品常见 API 场景

### 场景一：AI 对话接口

```markdown
## 发送消息接口

### 接口信息
- 路径：POST /api/v1/chat/send
- 说明：向 AI 助手发送消息并获取回复

### 请求参数
```json
{
  "session_id": "sess_123456",    // 会话 ID，用于保持上下文
  "message": "你好，请介绍一下自己", // 用户消息
  "model": "gpt-4",               // 可选，指定模型
  "temperature": 0.7,             // 可选，创造性程度 (0-1)
  "stream": true                  // 可选，是否流式输出
}
```

### 响应参数（流式）
```
data: {"content": "你好"}
data: {"content": "！"}
data: {"content": "我是"}
data: {"content": "AI 助手"}
data: [DONE]
```

### 响应参数（非流式）
```json
{
  "code": 0,
  "data": {
    "message_id": "msg_789",
    "content": "你好！我是 AI 助手...",
    "tokens_used": 150,
    "finish_reason": "stop"
  }
}
```
```

### 场景二：文件上传接口

```markdown
## 上传文件接口

### 接口信息
- 路径：POST /api/v1/files/upload
- Content-Type: multipart/form-data

### 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| file | File | 是 | 文件内容 |
| type | string | 否 | 文件类型：image/document/audio |

### 响应参数
```json
{
  "code": 0,
  "data": {
    "file_id": "file_abc123",
    "file_name": "document.pdf",
    "file_size": 1024000,
    "file_url": "https://cdn.example.com/files/abc123",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```
```

### 场景三：用户认证接口

```markdown
## 用户登录接口

### 接口信息
- 路径：POST /api/v1/auth/login

### 请求参数
```json
{
  "username": "zhangsan",
  "password": "encrypted_password",
  "captcha": "a3f5"            // 图形验证码
}
```

### 响应参数
```json
{
  "code": 0,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 3600,        // Token 有效期（秒）
    "user": {
      "id": "user_123",
      "name": "张三",
      "role": "admin"
    }
  }
}
```
```

## API 测试方法

### 使用 Postman 测试
1. 创建新的请求
2. 设置请求方法和 URL
3. 配置请求头和参数
4. 发送请求并查看响应
5. 保存测试用例

### 使用 Python 测试
```python
import requests

def test_api():
    """测试 API 接口"""
    url = "https://api.example.com/v1/test"
    
    # 准备请求数据
    payload = {
        "key": "value"
    }
    
    headers = {
        "Authorization": "Bearer test-token"
    }
    
    # 发送请求
    response = requests.post(url, json=payload, headers=headers)
    
    # 验证响应
    assert response.status_code == 200
    data = response.json()
    assert data["code"] == 0
    assert "data" in data
    
    print("测试通过！")

# 运行测试
test_api()
```

## API 设计原则

### 1. 语义化设计
- URL 使用名词，不用动词
  - 正确：`GET /users` 获取用户列表
  - 错误：`GET /getUsers`
- 使用复数形式
  - 正确：`/orders`
  - 错误：`/order`

### 2. 版本控制
- URL 中包含版本号
  - 示例：`/api/v1/users`
- 或请求头中指定版本
  - 示例：`Accept-Version: v1`

### 3. 统一响应格式
```json
{
  "code": 0,          // 业务状态码
  "message": "success", // 状态描述
  "data": {}          // 业务数据
}
```

### 4. 安全性
- 使用 HTTPS
- 接口鉴权（Token、OAuth）
- 参数校验
- 限流防刷
- 敏感数据加密

## 与开发团队沟通要点

### 需求评审时
1. 明确接口的业务场景
2. 确认请求和响应的数据结构
3. 约定错误码和错误信息
4. 确定性能指标（响应时间、并发量）

### 接口评审时
1. 检查接口设计是否符合规范
2. 验证数据结构是否满足需求
3. 确认异常情况的处理方案
4. 评估接口的扩展性

### 常见问题
| 问题 | 产品经理关注点 |
|------|----------------|
| 接口响应慢 | 影响用户体验，需要优化 |
| 接口报错 | 需要友好的错误提示 |
| 数据不一致 | 需要确认数据同步机制 |
| 接口变更 | 需要评估对前端的影响 |

## 学习资源

- RESTful API 设计指南
- OpenAPI 规范（Swagger）
- Postman 官方文档
- 各云平台 API 文档（阿里云、腾讯云）
