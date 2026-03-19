# MathsBuddy 🧮

> Class 10 Maths Formula Chatbot — powered by Claude AI

## Project Structure

```
mathsbuddy/
├── index.html        # Frontend (calls /api/chat — no API key in browser)
├── api/
│   └── chat.js       # Vercel serverless function (keeps API key secret)
├── vercel.json       # Vercel routing config
└── README.md
```

## Deploy to Vercel (3 steps)

### 1. Install Vercel CLI & login
```bash
npm install -g vercel
vercel login
```

### 2. Deploy
```bash
cd mathsbuddy
vercel --prod
```

### 3. Add your Anthropic API key as an Environment Variable
After deploying, go to:
**Vercel Dashboard → Your Project → Settings → Environment Variables**

Add:
- **Name:** `ANTHROPIC_API_KEY`
- **Value:** `sk-ant-...` (your key from console.anthropic.com)
- **Environment:** Production ✅

Then redeploy:
```bash
vercel --prod
```

That's it — your chatbot is live and your API key is secure! 🎉

## Why this is secure
- The browser calls `/api/chat` (your own backend)
- `/api/chat` reads `ANTHROPIC_API_KEY` from Vercel's environment (never sent to browser)
- Users cannot see or steal your API key
# mathchatbot
