# VideoMate

VideoMate is a full-stack video sharing web app built with React, Node.js, Express and MongoDB, where users upload, watch, like, bookmark and comment on videos.

## Overview

VideoMate has a Create React App frontend (Material UI) and a separate Express API in `Backend/`. Users sign up and log in with JWT authentication, upload videos with optional thumbnails and metadata, browse a video feed, watch videos in a scrolling player, interact with likes, bookmarks and comments, and manage their uploads from a profile page. Uploaded files are stored on local disk and served by the API.

## Features

- Sign up, log in and current-user lookup with JWT authentication and bcrypt password hashing
- Video upload (video file plus optional thumbnail) with title, description, category, tags, privacy (`public`, `unlisted`, `private`), monetization and age-restriction fields, with an upload progress indicator
- Video feed on the home page and a full-screen player with scrolling between videos
- Like and unlike, bookmark and unbookmark
- Comments on videos
- Profile page listing the user's videos, with deletion (the API checks that the requester is the uploader)
- Light and dark theme switching through a theme context
- Uploaded files served statically from `/uploads`

## Screenshots

![VideoMate screenshot 1](assets/image1.png)
![VideoMate screenshot 2](assets/image2.png)
![VideoMate screenshot 3](assets/image3.png)
![VideoMate screenshot 4](assets/image4.png)
![VideoMate screenshot 5](assets/image5.png)
![VideoMate screenshot 6](assets/image6.png)
![VideoMate screenshot 7](assets/image7.png)

## Tech stack

- Frontend: React 19, React Router 7, Material UI 7, Emotion, lucide-react, Create React App (`react-scripts` 5)
- Backend: Node.js, Express 5, Mongoose 8, MongoDB
- Auth and uploads: `jsonwebtoken`, `bcryptjs`, Multer, CORS, dotenv

## Project structure

```
Backend/
  index.js         Express app entry point and MongoDB connection
  controller/      authController and videoController
  middleware/      JWT auth middleware
  models/          Mongoose models: User, Video, Comment
  routes/          auth and video routes
  uploads/         Uploaded video and thumbnail files
assets/            README screenshots
public/            Static files for the React app
src/
  App.js           Routes
  Components/      AuthPage, Navbar, StreamrInterface (feed), VideoPlayerScroller,
                   VideoUploadPage, ProfilePage, ThemeContext
```

Frontend routes: `/` feed, `/upload`, `/profile`, `/auth`, `/video/:id`.

## Prerequisites

- Node.js and npm
- A running MongoDB instance (local or hosted)

## Setup and installation

```bash
git clone https://github.com/mudassirabbas444/VideoMate.git
cd VideoMate
npm install
cd Backend
npm install
```

Create `Backend/.env`:

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Port of the API server | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/videomate` |
| `JWT_SECRET` | Secret used to sign and verify JWTs | built-in weak default, always override |

The frontend has no environment variables: it calls the API at `http://localhost:5000` (hard-coded in the components under `src/Components/`), so change those constants if you run the API elsewhere.

## Running locally

Start the API (the `Backend/package.json` has no start script, so run the entry file directly):

```bash
cd Backend
node index.js
```

Start the frontend from the repository root in a second terminal:

```bash
npm start
```

The app opens at `http://localhost:3000` and the API listens on `http://localhost:5000`. Other frontend scripts: `npm run build` creates a production build in `build/`, and `npm test` runs the Create React App test runner.

## API overview

Routes marked "auth" require `Authorization: Bearer <token>`.

| Group | Routes |
| --- | --- |
| Auth, `/api/auth` | `POST /signup`, `POST /login`, `GET /me` (auth) |
| Videos, `/api/videos` | `POST /upload` (multipart fields `video` and `thumbnail`), `GET /` (optional `?uploader=<userId>`), `GET /:id`, `DELETE /:id` (auth) |
| Interactions | `POST /:id/like`, `/:id/unlike`, `/:id/bookmark`, `/:id/unbookmark` (auth); `GET /:id/comments`; `POST /:id/comments` (auth) |
| Files | `GET /uploads/<file>` |
