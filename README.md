# Wanderlust

A full-stack Airbnb-style listings application built with Node.js, Express, MongoDB, and server-rendered EJS views.

**Live site:** https://web-development-project-xv5l.onrender.com/listings

## What this is

A CRUD web app for property listings: users can sign up, log in, create/edit/delete listings with an uploaded image, browse listings by category, and leave reviews on listings they don't own. Built as a full-stack project covering authentication, authorization, file uploads, and MVC structure in Express.

## Features

- **Listings** — full CRUD (create, read, update, delete), each with a title, description, price, location, country, category, and an uploaded image
- **Categories** — listings can be filtered by type (trending, rooms, iconic cities, mountains, castles, pools, camping, farms, arctic, domes, boats)
- **Reviews** — logged-in users can leave a review on a listing; only the review's author can delete it
- **Authentication** — signup/login/logout via Passport.js local strategy, with hashed credentials (`passport-local-mongoose`)
- **Authorization** — only a listing's owner can edit or delete it; only a review's author can delete it (enforced server-side via middleware, not just hidden in the UI)
- **Image uploads** — listing images are uploaded via Multer and stored on Cloudinary, not on the server's filesystem
- **Session persistence** — sessions stored in MongoDB via `connect-mongo`, so logins survive server restarts
- **Flash messages** — success/error feedback after actions (login, create, delete, unauthorized attempts) via `connect-flash`
- **Server-side validation** — request bodies validated against Joi schemas before hitting the database
- **Custom error handling** — a centralized Express error handler renders a dedicated error page instead of leaking stack traces

## Stack

- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose (schemas for Listing, Review, User)
- **Views:** EJS with `ejs-mate` for layout support
- **Auth:** Passport.js (local strategy) + `passport-local-mongoose`
- **File storage:** Multer + Cloudinary (`multer-storage-cloudinary`)
- **Sessions:** `express-session` + `connect-mongo`
- **Validation:** Joi
- **Deployment:** Render

## Structure

```
├── app.js                 # entry point: middleware, session/auth setup, route mounting
├── models/                 # Mongoose schemas: listing.js, review.js, user.js
├── controllers/             # route handler logic, separated from route definitions
├── routes/                  # Express routers: listing.js, review.js, user.js
├── middleware.js            # isLoggedIn, isOwner, isReviewAuthor, validateListing, validateReview
├── schema.js                 # Joi validation schemas
├── cloudConfig.js            # Cloudinary + Multer storage config
├── utils/                    # ExpressError, wrapAsync (async error-handling wrapper)
├── views/                    # EJS templates (listings, users, shared includes/layout)
├── public/                   # client-side CSS and JS
└── init/                     # database seed script and seed data
```

## Environment variables

Requires a `.env` file (not committed) with at minimum:

```
ATLASDB_URL=<your MongoDB Atlas connection string>
SECRET=<session/cookie secret>
CLOUDINARY_CLOUD_NAME=<cloudinary cloud name>
CLOUDINARY_KEY=<cloudinary API key>
CLOUDINARY_SECRET=<cloudinary API secret>
```

## Running locally

```bash
npm install
npm run dev   # or: node app.js
```

Server runs on `http://localhost:8080`.

## Known limitations

- No test suite (`npm test` is a placeholder).
- No pagination on the listings index — all listings load on one page.
- No rate limiting or CSRF protection currently implemented.
