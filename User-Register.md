## 🔐 Authentication

Request must be authenticated using API keys.

- **Header**:  
  `Authorization: Bearer <api-key>`

---

## 📋 Endpoint

### 🟢 POST `/api/v1/register`

Registers a new user in the system.

#### 📦 Request Body

```json
{
  "username": "user@example.com",
  "password": "securePassword@123",
  "name": "User Name"
}
```
### 🔵 GET /api/v1/register
Registers a new user using query parameters

#### 📦 Query Params
```
/api/v1/register?username=user@example.com&password=Secure@123&name=User%20Name

```

| Field     | Type   | Required | Description                                                                 |
|-----------|--------|----------|-----------------------------------------------------------------------------|
| username  | string | Yes      | Email or username of the user                                               |
| password  | string | Yes      | Plaintext password. Must be at least 8 characters and contain at least one digit, one uppercase letter, one lowercase letter, and one special character. |
| name      | string | Yes      | Full name of the user                                                       |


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
