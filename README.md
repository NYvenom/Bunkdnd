# Bunkdnd

A full-stack web app for listing and discovering places to stay or meet around the world. Users can publish a listing with a photo, see its location on a map, 
and review other listings. Built with Node.js, Express, MongoDB, and server-rendered EJS views, following the MVC pattern.

## Features

- **Listings:** create, view, edit, and delete listings
- **Authentication:** sign up, log in, and log out with Passport.js, with sessions stored in MongoDB
- **Authorization:** only owners can edit or delete their listings, and only authors can delete their reviews
- **Reviews:** star ratings (1–5) with comments, removed automatically when their listing is deleted
- **Maps:** locations are geocoded with the MapTiler API and shown as a marker on an interactive MapLibre map
- **Image uploads:** photos are uploaded through Multer and stored on Cloudinary
- **Search:** find a listing by its title (case-insensitive, opens the first match)
- **Validation and errors:** Joi schemas, Bootstrap form validation, a central error handler, and flash messages
- **UI:** responsive Bootstrap layout, dark mode, and a toggle that shows an "+18% GST" note on prices

## Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime and server | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Views | EJS, EJS-Mate |
| Styling | Bootstrap 5, custom CSS, Font Awesome |
| Auth and sessions | Passport (local strategy), express-session, connect-mongo |
| Validation | Joi |
| Media | Multer, Cloudinary |
| Maps | MapTiler Geocoding API, MapLibre GL JS |

## Project Structure

```
Bunkdnd/
├── app.js            # App entry point: middleware, sessions, routers
├── cloudConfig.js    # Cloudinary and upload storage setup
├── middleware.js     # Auth, ownership, and validation middleware
├── schema.js         # Joi validation schemas
├── controllers/      # Request handling for listings, reviews, users
├── models/           # Mongoose models: Listing, Review, User
├── routes/           # Express routers
├── views/            # EJS templates, layouts, and partials
├── public/           # CSS, client-side JavaScript, images
├── utils/            # ExpressError and wrapAsync helpers
└── init/             # Sample data and seeding script
```

## Getting Started

### Prerequisites

- Node.js 24 (the version pinned in `package.json` is 24.18.0)
- A MongoDB database (local or MongoDB Atlas)
- A [Cloudinary](https://cloudinary.com/) account
- A [MapTiler](https://www.maptiler.com/) API key

### Installation

```bash
git clone https://github.com/NYvenom/Bunkdnd.git
cd Bunkdnd
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
ATLASDB_URL=mongodb://127.0.0.1:27017/Bunkdnd
SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_API_KEY=your_maptiler_api_key
```

For MongoDB Atlas, replace `ATLASDB_URL` with your connection string. When `NODE_ENV` is `production`, the `.env` file is not loaded, so set these variables on your hosting platform.

`MAP_API_KEY` is also sent to the browser to load map tiles, so restrict it to your domains in the MapTiler dashboard.

### Run the App

```bash
node app.js
```

Open [http://localhost:8080/listings](http://localhost:8080/listings).

### Seed Sample Data (optional)

> **Warning:** the script deletes all existing listings in the local `Bunkdnd` database before inserting the samples.

1. Start the app and sign up to create a user.
2. Copy that user's `_id` from the `users` collection.
3. In `init/index.js`, replace the value of `obj.owner` with your `_id`.
4. Run:

```bash
node init/index.js
```

5. Stop the script with `Ctrl+C` after it prints `data was initialized`.

The script always connects to `mongodb://127.0.0.1:27017/Bunkdnd`.

## Routes

| Method | Path | Description | Access |
| --- | --- | --- | --- |
| GET | `/listings` | All listings | Public |
| GET | `/listings/search?query=` | Search by title | Public |
| GET | `/listings/new` | New listing form | Logged in |
| POST | `/listings` | Create a listing | Logged in |
| GET | `/listings/:id` | Listing details | Public |
| GET | `/listings/:id/edit` | Edit form | Owner |
| PUT | `/listings/:id` | Update a listing | Owner |
| DELETE | `/listings/:id` | Delete a listing | Owner |
| POST | `/listings/:id/reviews` | Add a review | Logged in |
| DELETE | `/listings/:id/reviews/:reviewId` | Delete a review | Review author |
| GET, POST | `/signup` | Register | Public |
| GET, POST | `/login` | Log in | Public |
| GET | `/logout` | Log out | Public |

## Roadmap

- Category filters (the icons are currently placeholders)
- Search by location and country, with multiple results
- Geospatial "listings near me" search
- Booking flow
- Privacy and Terms pages

## Author

[NYvenom](https://github.com/NYvenom)
