DocTrack MVP - Ready-to-deploy repo
==================================

You've chosen defaults:
 - Admin email: tesfahuntakele35@gmail.com
 - Recipients must login (secure)
 - PWA support included
 - QR code generation supported in backend

Contents:
 - backend/  -> Express + Sequelize (Postgres or local sqlite fallback). Dockerfile included.
 - frontend/ -> PWA-ready minimal placeholder. Replace with full React for production.

Quick deploy from your phone (Render + Vercel)
---------------------------------------------
1) Create accounts:
   - Render (https://render.com) for backend + Postgres
   - Vercel (https://vercel.com) for frontend (optional)

2) Push this repo to GitHub (you can use GitHub mobile or a desktop).

3) Deploy backend on Render:
   - New -> Web Service -> Connect to GitHub repo -> branch
   - Use Dockerfile or Node build command
   - Set environment variables in Render: JWT_SECRET, DATABASE_URL (from Render Postgres), ADMIN_EMAIL
   - Trigger deploy. After deploy, note the backend URL (e.g. https://doctrack-xyz.onrender.com)

4) Deploy frontend on Vercel:
   - New Project -> Import GitHub repo -> point to frontend path
   - Set env var REACT_APP_API_BASE to your backend URL
   - Deploy. You will get a public URL you can open on your phone.

5) Add to Home Screen:
   - Open the frontend URL in Chrome/Safari on your phone -> Add to Home screen (PWA)

Local quick test (if you want no deploy):
 - On a machine with Node: `cd backend && npm install && node migrate.js && npm start`
 - Open backend API on port 4000 and use the frontend placeholder to test endpoints.

Admin login (local/migrated):
 - Email: tesfahuntakele35@gmail.com
 - Password: admin1234 (created by migrate script)

Security note:
 - Change JWT_SECRET and admin password before production. Use HTTPS and presigned S3 for file storage.