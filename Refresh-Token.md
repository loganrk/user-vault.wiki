
# 🔄 Refresh Token API Documentation
Generates a new access token using a valid refresh token. Implements refresh token rotation when enabled.

## 🔐 Authentication

Requests must include a valid refresh token in the Authorization header.

```http
Authorization: Bearer <refresh-token>
```

---

## 📋 Endpoint

### 🟢 POST `/api/v1/register`
#### 📦 Request Body
```json
{
}
```

### 🔵 GET `/api/v1/refresh-token`

#### 📦 Request Headers

| Header          | Value Example              | Required | Description              |
|-----------------|----------------------------|----------|--------------------------|
| Authorization   | `Bearer eyJhbGciOiJIUzI1...` | Yes      | Current refresh token    |

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "access_token": "new_access_token_here",
    "refresh_token_type": "rotating|static",
    "refresh_token": "new_refresh_token_here" // Only for rotating tokens
  }
}

