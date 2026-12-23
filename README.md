# Authentication App

A MERN authentication app with an Express and MongoDB server and a React client. Users can register, sign in, view their account dashboard, and log out.

## Requirements

- Node.js and npm
- A running MongoDB database

## Run the app

### 1. Start the server

Open a terminal in the project folder:

```bash
cd server
npm install
cp .env.example .env
```

Edit `server/.env` and set `MONGODB_URI` to your MongoDB connection string. Set `JWT_SECRET` to a random secret of at least 32 characters. Then start the API:

```bash
npm start
```

The server uses port `5000` by default.

### 2. Start the client

Open a second terminal in the project folder:

```bash
cd client
npm install
npm run dev
```

Open the local URL printed by Vite. The client forwards API requests to `http://localhost:5000` by default. If needed, set `server_api` in the client's `.env` file to the server's base URL, then restart Vite.

## Deploy to Render

Deploy the API and client as separate services:

1. Create a **Web Service** with root directory `server`, build command `npm install`, and start command `npm start`. Set `MONGODB_URI`, `JWT_SECRET`, and `CLIENT_URL` in its environment. `CLIENT_URL` is the origin of the client Static Site.
2. Create a **Static Site** with root directory `client`, build command `npm install && npm run build`, and publish directory `dist`. Set `VITE_API_URL` to the API service's base URL, without `/api` or a trailing slash. Add a rewrite rule from `/*` to `/index.html` so React Router paths such as `/register` load correctly.
3. Redeploy both services after setting their environment variables. Open the Static Site URL to use the app; the API service URL is not the client website.

## Authentication features

- **Register:** `POST /api/auth/register` stores the email and a bcrypt-hashed password.
- **Login:** `POST /api/auth/login` checks the email and password, then returns a JWT that expires after one hour.
- **Protected dashboard:** The client sends the JWT to `GET /api/auth/me`. The server verifies it before returning the user's email, account ID, and account creation date.
- **Logout:** The client removes the saved JWT. Invalid or expired tokens are rejected by the server.

See [server/README.md](./server/README.md) for request examples and API response details, and [client/README.md](./client/README.md) for client routing details.
