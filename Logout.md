

Handles the user logout process, including the validation of the refresh token, revocation of the token, and logging of the logout event.

## 🔐 Authentication

Requests must include a valid refresh token in the Authorization header.

```http
Authorization: Bearer <refresh-token>
```

---

## 📋 Endpoint

### 🔴 POST `/api/v1/logout`

#### 📦 Request Body
```json
{}
```

### 🔵 GET `/api/v1/logout`
Query Params

```
/api/v1/activate?token=eyJhbGciOiJIUzI1...
```
---

### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "message": "Logout successful"
  }
}
```


### ❌ Error Response

```json
{
  "status": 400,
  "success": false,
  "error": [
    {
      "msg": "Token is revoked or incorrect"
    }
  ],
  "data": {}
}
```

---

### ⚠️ Possible Errors

| Status Code        | Error Message                  | Description                                               |
|--------------------|--------------------------------|-----------------------------------------------------------|
| 400 Bad Request    | `Token is revoked or incorrect`| Refresh token doesn't exist or has been revoked           |
| 400 Bad Request    | `Token is incorrect or expired`| Refresh token has expired                                 |
| 500 Internal Server Error | `internal server error`     | Token retrieval failed from the database                  |
| 500 Internal Server Error | `Unable to revoke token`     | Revocation of refresh token failed                        |

---
