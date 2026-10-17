### Roles and Routes

The frontend distinguishes visitors without a session from authenticated users with the `USER` or `ADMIN` role.

Routes use `requiresAuth`, `requiresAdmin`, and `forbidsAdmin` metadata in `src/router/index.js`.

| Route | Access | Purpose |
|---|---|---|
| `/` | Everyone | Home page |
| `/wellbeing-lessons` | Everyone | Lessons inspired by Mia and Thor |
| `/class-calendar` | Everyone | Browse sessions |
| `/login` | Guests | Sign in |
| `/register` | Guests | Create an account |
| `/dashboard` | USER, ADMIN | Profile and personal bookings |
| `/class-calendar/:id/reserve` | USER | Reserve a session |
| `/admin` | ADMIN | Administration overview |
| `/admin/reservations` | ADMIN | View all reservations |
| `/admin/sessions/new` | ADMIN | Create a session |
| `/admin/sessions/:id/edit` | ADMIN | Edit a session |

Guests accessing protected routes are redirected to Login. Authenticated users visiting Login or Register are redirected to their role's dashboard. Administrators cannot access the reservation form.

> Route guards control navigation; the backend enforces API authorization.

---

### User Flows

Visitors can explore the public pages and calendar. Registration leads to Login. After signing in, members can book sessions and manage their bookings, while administrators manage sessions and review reservations.

```mermaid
flowchart TD
    A[Visitor] --> B[Explore home, lessons, and calendar]
    B --> C[Login]
    B --> D[Register]
    D --> C
    C --> E{Authenticated role}

    E -->|USER| F[User dashboard]
    F --> G[Browse calendar and select a session]
    G --> H[Complete reservation form]
    H --> I[Submit valid booking]
    I --> J[Dashboard with booking confirmation]
    J --> K[View or cancel own bookings]

    E -->|ADMIN| L[Admin dashboard]
    L --> M[View all reservations]
    L --> N[Create a session]
    L --> O[Open calendar]
    O --> P[Edit or delete a session]
```

The reservation form prefills the member's name, email, and phone number. Kombucha & Tea Lounge reservations also require drink preferences. Successful cancellation updates the booking status to `CANCELLED`.

---

### Data Model

The frontend consumes backend JSON responses and maps them into objects used by the interface.

| Data | Main fields | Frontend use |
|---|---|---|
| User | `id`, `firstName`, `lastName`, `email`, `phoneNumber`, `address`, `role` | Profile, access checks, and reservation prefilling |
| Authentication state | `accessToken`, `user`, `expiresAt` | In-memory session management |
| Session | `id`, `title`, `category`, `host`, `guide`, `level`, `date`, `startTime`, `endTime`, `duration`, `location`, `description`, `drinks` | Calendar cards and reservation details |
| Booking | `id`, `status`, `notes`, `createdAt`, `session` | Personal bookings and cancellation |
| Admin booking | Booking fields plus `user` | Reservation management |
| Admin summary | `totalSessions`, `upcomingSessions`, `confirmedReservations`, `cancelledReservations`, `registeredUsers` | Dashboard statistics |

`toClassItem()` converts backend session responses into display-ready objects. `toBookingItem()` embeds the mapped session inside each booking.

Authentication and personal bookings are managed in Pinia. Persistent records and relationships are managed by the backend.