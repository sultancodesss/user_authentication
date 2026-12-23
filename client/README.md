# Authentication client

## Run the application

1. Start the server in a terminal. Configure its `.env` file and run `npm start` from the `server` folder.
2. In another terminal, run `npm install` and then `npm run dev` from the `client` folder.
3. Open the local URL printed by Vite.

Vite forwards `/api` requests to `http://localhost:5000` by default. To use a different API while developing, set `server_api` in `client/.env` to the API's base URL, then restart Vite.

## Deploy separately from the API

Deploy this folder as a Render Static Site with build command `npm install && npm run build` and publish directory `dist`. Set the `VITE_API_URL` environment variable to the API's base URL (for example, `https://your-api.onrender.com`, without `/api` or a trailing slash). Vite reads this value during the build.

Set the API service's `CLIENT_URL` environment variable to this static site's origin, then redeploy the API.

## Pages

- `/register` creates an account.
- `/login` signs in and stores the JWT in browser storage.
- `/dashboard` is only shown when a token is present. The page sends that token to the server, which verifies it before returning the user's email, account ID, and join date.
- The **Log out** button removes the token. Expired or invalid tokens also return the user to the login page.
