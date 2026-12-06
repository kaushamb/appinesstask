# Appiness Task — React Login & Dashboard

A React single-page app with a mock login flow, a protected dashboard and logout, built as a front-end assignment.

![React](https://img.shields.io/badge/React-16-61DAFB?logo=react&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-5-CA4245?logo=reactrouter&logoColor=white)

## Features

- **Login page** that checks the entered username and password against local JSON credentials.
- **Token-based session** stored in `localStorage`, so a logged-in user goes straight to the dashboard.
- **Dashboard** that renders user records from a JSON data file as cards.
- **Logout** route that clears the session and returns to the login page.
- Client-side routing with React Router (`/`, `/dashboard`, `/logout`).

## Tech stack

React 16 · React Router 5 · Create React App · JavaScript (ES6)

## Project structure

```
src/
├── App.js                 # Routes
├── components/
│   ├── login.js           # Login form and auth check
│   ├── dashboard.js       # User cards from JSON data
│   ├── logout.js          # Clears the session
│   └── logindata.json     # Demo credentials
└── data.json              # Dashboard data
```

## Getting started

```bash
npm install
npm start
```

Open http://localhost:3000.

---

Built by [Kaushamb Tiwari](https://github.com/kaushamb) · [LinkedIn](https://www.linkedin.com/in/kaushamb-tiwari-167004129/)
