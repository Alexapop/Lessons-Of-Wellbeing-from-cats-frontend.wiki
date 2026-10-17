# Getting Started — Frontend

This guide explains how to set up and run the **Lessons of Wellbeing from Cats** frontend locally. The application is built with Vue.js and Vite, and connects to a separate backend API.

## Requirements

Install the following:

- **Node.js 22.18+** or **24.12+**
- **npm**
- **Git**
- **Visual Studio Code** (the IDE used for this project)

Check your installed versions:

```bash
node -v
npm -v
```

## 1. Clone the repository

```bash
git clone https://github.com/Alexapop/Lessons-Of-Wellbeing-from-cats-frontend.git
cd Lessons-Of-Wellbeing-from-cats-frontend
```

Open the project folder in Visual Studio Code:

```bash
code .
```

## 2. Install dependencies

```bash
npm install
```

## 3. Configure the backend URL

By default, the frontend sends API requests to:

```text
http://localhost:8080/api/v1
```

To use a different backend URL, create a `.env` file in the frontend repository root and set:

```properties
VITE_API_URL=http://localhost:8080/api/v1
```

Restart the development server after changing `.env`. Do not put secrets in frontend environment variables; values prefixed with `VITE_` are exposed to the browser.

## 4. Run the frontend

```bash
npm run dev
```

Open the local URL shown in the terminal. Vite normally serves the app at:

```text
http://localhost:5173
```

Keep the backend running separately to use features that require API access, such as loading classes and signing in.

## 5. Run tests and build

```bash
npm run test:unit -- --run  # run unit tests once
npm run test:e2e            # run end-to-end tests
npm run build               # create a production build
npm run preview             # preview the production build locally
```

## Technologies

- **Vue.js 3** and JavaScript
- **Vite** for development and production builds
- **Vue Router** for navigation
- **Pinia** for state management
- **Axios** and Fetch API for backend requests
- **Vitest**, Vue Test Utils, and jsdom for unit tests
- **Playwright** for end-to-end tests
