## 🔐 Authentication

All requests must be authenticated using JWT tokens.

- **Header**:  
  `Authorization: Bearer <api-key>`

---

## 📋 Endpoint

### 🟢 POST `/api/v1/register`

Registers a new user in the system.

#### 📦 Request Body

```json
{
  "username": "user@example.com,
  "password": "securePassword123",
  "name": "User Name"
}
```

| Field     | Type   | Description                  |
|-----------|--------|------------------------------|
| username  | string | Email or username of user    |
| password  | string | Plaintext password           |
| name      | string | Full name of the user        |

#### ✅ Success Response

```json
{
  "status": 200,
  "success": true,
  "error": [],
  "data": {
    "message": "Account created successfully."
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
      "msg": "validation failed: username is required"
    }
  ],
  "data": {}
}
```
#### Possible Errors

| Status Code | Error Message                      | Description                                              |
|-------------|------------------------------------|----------------------------------------------------------|
| 400 Bad Request | `invalid JSON payload`             | The request body is not valid JSON                       |
| 400 Bad Request | `invalid query parameters`        | Query params could not be parsed                         |
| 400 Bad Request | `validation failed: ...`          | Required fields missing or do not meet validation rules  |
| 405 Method Not Allowed | `unsupported request method`      | A method other than GET or POST was used                |
| 409 Conflict     | `Username already exists`         | The username is already taken                            |
| 500 Internal Server Error | `Internal server error`         | Unexpected failure such as DB errors, hashing failure    |
---
