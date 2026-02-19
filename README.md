# Google SSO App

A Node.js application with Google Single Sign-On authentication using Passport.js.

## Setup

### 1. Create Google OAuth Credentials

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select an existing one)
3. Navigate to **APIs & Services > Credentials**
4. Click **Create Credentials > OAuth client ID**
5. Select **Web application**
6. Add `http://localhost:3000/auth/google/callback` as an **Authorized redirect URI**
7. Copy the **Client ID** and **Client Secret**

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and fill in your Google credentials:

```
GOOGLE_CLIENT_ID=your-client-id-here
GOOGLE_CLIENT_SECRET=your-client-secret-here
SESSION_SECRET=any-random-string
```

### 3. Install and Run

```bash
npm install
npm start
```

Open http://localhost:3000 and click "Sign in with Google".

## Project Structure

```
├── server.js              # Express app setup
├── config/passport.js     # Google OAuth strategy
├── routes/auth.js         # Auth routes (/auth/google, callback, logout)
├── views/
│   ├── login.ejs          # Login page
│   └── dashboard.ejs      # Authenticated user dashboard
├── public/style.css       # Styles
└── .env.example           # Environment variable template
```
