
## 🔐 Authentication

Requests must include a API Key in the Authorization header.

```http
Authorization: Bearer <api-key>
```
---

## 📋 Endpoint

### 🟢 POST `/api/v1/register`


#### 📦 Request Body

```json
{
  "token": "eyJhbGciOiJIUzI1..."
}
```
### 🔵 GET `/api/v1/activate`

Activates a user account using the activation token provided in the URL.

#### 📦 Query Params

```
/api/v1/activate?token=eyJhbGciOiJIUzI1...
```

| Field  | Type   | Required | Description                 |
|--------|--------|----------|-----------------------------|
| token  | string | Yes      | Activation token received by the user via email |

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "message": "Account has been activated successfully"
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
      "msg": "Invalid or expired token"
    }
  ],
  "data": {}
}
```

#### Possible Errors

| Status Code         | Error Message                   | Description                                                            |
|---------------------|----------------------------------|------------------------------------------------------------------------|
| 400 Bad Request      | `Invalid or expired token`       | Token is missing, malformed, already used, or expired                  |
| 400 Bad Request      | `Activation link already used`   | Token has already been used for activation                             |
| 400 Bad Request      | `Account already active`         | The account is already in active status                                |
| 400 Bad Request      | `Account is inactive`            | Account is manually deactivated or not in a valid activation state     |
| 400 Bad Request      | `Account is banned`              | Account has been restricted by an admin                                |
| 500 Internal Server Error | `Internal server error`     | Unexpected system failure during activation                            |

---
