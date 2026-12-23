# Authentication API

## Setup

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env`.
3. Set `JWT_SECRET` to a random secret of at least 32 characters. For example, generate one with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
4. Set `MONGODB_URI` to a running MongoDB instance.
5. Start the server with `npm start`.

The server listens on port `5000` by default. Override it with `PORT`. Login tokens expire after one hour.

## Endpoints

### `POST /api/auth/register`

Request JSON:

```json
{
  "email": "user@example.com",
  "password": "a-password-with-at-least-eight-characters"
}
```

Passwords must be at least 8 characters and no more than 72 UTF-8 bytes. They are hashed with bcrypt before storage. On success, returns `201` with the created user's ID and email. An existing email returns `409`.

### `POST /api/auth/login`

Request JSON:

```json
{
  "email": "user@example.com",
  "password": "a-password-with-at-least-eight-characters"
}
```

On success, returns `200` with a signed JWT, its expiration duration, and the user's ID and email. Invalid credentials return `401`. The token includes the user's ID in its `sub` claim and expires after one hour.

### `GET /api/auth/me`

Send the login token in the `Authorization` header as `Bearer <token>`. The server verifies the token and returns the signed-in user's ID, email, and account creation date. Missing, invalid, or expired tokens return `401`.
