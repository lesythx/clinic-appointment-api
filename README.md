## Authentication

This API uses simple bearer token authentication to protect appointment endpoints.

**Login**
- `POST /login` — public endpoint, accepts username/password and returns the access token.

**Protected Endpoints** (require `Authorization: Bearer clinic-secret-token`)
- `GET /me`
- `GET /appointments`
- `GET /appointments/{appointment_id}`
- `POST /appointments`
- `PUT /appointments/{appointment_id}`
- `DELETE /appointments/{appointment_id}`

**Educational Limitation**
This setup uses a single hardcoded username, password, and token for learning purposes only. It has no password hashing, no token expiration, no database-backed users, and no HTTPS. A production system would require all of these plus proper access control.

**Logout**

There is no real logout endpoint in this API because the server doesn't track sessions. Instead, it only checks whether a token matches a known valid value. Since the token isn't stored anywhere server-side, there's nothing to "invalidate", the client only simply discards the token, but the token itself would still technically work if presented again.

In a production system, logout is typically handled in one of these ways:

- **Token expiration**: tokens (e.g. JWTs) are issued with a short lifespan, so even without an explicit logout they stop working automatically.
- **Server-side token revocation**: tokens are tracked in a database or cache (e.g. Redis), and logout deletes or blacklists the token so it's rejected on future requests.
- **Refresh token rotation**: short-lived access tokens paired with refresh tokens that can be revoked individually, forcing re-authentication.