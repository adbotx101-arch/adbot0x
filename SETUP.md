# AdBotX Setup Guide

Complete setup guide for AdBotX SEO automation platform with automatic posting.

## Project Structure

```
adbotx-growth-hub-main/
├── server/              # Backend API server
│   ├── src/
│   │   ├── index.js           # Main server file
│   │   ├── database/          # Database setup
│   │   ├── routes/            # API routes
│   │   └── services/          # Business logic (posting service)
│   └── package.json
├── src/                 # Frontend React application
│   ├── pages/          # Page components
│   ├── components/     # UI components
│   └── lib/            # Utilities and API client
└── package.json        # Frontend dependencies
```

## Setup Instructions

### 1. Backend Setup

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# The database will be automatically created on first run
# Database file will be at: server/data/adbotx.db

# Start the backend server
npm run dev
```

The backend server will run on `http://localhost:3001`

### 2. Frontend Setup

```bash
# From the root directory
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:3001/api" > .env

# Start the frontend development server
npm run dev
```

The frontend will run on `http://localhost:8080`

## Features

### ✅ Automatic Posting
- Schedule posts for future publishing
- Automatic posting service runs every minute
- Supports multiple platforms simultaneously

### ✅ URL Requirement for SEO
- All posts must include a URL
- URL validation ensures valid links
- Essential for SEO optimization

### ✅ Multi-Platform Support
- Facebook
- Twitter
- LinkedIn
- Instagram

### ✅ Post Management
- Create and save content
- Schedule posts with date/time
- View scheduled and posted content
- Delete scheduled posts

### ✅ Platform Integration
- Connect social media accounts
- View connection status
- Automatic posting to connected platforms

## API Endpoints

### Posts
- `POST /api/posts` - Create post (requires URL)
- `GET /api/posts` - List all posts
- `GET /api/posts/:id` - Get single post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post

### Scheduler
- `POST /api/scheduler` - Schedule post (requires URL and platforms)
- `GET /api/scheduler` - List scheduled posts
- `GET /api/scheduler/upcoming` - Get upcoming posts (24h)
- `PUT /api/scheduler/:id` - Update scheduled post
- `DELETE /api/scheduler/:id` - Delete scheduled post

### Platforms
- `GET /api/platforms` - List platform connections
- `POST /api/platforms/connect` - Connect platform
- `POST /api/platforms/:platform/disconnect` - Disconnect platform
- `GET /api/platforms/:platform/status` - Get platform status

## Database Schema

- `posts` - Content posts with URLs
- `scheduled_posts` - Scheduled posts with URLs and platforms
- `platform_connections` - Platform API tokens
- `posting_logs` - Posting history and logs

## Usage

1. **Create Content**: Use the Content Creation page to generate AI content
2. **Save with URL**: All content must include a URL when saving
3. **Connect Platforms**: Connect your social media accounts
4. **Schedule Posts**: Schedule posts with URL, content, and platforms
5. **Automatic Posting**: The backend automatically posts scheduled content

## Production Deployment

### Backend
1. Set environment variables in `.env`
2. Use a production database (PostgreSQL, MySQL)
3. Set up platform API credentials
4. Deploy to cloud service (Heroku, AWS, etc.)

### Frontend
1. Set `VITE_API_URL` to production API URL
2. Build: `npm run build`
3. Deploy `dist/` folder to static hosting

## Notes

- The posting service currently uses placeholder functions - replace with actual platform API calls
- Platform OAuth flow needs to be implemented for production
- Database uses SQLite for development - use production database for production

