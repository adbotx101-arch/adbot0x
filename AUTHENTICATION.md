# Authentication System Documentation

## Overview

The AdBotX application now includes a complete authentication system with signup, login, and JWT token-based session management.

## Features

- ✅ User signup with email and password
- ✅ User login with email and password
- ✅ Password hashing with bcrypt
- ✅ JWT token generation and verification
- ✅ Protected routes with authentication middleware
- ✅ Token storage in localStorage
- ✅ Automatic token inclusion in API requests

## API Endpoints

### POST `/api/auth/signup`
Create a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "John Doe" // Optional
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "name": "John Doe",
      "created_at": "2024-01-01T00:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "message": "Account created successfully"
}
```

### POST `/api/auth/login`
Login with email and password.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "name": "John Doe",
      "created_at": "2024-01-01T00:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "message": "Login successful"
}
```

### GET `/api/auth/me`
Get current user (requires authentication).

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "name": "John Doe"
    }
  }
}
```

### POST `/api/auth/logout`
Logout (requires authentication).

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT NOT NULL UNIQUE,
  password TEXT NOT NULL,
  name TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## Security Features

1. **Password Hashing**: Passwords are hashed using bcrypt with 10 salt rounds
2. **JWT Tokens**: Secure token-based authentication with 7-day expiration
3. **Token Storage**: Tokens stored in localStorage (consider httpOnly cookies for production)
4. **Protected Routes**: Middleware verifies tokens on protected endpoints

## Environment Variables

Add to `server/.env`:

```env
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

**Important**: Use a strong, random secret in production. Generate one with:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

## Frontend Usage

### Signup
```typescript
import { api, setAuthToken } from '@/lib/api';

const response = await api.signup({
  email: 'user@example.com',
  password: 'password123',
  name: 'John Doe'
});

if (response.success) {
  setAuthToken(response.data.token);
  // User is now authenticated
}
```

### Login
```typescript
const response = await api.login({
  email: 'user@example.com',
  password: 'password123'
});

if (response.success) {
  setAuthToken(response.data.token);
  // User is now authenticated
}
```

### Making Authenticated Requests
The API client automatically includes the token in requests:
```typescript
// Token is automatically added to headers
const response = await api.getCurrentUser();
```

### Logout
```typescript
import { removeAuthToken } from '@/lib/api';

await api.logout();
removeAuthToken();
// User is now logged out
```

## Protecting Routes

To protect a route, use the `authenticateToken` middleware:

```javascript
import { authenticateToken } from '../middleware/auth.js';

router.get('/protected-route', authenticateToken, async (req, res) => {
  // req.user contains the authenticated user
  res.json({ user: req.user });
});
```

## Frontend Route Protection

You can create a protected route component:

```typescript
import { useEffect, useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { api } from '@/lib/api';

const ProtectedRoute = ({ children }) => {
  const navigate = useNavigate();
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const checkAuth = async () => {
      try {
        await api.getCurrentUser();
        setIsAuthenticated(true);
      } catch (error) {
        navigate('/auth');
      } finally {
        setIsLoading(false);
      }
    };
    checkAuth();
  }, [navigate]);

  if (isLoading) return <div>Loading...</div>;
  if (!isAuthenticated) return null;
  return children;
};
```

## Installation

Install required dependencies:

```bash
cd server
npm install bcryptjs jsonwebtoken
```

## Next Steps

1. Add password reset functionality
2. Add email verification
3. Implement refresh tokens
4. Add rate limiting for auth endpoints
5. Consider using httpOnly cookies for token storage in production

