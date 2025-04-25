# 🔒 Reset Password API Documentation

Resets the user's password using a valid reset token if the token is active and not expired.

---

## 🔐 Authentication

No authentication required. Reset token is used for authorization.

---

## 📋 Endpoint

### 🟢 POST `/api/v1/reset-password`

#### 📦 Request Body

```json
{
  "token": "reset-token-here",
  "password": "new_secure_password"
}
```


### 🔵 GET `/api/v1/resend-activation`

#### 📦 Query Params
```

/api/v1/resend-activation?token=token=reset-token&password=newSecurePass@123

```


| Field     | Type   | Required | Description                      |
|-----------|--------|----------|----------------------------------|
| token     | string | Yes      | Password reset token             |
| password  | string | Yes      | New password to be set           |

---

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "message": "Password has been reset successfully"
  }
}
```

#### ❌ Error Response

```json
{
  "status": 400,
  "success": false,
  "error": [
    {
      "msg": "Invalid reset link"
    }
  ],
  "data": {}
}
```


#### ⚠️ Possible Errors

| Status Code         | Error Message               | Description                                                                |
|---------------------|-----------------------------|----------------------------------------------------------------------------|
| 400 Bad Request      | `Invalid reset link`        | The token was not found or invalid                                         |
| 400 Bad Request      | `Link already used`         | The token has already been used                                            |
| 400 Bad Request      | `Link expired`              | The token has expired                                                      |
| 400 Bad Request      | `Account is not active`     | The associated user account is not active                                  |
| 500 Internal Server Error | `Internal server error` | Error occurred during token validation, password hashing, or DB updates   |
