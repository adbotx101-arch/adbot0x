# How to Start the Application

## Quick Start

You need to run TWO servers:

### 1. Backend Server (Node.js)
```bash
cd server
npm install  # Only needed first time
npm start    # or npm run dev for auto-reload
```

The backend should start on: **http://localhost:3001**

You should see:
```
🚀 AdBotX Backend Server running on port 3001
📅 Posting scheduler started
✅ Connected to SQLite database
✅ Database tables initialized
```

### 2. Frontend Server (Vite)
```bash
# In a NEW terminal window
npm install  # Only needed first time
npm run dev  # or npm start
```

The frontend should start on: **http://localhost:5173** (or similar)

## Troubleshooting "Failed to Fetch" Error

If you see "Failed to fetch" when trying to login/signup:

1. **Check if backend is running:**
   - Open http://localhost:3001/api/health in your browser
   - You should see: `{"status":"ok","timestamp":"..."}`

2. **Check backend terminal for errors:**
   - Look for any error messages in the backend terminal
   - Common issues:
     - Port 3001 already in use
     - Database errors
     - Missing dependencies

3. **Verify frontend is pointing to correct URL:**
   - Frontend expects backend at: `http://localhost:3001/api`
   - Check browser console for actual request URL

4. **Check CORS:**
   - Backend has CORS enabled, but if still having issues:
   - Make sure backend is running on port 3001
   - Make sure frontend URL matches

## Starting Both Servers in Development

Open **TWO terminal windows**:

**Terminal 1 - Backend:**
```bash
cd server
npm run dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

## Environment Variables

Make sure `server/.env` exists (or create it):
```env
JWT_SECRET=your-super-secret-jwt-key-change-in-production
PORT=3001
FRONTEND_URL=http://localhost:5173
```

## Verify Everything is Working

1. Backend health check: http://localhost:3001/api/health
2. Frontend: http://localhost:5173
3. Try signing up a new user
4. Check browser console (F12) for any errors

