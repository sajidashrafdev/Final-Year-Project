# MultiCraft Market — Passport.js Authentication Guide

## Overview
Aapke MultiCraft Market e-commerce platform ka authentication system ab JWT-only setup se **Passport.js** par migrate ho chuka hai, jisme yeh features shamil hain:
- Manual registration ke waqt email verification
- Google OAuth 2.0 login / account linking
- Magic link password reset (bina OTP ke)
- Gmail SMTP email delivery

---

## Quick Start

### 1. Backend `.env` Configure Karein
`backend/.env` file mein yeh environment variables set karein (aur real credentials daalein):

```env
# Database
MONGODB_URI=mongodb://localhost:27017/multiCraft_market

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d

# Email Configuration (Gmail SMTP)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_16_char_app_password_without_spaces
EMAIL_FROM=your_gmail@gmail.com

# Frontend URL (Vite dev server)
FRONTEND_URL=http://localhost:5173

# Google OAuth
GOOGLE_OAUTH_CLIENT_ID=your_client_id_from_google_console
GOOGLE_OAUTH_CLIENT_SECRET=your_client_secret_from_google_console
GOOGLE_OAUTH_CALLBACK_URL=http://localhost:5000/api/auth/google/callback