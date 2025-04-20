
## 🔐 Authentication

Request must be authenticated using API keys.

- **Header**:  
  `Authorization: Bearer <api-key>`

---

## 📋 Endpoint

### 🟢 POST `/api/v1/login`

Logs a user into the system after verifying credentials and login attempt limits. Returns an access token and optionally a refresh token if configured.

#### 📦 Request Body

```json
{
  "username": "user@example.com",
  "password": "securePassword@123"
}
```

### 🔵 GET `/api/v1/login`

Logs a user in using query parameters.

#### 📦 Query Params

```
/api/v1/login?username=user@example.com&password=securePassword@123
```

| Field     | Type   | Required | Description                                                                                                                                 |
|-----------|--------|----------|---------------------------------------------------------------------------------------------------------------------------------------------|
| username  | string | Yes      | Email or username of the user                                                                                                               |
| password  | string | Yes      | User's password. Must meet the required strength if enforced (min 8 characters, 1 digit, 1 uppercase, 1 lowercase, and 1 special character). |

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "message": "Login successful."
  }
}
```

#### ❌ Error Response

```json
{
  "status": 401,
  "success": false,
  "error": [
    {
      "msg": "Username or password is incorrect"
    }
  ],
  "data": {}
}
```

---

### 🔥 Possible Errors

| Status Code          | Error Message                                                  | Description                                                           |
|----------------------|----------------------------------------------------------------|-----------------------------------------------------------------------|
| 400 Bad Request       | `invalid JSON payload`                                          | The request body could not be parsed as valid JSON                    |
| 400 Bad Request       | `invalid query parameters`                                      | The query parameters were malformed or missing                        |
| 401 Unauthorized      | `Username or password is incorrect`                             | The credentials do not match or user is not found                     |
| 403 Forbidden         | `Your account is not active. Please contact support.`           | User account is inactive                                              |
| 429 Too Many Requests | `Maximum login attempts reached. Please try again later.`       | User exceeded allowed login attempts                                  |
| 405 Method Not Allowed| `unsupported request method`                                    | A method other than GET or POST was used                              |
| 500 Internal Server Error | `internal server error`                                     | Unexpected failure such as DB errors or hashing issues               |

---

### 🎟️ Token Information

Upon successful login, tokens are returned in the response:

| Field         | Type   | Description                                                                 |
|---------------|--------|-----------------------------------------------------------------------------|
| access_token  | string | The JWT access token used for authenticating subsequent requests            |
| token_type    | string | Type of the token, typically `Bearer`                                       |
| expires_in    | int    | Time in seconds after which the access token expires (e.g., 3600 for 1 hour)|
| refresh_token | string | Optional. Used to obtain a new access token without re-authentication       |
