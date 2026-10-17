
The frontend is tested on two levels:

- **Unit and component tests** with [Vitest](https://vitest.dev/) and [Vue Test Utils](https://test-utils.vuejs.org/), running in a `jsdom` environment.
- **End-to-end (E2E) tests** with [Playwright](https://playwright.dev/), running the real application in Chromium.

## Summary

| Test type | Tool | Files | Tests | Result |
| --- | --- | --- | --- | --- |
| Unit / component | Vitest + Vue Test Utils | 11 | **60** | ✅ All passing |
| End-to-end | Playwright (Chromium) | 9 | **34** | ✅ All passing |
| **Total** | | **20** | **94** | ✅ |


The E2E tests mock the backend responses with Playwright (`page.route`), so the backend does not need to be running.

## Unit and component tests

| Area | File | Tests | What is covered |
| --- | --- | --- | --- |
| Booking | `components/booking/ReservationForm.spec.js` | 12 | Loading the session, pre-filled name/email/phone, field validation, mandatory notes for Kombucha/Tea, disabled **Confirm Booking** button, sending the booking, redirect to the dashboard, error and 401 handling |
| Calendar | `components/calendar/ClassCalendarHero.spec.js` | 3 | Calendar hero content |
| Calendar | `components/calendar/ClassCalendarSection.spec.js` | 4 | Category and host filters read from the URL |
| Dashboard | `components/dashboard/BookingCard.spec.js` | 6 | Status, notes, date, time, host and location; **Cancel Booking** only for confirmed bookings; cancelled style |
| Home | `components/home/HomeButtons.spec.js` | 4 | Home page buttons and links |
| Lessons | `components/lessons/LessonCard.spec.js` | 2 | Wellbeing lesson cards |
| Services | `services/bookingService.spec.js` | 4 | Error messages for booking and cancelling, mapping of the backend response |
| Services | `services/sessionService.spec.js` | 5 | Mapping sessions to the calendar format, loading sessions, error messages |
| Store | `stores/auth.spec.js` | 8 | Login and logout, in-memory token, token expiry, user/admin role detection |
| Views | `views/AdminDashboardView.spec.js` | 4 | Admin overview, redirect when the user is not an admin, errors, logout |
| Views | `views/DashboardView.spec.js` | 8 | User profile, list of reservations, cancelling a booking, empty and error states, logout |

### Unit test results

<img width="935" height="371" alt="image" src="https://github.com/user-attachments/assets/18913097-46e3-41b4-8ee1-bbe59020b884" />



## End-to-end tests

| Area | File | Tests | What is covered |
| --- | --- | --- | --- |
| Authentication | `views/auth.spec.js` | 7 | Login and logout, header updates, dashboard access, **admin login redirects to `/admin`**, a regular user cannot open the admin dashboard, invalid credentials, in-memory token after reload, token expiry, network errors |
| Registration | `views/register.spec.js` | 3 | Registration form, validation and redirect to login |
| Calendar | `components/calendar/calendar.spec.js` | 6 | Filters, expanding class details (also with the keyboard on mobile), error state |
| Calendar page | `views/ClassCalendar.spec.js` | 1 | Calendar page loads |
| Home | `components/home/HeroSection.spec.js` | 1 | Hero section |
| Home | `components/home/home-buttons.spec.js` | 2 | Home page buttons |
| Layout | `components/layout/layout.spec.js` | 2 | Header and footer layout |
| Layout | `components/layout/navigation.spec.js` | 1 | Main navigation |
| Lessons | `components/lessons/LessonCard.spec.js` | 1 | Wellbeing lessons page |

### End-to-end test results

<img width="862" height="972" alt="image" src="https://github.com/user-attachments/assets/566c0745-f287-42e4-b78c-5e68bd26a644" />




### Coverage report

<img width="972" height="732" alt="image" src="https://github.com/user-attachments/assets/f3b36574-165f-4b5a-9e24-c2df06ffaea3" />


<img width="847" height="472" alt="image" src="https://github.com/user-attachments/assets/ca99a040-df29-4bc0-9ec9-191be4308349" />


