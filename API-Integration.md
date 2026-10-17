The frontend communicates with the backend through services in `src/services/`.

The API base URL comes from `VITE_API_URL`, with `http://localhost:8080/api/v1` as the fallback. Each service creates its own Axios instance with a **10-second timeout**. The public session list uses the native `fetch` API.

Protected requests explicitly include `Authorization: Bearer <token>`, using the JWT held in the authentication store.

### Endpoints Consumed

All endpoints below are relative to the API base URL.

#### Authentication — `authService.js`

| Method | Endpoint | Used for | Access |
|---|---|---|---|
| POST | `/auth/register` | Create an account | Public |
| POST | `/auth/login` | Sign in and receive the token and user data | Public |
| GET | `/auth/me` | Refresh the current user's profile data | Authenticated |

Logout clears frontend state without an API request. There is no automatic token-refresh request.

#### Sessions — `sessionService.js`

| Method | Endpoint | Used for | Access |
|---|---|---|---|
| GET | `/sessions` | Load upcoming sessions in the calendar | Public |
| GET | `/sessions/{id}` | Load session details for the reservation form | Authenticated |

#### Bookings — `bookingService.js`

| Method | Endpoint | Used for | Access |
|---|---|---|---|
| POST | `/bookings` | Reserve a session | USER |
| GET | `/bookings/me` | Load the signed-in user's bookings | Authenticated, own bookings |
| DELETE | `/bookings/{id}` | Cancel a booking | Authenticated, owner only |

Cancellation updates the booking status to `CANCELLED`; it does not remove the database record.

#### Administration — `adminService.js`

| Method | Endpoint | Used for | Access |
|---|---|---|---|
| GET | `/admin/dashboard` | Load dashboard statistics | ADMIN |
| GET | `/admin/bookings` | View all bookings and associated users | ADMIN |
| GET | `/admin/session-options` | Load session-form options | ADMIN |
| GET | `/sessions/{id}` | Prefill the session-editing form | Authenticated; used by the admin view |
| POST | `/admin/sessions` | Create a session | ADMIN |
| PUT | `/admin/sessions/{id}` | Update a session | ADMIN |
| DELETE | `/admin/sessions/{id}` | Delete a session | ADMIN |

---

### Booking Request

The reservation form sends the selected session and contact details to `POST /bookings`.

Example payload:

```json
{
  "sessionId": 1,
  "name": "Elena Garcia",
  "email": "elena@example.com",
  "phone": "+34 612345678",
  "notes": "I would prefer herbal tea."
}
```

Name, email, and phone are prefilled from the authenticated user's profile. Drink preferences are required for Kombucha & Tea Lounge sessions; other categories send empty notes.

The payload does not include a user ID. The backend identifies the booking owner from the JWT.

---

### Data Mapping

Services convert backend responses into objects used by the interface.

| Backend data | Frontend representation |
|---|---|
| Category `YOGA` | `yoga` |
| Category `AYURVEDA` | `ayurveda` |
| Category `KOMBUCHA_TEA_LOUNGE` | `lounge` |
| Level enum | Readable label, such as `Gentle / Restorative` |
| `startDateTime` | Separate `date` and `startTime` values |
| Start time and `durationMinutes` | Calculated `endTime` |
| `guide` object | Guide name |
| `hosts` array | Host filter value: `mia`, `thor`, or `both` |
| Booking with nested session | Booking containing a mapped session |
| Missing booking notes | Empty string |

`toClassItem()` handles session mapping, and `toBookingItem()` handles booking mapping. Admin booking responses also retain the associated `user`.

For session creation and editing, the form sends backend category and level values, combines date and time into `startDateTime`, and converts guide and host IDs to numbers.

---

### Error Handling

Errors are handled by service helpers and the relevant stores or views.

| Situation | Frontend behavior |
|---|---|
| Network error | Displays a connection or loading error |
| `400` | Displays validation feedback and keeps form values |
| Login `401` | Displays `Invalid email or password.` |
| Protected-request `401` | Clears authentication in the implemented handlers; protected views redirect to Login |
| `403` | Booking creation displays the administrator restriction; admin loading handlers redirect to the user dashboard |
| `404` | Displays a session- or booking-not-found message |
| `409` | Displays duplicate-email, duplicate-booking, or already-cancelled feedback |
| Other errors | Displays a fallback message for the operation |

There is no shared response interceptor or automatic retry after token expiration.