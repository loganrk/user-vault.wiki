Resets the password by sending a reset link to the registered email if the user account is active.

---

## 🔐 Authentication

Requests must include an API Key in the Authorization header.

```http
Authorization: Bearer <api-key>
```

---

## 📋 Endpoint

### 🟢 POST `/api/v1/forgot-password`

#### 📦 Request Body

```json
{
  "username": "user@example.com"
}
```

### 🔵 GET `/api/v1/forgot-password`

#### 📦 Query Params

```
/api/v1/forgot-password?username=user@example.com
```

| Field     | Type   | Required | Description                                |
|-----------|--------|----------|--------------------------------------------|
| username  | string | Yes      | The email/username associated with account |

---

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "message": "Reset link sent to your email"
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
      "msg": "Username is incorrect"
    }
  ],
  "data": {}
}
```

---

####  ⚠️ Possible Errors

| Status Code         | Error Message                   | Description                                                                 |
|---------------------|----------------------------------|-----------------------------------------------------------------------------|
| 400 Bad Request      | `Username is incorrect`         | The provided username does not exist in the system                          |
| 400 Bad Request      | `Account is inactive`           | The user account exists but is marked as inactive                           |
| 400 Bad Request      | `Account is pending`            | The account is not yet activated                                            |
| 400 Bad Request      | `Account is banned`             | The user account has been banned                                            |
| 500 Internal Server Error | `Internal server error`    | Error occurred while generating token, preparing email, or sending the email |
