
---

## 🔐 Authentication

All requests must be authenticated using JWT tokens.

- **Header**:  
  `Authorization: Bearer <your-token>`

---

## 📋 Endpoints

### 🟢 POST `/api/v1/register`

Registers a new user in the system.

#### 🔐 Authentication
No authentication required.

#### 📥 Request Headers
| Header | Value              | Description              |
|--------|--------------------|--------------------------|
| Content-Type | `application/json` | Required |
| Authorization | _Not needed_ | (Optional/Not used here) |

#### 📦 Request Body

```json
{
  "username": "loganathank1994@gmail.com",
  "password": "India@2025",
  "name": "Loganathan"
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
  "message": "User registered successfully. Please check your email to activate the account."
}
```

| Field   | Type   | Description                       |
|---------|--------|-----------------------------------|
| message | string | Confirmation of registration      |

#### ❌ Error & Status Codes

| Status Code | Description             | Example Response |
|-------------|-------------------------|------------------|
| 201 Created | Success                 | `{ "id": 1, "username": "user@example.com", "name": "User Name" }` |
| 400 Bad Request | Validation error      | `{ "error": "Username already exists" }` |
| 401 Unauthorized | Authentication failed | `{ "error": "Invalid credentials" }` |

---
