Resends the activation email to the user if the account is still pending activation.

## 🔐 Authentication

Requests must include a API Key in the Authorization header.

```http
Authorization: Bearer <api-key>
```
---

## 📋 Endpoint

### 🟢 POST `/api/v1/resend-activation`

#### 📦 Request Body

```json
{
  "username": "user@example.com"
}
```


### 🔵 GET `/api/v1/resend-activation`

#### 📦 Query Params
```

/api/v1/resend-activation`?username=user@example.com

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
    "message": "Please check your email to activate your account"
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

#### ⚠️ Possible Errors

| Status Code | Error Message                | Description                                                  |
|-------------|------------------------------|--------------------------------------------------------------|
| 400 Bad Request | `Username is incorrect`      | The username does not match any user                         |
| 400 Bad Request | `Account already active`     | The account is already activated                             |
| 400 Bad Request | `Account is inactive`        | The account has been deactivated                             |
| 400 Bad Request | `Account is banned`          | The account is banned                                        |
| 500 Internal Server Error | `Internal server error`   | Unexpected failure such as DB, token generation, or email issues |
