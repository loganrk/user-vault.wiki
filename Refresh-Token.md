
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
```http
EMPTY BODY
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
    "refresh_token": "new_refresh_token_here" 
  }
}


#### ❌ Error Response
```json
{
  "status": 400,
  "success": false,
  "error": [
    {
      "msg": "Token is incorrect or expired"
    }
  ],
  "data": {}
}

```

#### Possible Errors

| Status Code        | Error Message                       | Description                                           |
|--------------------|-------------------------------------|-------------------------------------------------------|
| 405 Method Not Allowed | `unsupported request method`      | A method other than GET or POST was used                |
| 400 Bad Request    | Token is revoked or incorrect       | Refresh token doesn't exist or has been revoked      |
| 400 Bad Request    | Token is incorrect or expired      | Refresh token has expired                            |
| 400 Bad Request    | Account is not active               | User account is not in active status                 |
| 500 Internal Server Error | Internal server error          | Unexpected system failure during token refresh       |
---


