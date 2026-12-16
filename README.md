# Eventora — Responsive Event Management Website

Eventora is a front-end academic project built with **HTML5, CSS3 and vanilla JavaScript**. It demonstrates event discovery and browser-side event registration.

## Project links

- GitHub repository: https://github.com/Subhendu-kd/eventora-event-management
- Live website: Deployment is being configured; the verified public URL will be added here after the hosting service finishes publishing the site.

## Features

- Responsive homepage with event cards and event information
- Keyword search across event title, category, venue and description
- Category filters: Music, Technology, Art, Food, Wellness and Business
- Event detail dialog
- Registration form for full name, email, phone number and attendee count
- JavaScript input validation and confirmation dialog
- Registration records saved in browser localStorage
- Light/dark theme toggle with saved preference

## Project files

| File | Purpose |
|---|---|
| `index.html` | Page structure, event discovery area, dialogs and registration form |
| `styles.css` | Visual design, responsive layouts and theme styles |
| `script.js` | Sample event data, search, filters, form validation and browser storage |
| `README.md` | Project overview, setup instructions and implementation notes |

## Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

Alternatively, start a local web server from the project folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

No package installation, build command or framework is required. This is a static website. Event photographs are loaded from Unsplash URLs, so an internet connection is needed to display them.

## Implementation

The website uses semantic HTML for page structure and forms, CSS Grid/Flexbox and media queries for responsive presentation, and vanilla JavaScript for rendering event cards, searching, category filtering, opening event details, validating registration fields, and managing theme and registration preferences with localStorage.

The sample event catalogue is defined in the JavaScript file. Search matches the event title, category, venue and description. Registration validates the entered name, email and phone number and requires confirmation of the details before saving a record in the current browser.

## Data and privacy limitations

This is a front-end demonstration, not a production ticketing service. Registration data is stored only in the current browser under the localStorage key `eventoraRegistrations`. Data is not transmitted to a server, organiser, database or email service. Do not enter real personal information. Browser localStorage is not a secure database.

## Possible production improvements

A production system would require a secure backend and database, server-side validation, organiser authentication, privacy and retention controls, email notifications, payment integration and ticket management.
