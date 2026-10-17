The frontend is a **Vue 3 single-page application**, built with **Vite**. It separates page views, reusable components, shared state, and API communication to keep the code organized by responsibility.

**Vue Router** manages navigation and route guards, **Pinia** manages authentication and bookings, and **Axios** connects the application to the backend REST API.

#### Project Structure

The main application code is organized as follows:

```
src/
├── assets/           # Shared styles
├── components/       # UI components grouped by feature
│   ├── booking/
│   ├── calendar/
│   ├── dashboard/
│   ├── home/
│   ├── layout/
│   └── lessons/
├── docs/             # Images used by the application
├── router/           # Route definitions and access guards
├── services/         # Authentication, sessions, bookings, and admin API calls
├── stores/           # Pinia stores, including authentication and bookings
├── views/            # Public pages, authentication forms, and user/admin views
├── App.vue           # Shared layout and routed content
└── main.js           # Application initialization
```