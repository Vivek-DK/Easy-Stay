# Easy Stay

An Airbnb-style web app for finding, booking and listing holiday homes. Guests can search and filter homes and book a stay, and hosts can add their own property.

This is a front-end project. It runs on sample listings and a simulated login, with no backend or payments.

**Live site:** [viv-easystay.netlify.app](https://viv-easystay.netlify.app/)

![Search page showing three holiday homes with prices and ratings](screenshots/search.png)

## Contents

- [Features](#features)
- [Try it](#try-it)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Pages](#pages)
- [Current limits](#current-limits)
- [Project structure](#project-structure)
- [Author](#author)

## Features

**Guests**

- Search by city or country and number of guests
- Filter by price, property type and amenities
- Switch between grid and list views
- View photos, amenities and details for each home
- Choose dates and see the total price before booking
- See all bookings in the dashboard

**Hosts**

- Add a property with its price, details, amenities and image links
- View and delete their own listings
- See how many listings and bookings they have, and their average rating

## Try it

1. Open the [live site](https://viv-easystay.netlify.app/) and select **Log In**.
2. Enter any email and password. Nothing is sent to a server.
3. Open a home, choose your dates and select **Book Now**.
4. The booking appears in your dashboard.

Every login uses the same demo account, which already owns one sample property.

## Screenshots

### Property page with price summary

![Property page with photos, dates and the total price for three nights](screenshots/property.png)

### Dashboard

![Dashboard showing one confirmed booking](screenshots/dashboard.png)

## How it works

| Part | How it is handled |
| --- | --- |
| Listings and bookings | Kept in React Context, starting from three sample homes |
| Login | Simulated, and saved in the browser's local storage |
| Private pages | `ProtectedRoute` sends visitors to the login page if they are not logged in |
| Total price | Number of nights multiplied by the price per night |

## Tech stack

| Area | Technologies |
| --- | --- |
| Interface | React 18, Tailwind CSS 3, Lucide icons |
| Routing | React Router 6 |
| State | React Context API |
| Dates | date-fns |
| Build | Vite 5, ESLint |
| Hosting | Netlify |

## Getting started

You need Node.js 18.18 or later. No environment variables or API keys are required.

```bash
git clone https://github.com/Vivek-DK/Easy-Stay.git
cd Easy-Stay
npm install
npm run dev
```

Then open `http://localhost:5173`.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates the production build in `dist` |
| `npm run preview` | Serves the production build locally |
| `npm run lint` | Checks the code with ESLint |

## Pages

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | Public | Home page with search and featured homes |
| `/search` | Public | Search results and filters |
| `/property/:id` | Public | Property details and booking |
| `/login` | Public | Log in |
| `/signup` | Public | Create an account |
| `/dashboard` | Logged in | Bookings and listings |
| `/host/add-property` | Logged in | Add a property |

## Current limits

- Refreshing the page clears new bookings and listings, because there is no database
- The dates in the search bar do not filter results, and bookings are not checked for overlapping dates
- The map view is a placeholder

## Project structure

```text
public/             Static files and Netlify redirects
screenshots/        README images
src/
  components/       Header, search bar, filters and property card
  context/          Login, listings, bookings and search filters
  pages/            Home, search, property, login, dashboard and add property
  types/            Shared data definitions
  App.jsx           Routes
  main.jsx          Entry point
```

## Author

**Vivek D K**, Full Stack Developer

[GitHub](https://github.com/Vivek-DK) | [LinkedIn](https://www.linkedin.com/in/vivekdk1310/) | [Email](mailto:vivek.dkrishnamurthy@gmail.com)
