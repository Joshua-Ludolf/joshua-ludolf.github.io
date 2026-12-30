# Railway Deployment Guide for AI Avatar Agent

This guide explains how to deploy your AI avatar backend to Railway and connect it to your GitHub Pages frontend.

## Overview

- **Frontend**: Vue.js SPA on GitHub Pages (static, no backend needed)
- **Backend**: Python avatar-agent on Railway (handles OpenRouter API, LiveKit tokens, TTS)
- **Connection**: Frontend calls Railway URL via `/api/token` endpoint

## Step 1: Push Code to GitHub

Make sure your `avatar-agent` folder is in a GitHub repository.

## Step 2: Create Railway Project

1. Go to [railway.app](https://railway.app) and sign up/in
2. Click "New Project" → "Deploy from GitHub"
3. Select your repository containing the `avatar-agent` folder
4. Railway will auto-detect it's a Python project

## Step 3: Configure Environment Variables

In your Railway dashboard, go to the project variables and add:

```
OPENROUTER_API_KEY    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
LIVEKIT_URL           wss://portfolio-kfkhut3e.livekit.cloud
LIVEKIT_API_KEY       APIU5vdjDnhFUc6
LIVEKIT_API_SECRET    4VoAe1BFpRIIwiebpWyrHesbVvtysuDnnZhKnhMXjLLB
SYNTHESIA_API_KEY     fee5d7ab156f7d4e9c3ced8fbdf3f348
NVIDIA_API_KEY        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
AVATAR_CHAT_ORIGIN    https://joshua-ludolf.github.io
```

## Step 4: Get Railway URL

Railway will automatically give your service a URL, typically:
```
https://your-project.up.railway.app
```

**Important**: Railway assigns a random URL each time you deploy. Save this URL.

## Step 5: Update Frontend Configuration

In your Vue.js project's `frontend.html` (or wherever you have the connect logic), update the token endpoint:

**Line 197 (approximately):**

```javascript
// Change FROM:
const response = await fetch('/api/token', {

// Change TO:
const response = await fetch('https://your-railway-url.up.railway.app/api/token',
```

## Step 6: Deploy Frontend to GitHub Pages

1. In your main Vue.js project root:
   ```bash
   npm run build
   ```
2. Publish the `dist/` folder to GitHub Pages:
   - Use the `vite-plugin-gh-pages` plugin, or
   - Manually push `dist/` to the `gh-pages` branch, or
   - Configure GitHub Pages settings to serve from `dist/`

## Step 7: Test

1. Visit your GitHub Pages site
2. Click "Connect to Avatar"
3. It should connect to your Railway-deployed Python agent
4. Try asking: "What's Joshua's education background?"

## Troubleshooting

### Common Issues:

1. **Connection fails**: Check that the Railway URL in `frontend.html` is correct
2. **API key errors**: Ensure all env vars are set in Railway dashboard
3. **Process crashes**: Railway logs will show - check the "Logs" tab
4. **Timeouts**: The OpenRouter API may take a few seconds on first request

### Need a Custom URL?

Railway allows you to set a custom domain:
1. In Railway dashboard → "Settings" → "Add Custom Domain"
2. Follow the DNS verification steps
3. Update `frontend.html` with your custom domain URL

## Quick Commands

```bash
# From avatar-agent directory
railway init        # Initialize Railway project
railway up          # Deploy to Railway
railway variables # Manage env vars
```

## File Structure

Your `avatar-agent` should contain:
- `production.py` - starts both chat_api.py and agent.py
- `chat_api.py` - handles OpenRouter API calls
- `agent.py` - LiveKit agent with OpenRouter LLM
- `.env` - local development variables (not needed on Railway after step 3)
- `pyproject.toml` - Python project config
- `requirements.txt` / `uv.lock` - dependencies