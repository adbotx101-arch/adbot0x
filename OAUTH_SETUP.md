# OAuth Setup Guide for Platform Integration

This guide explains how to set up OAuth authentication for social media platforms in AdBotX.

## Overview

When users click "Connect" for a platform, they will be redirected to the platform's official login page. After authenticating, they are automatically redirected back to the app and the connection is completed.

## Setup Instructions

### 1. Create OAuth Applications

You need to create OAuth applications for each platform you want to support:

#### Facebook
1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Create a new app
3. Add "Facebook Login" product
4. Set Valid OAuth Redirect URIs: `http://localhost:3001/api/oauth/facebook/callback` (for production, use your domain)
5. Copy App ID and App Secret

#### Twitter
1. Go to [Twitter Developer Portal](https://developer.twitter.com/)
2. Create a new app
3. Enable OAuth 2.0
4. Set Callback URI: `http://localhost:3001/api/oauth/twitter/callback`
5. Copy Client ID and Client Secret

#### LinkedIn
1. Go to [LinkedIn Developers](https://www.linkedin.com/developers/)
2. Create a new app
3. Add "Sign In with LinkedIn" product
4. Set Authorized redirect URLs: `http://localhost:3001/api/oauth/linkedin/callback`
5. Copy Client ID and Client Secret

#### Instagram
1. Go to [Facebook Developers](https://developers.facebook.com/) (Instagram uses Facebook's platform)
2. Create a new app or use existing Facebook app
3. Add "Instagram Basic Display" or "Instagram Graph API" product
4. Set Valid OAuth Redirect URIs: `http://localhost:3001/api/oauth/instagram/callback`
5. Copy App ID and App Secret

### 2. Configure Environment Variables

Create a `.env` file in the `server` directory with the following variables:

```env
# Server Configuration
PORT=3001
FRONTEND_URL=http://localhost:5173

# Facebook OAuth
FACEBOOK_APP_ID=your_facebook_app_id
FACEBOOK_APP_SECRET=your_facebook_app_secret
FACEBOOK_REDIRECT_URI=http://localhost:3001/api/oauth/facebook/callback

# Twitter OAuth
TWITTER_CLIENT_ID=your_twitter_client_id
TWITTER_CLIENT_SECRET=your_twitter_client_secret
TWITTER_REDIRECT_URI=http://localhost:3001/api/oauth/twitter/callback

# LinkedIn OAuth
LINKEDIN_CLIENT_ID=your_linkedin_client_id
LINKEDIN_CLIENT_SECRET=your_linkedin_client_secret
LINKEDIN_REDIRECT_URI=http://localhost:3001/api/oauth/linkedin/callback

# Instagram OAuth
INSTAGRAM_CLIENT_ID=your_instagram_client_id
INSTAGRAM_CLIENT_SECRET=your_instagram_client_secret
INSTAGRAM_REDIRECT_URI=http://localhost:3001/api/oauth/instagram/callback
```

### 3. Production Setup

For production, update:
- All redirect URIs to use your production domain
- `FRONTEND_URL` to your production frontend URL
- Ensure HTTPS is used for all OAuth callbacks

### 4. How It Works

1. User clicks "Connect" on a platform
2. Backend generates OAuth URL with proper scopes
3. User is redirected to platform's login page
4. User authenticates with platform
5. Platform redirects back to `/api/oauth/{platform}/callback`
6. Backend exchanges authorization code for access token
7. Access token is stored in database
8. User is redirected back to frontend with success message

### 5. Fallback to Manual Authentication

If OAuth credentials are not configured, the app will automatically fall back to manual authentication (username/password or access token input).

## Security Notes

- Never commit `.env` file to version control
- Use environment variables for all sensitive credentials
- In production, use HTTPS for all OAuth redirects
- Store refresh tokens securely
- Implement proper token refresh logic for expired tokens

## Troubleshooting

### OAuth Not Working
- Verify all environment variables are set correctly
- Check redirect URIs match exactly (including http/https and trailing slashes)
- Ensure OAuth app has required permissions/scopes
- Check server logs for detailed error messages

### Token Exchange Fails
- Verify client ID and secret are correct
- Check that redirect URI matches exactly
- Ensure authorization code hasn't expired (usually expires in 10 minutes)

