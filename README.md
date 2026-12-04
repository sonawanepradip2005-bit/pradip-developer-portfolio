# Pradip Sonawane — Developer Portfolio

A responsive portfolio website with an Express API, MongoDB contact inbox, project manager, and optional Resend email notifications.

## Features
- Existing portfolio design and embedded profile/resume assets, refreshed with a charcoal/orange theme and motion effects
- Contact form saves messages to MongoDB
- Admin dashboard at `/admin` to read/delete messages and add/edit/delete public projects
- Email alerts for new contact messages and project changes (Resend; optional until configured)
- Native PDF resume download

## Run locally
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and fill the required values.
4. Run `npm start` and open `http://localhost:10000`.
5. Open `/admin` to sign in using `ADMIN_PASSWORD`.

## Environment variables
Required: `MONGODB_URI`, `JWT_SECRET`, `ADMIN_PASSWORD`. `ADMIN_EMAIL` defaults to the portfolio email.
Optional notifications: `RESEND_API_KEY` and `EMAIL_FROM`. The sender address/domain must be verified in Resend. Without those optional settings, messages and project updates still save in MongoDB, but notification emails are skipped.

## Deploy on Render
Create a Node web service from this repository with build command `npm install` and start command `npm start`. Add the required environment variables in the Render Dashboard. Never commit `.env` or secrets. Use MongoDB Atlas for `MONGODB_URI`.
