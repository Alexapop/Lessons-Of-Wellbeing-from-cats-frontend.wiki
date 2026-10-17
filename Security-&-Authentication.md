### Authentication

The frontend uses **JWT authentication** through Axios and a **Pinia authentication store** (`src/stores/auth.js`).

The login flow works as follows:

1. The user submits their email and password.
2. The frontend sends `POST /auth/login` through `src/services/authService.js`.
3. The response provides `accessToken`, `user`, and `expiresIn`.
4. The authentication store keeps the token and user data in memory and calculates the session expiration time.
5. The user is redirected to `/dashboard`, or `/admin` when their role is `ADMIN`.

The API base URL is configured through `VITE_API_URL`, with `http://localhost:8080/api/v1` as the fallback.

Protected requests explicitly include the access token in the `Authorization` header using the format `Bearer <token>`.

This approach is used for retrieving the current user through `GET /auth/me` and for protected booking and administration requests.

---

### Token Storage

The token is stored **only in memory** inside the authentication store. The frontend does not persist authentication data in `localStorage`, `sessionStorage`, or authentication cookies.

| Data | Storage | Lifetime |
|---|---|---|
| JWT access token | Pinia store, in memory | Until logout, expiration, or page reload |
| Authenticated user data and role | Pinia store, in memory | Until logout, expiration, or page reload |
| Session expiration timestamp | Internal authentication-store state | Until the session is cleared |

Reloading the page clears the authentication state, so the user must sign in again.

This implementation does not configure cookie-based authentication or Axios XSRF cookie/header handling.

---

### Session Expiration and Logout

Session expiration is managed in `src/stores/auth.js`:

- After login, a timer schedules logout using the backend’s `expiresIn` value.
- `hasValidSession()` also checks the expiration timestamp whenever the router guard runs.
- Logout clears the token, user data, expiration timestamp, and expiration timer.
- `App.vue` clears the bookings store when authentication is lost.
- If authentication is lost while viewing a protected route, the application redirects to Login.

The application does **not implement automatic token renewal**, refresh-token requests, or a queue for retrying failed requests.

The `refreshUser()` method retrieves updated profile data from `/auth/me`; it does not renew the JWT.

Logout clears the frontend session without calling a backend logout endpoint.

---

### Authorization and Route Guards

A global `beforeEach` guard in `src/router/index.js` checks the session and route metadata.

| Route metadata or condition | Behavior |
|---|---|
| `requiresAuth` and no valid session | Redirect to Login |
| `requiresAdmin` and user is not an administrator | Redirect to the user dashboard |
| `forbidsAdmin` and user is an administrator | Redirect to the admin dashboard |
| Authenticated user visits Login or Register | Redirect to the dashboard corresponding to their role |

Protected areas include:

- **User dashboard:** requires authentication.
- **Reservation form:** requires authentication and excludes administrators.
- **Admin dashboard, reservation management, and session creation/editing:** require the `ADMIN` role.

The home page, wellbeing lessons, and class calendar are publicly accessible.

> Route guards control frontend navigation. They do not replace server-side authentication and authorization for protected API requests.

---

### Registration

The registration form sends `POST /auth/register` with:

- First name and last name.
- Email address.
- Phone number.
- Address.
- Password.

After successful registration, the frontend redirects to Login. Registration does not automatically authenticate the user.

A `409 Conflict` response displays an email-already-registered message and focuses the email field.

---

### Form Validation

Login and registration validate input before sending requests.

**Login validation:**

- Email and password are required.
- Email must match the expected email format.
- Invalid submission focuses the first invalid field.

**Registration validation:**

- All registration fields are required.
- Email format is checked.
- Phone numbers must contain between 7 and 15 digits and use accepted phone-number characters.
- Phone input is limited to 20 characters; other non-password fields are limited to 255 characters.
- Passwords must contain at least 8 characters and occupy no more than 72 UTF-8 bytes.

Both forms show inline validation messages and prevent duplicate submissions while a request is running. Failed requests retain the entered values so the user can correct them.

Client-side validation provides immediate feedback; API validation remains necessary.

---

### Authentication Errors

`src/services/authService.js` converts authentication errors into user-facing messages:

| Response or failure | Frontend feedback |
|---|---|
| Login `401` | Invalid email or password |
| Login or registration `400` | Check the submitted details |
| Registration `409` | An account with this email already exists |
| No HTTP response | Unable to reach the server |
| Other authentication errors | Sign-in or account creation temporarily unavailable |

Protected profile, booking, and administration flows handle `401` responses by clearing authentication where implemented. Error handling is performed in the relevant stores and views; there is no shared response interceptor for automatic session recovery.