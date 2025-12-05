# Quick Fix for "Failed to Fetch" Error

## Problem
The "failed to fetch" error means the frontend cannot connect to the backend server.

## Solution

### Step 1: Start the Backend Server

Open a terminal and run:

```bash
cd server
npm install  # Only if you haven't installed dependencies yet
npm start
```

**OR for development with auto-reload:**

```bash
cd server
npm run dev
```

You should see:
```
🚀 AdBotX Backend Server running on port 3001
📅 Posting scheduler started
✅ Connected to SQLite database
✅ Database tables initialized
```

### Step 2: Verify Backend is Running

Open your browser and go to:
**http://localhost:3001/api/health**

You should see:
```json
{"status":"ok","timestamp":"2024-01-01T00:00:00.000Z"}
```

If you see this, the backend is running correctly!

### Step 3: Start Frontend (if not already running)

In a **NEW terminal window**, run:

```bash
npm run dev
```

### Step 4: Try Login/Signup Again

Now go to your frontend (usually http://localhost:5173) and try to sign up or login again.

## Common Issues

### Issue: Port 3001 already in use
**Fix:** Kill the process using port 3001 or change the port in `server/.env`:
```env
PORT=3002
```
Then update frontend `VITE_API_URL` to match.

### Issue: Database errors
**Fix:** Make sure the `server/data` directory exists and has write permissions.

### Issue: Still getting "failed to fetch"
**Fix:**
1. Check browser console (F12) for actual error
2. Make sure backend terminal shows no errors
3. Verify backend URL matches in frontend (default: http://localhost:3001/api)

## Quick Test

Run this in your browser console while on the frontend:
```javascript
fetch('http://localhost:3001/api/health')
  .then(r => r.json())
  .then(console.log)
  .catch(console.error)
```

If this fails, the backend is not running or not accessible.

