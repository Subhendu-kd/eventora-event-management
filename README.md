# Eventora — Responsive Event Management Website

Eventora is a responsive front-end event discovery and registration website built with **HTML5, CSS3 and vanilla JavaScript**. It is a student project demonstrating a clear event discovery journey from search through registration confirmation.

## Project links

- **Public GitHub repository:** https://github.com/Subhendu-kd/eventora-event-management
- **Live deployed website:** https://eventora-event-management-llc1.onrender.com

## Features

- Responsive layout for desktop, tablet and mobile screens
- Nine sample events with category, date, time, venue, image, price and description
- Keyword search across event titles, categories, venues and descriptions
- Category filtering using category chips and a select menu
- Event detail dialog
- Registration form with name, email, phone, attendee count and consent validation
- Registration confirmation dialog
- Browser localStorage for registration records and saved theme preference
- Dark/light theme toggle
- Live countdown to the featured event
- Subtle entrance and hover animations, with reduced-motion support

## Project files

| File | Purpose |
|---|---|
| `index.html` | Semantic page structure, navigation, event discovery area, dialogs and registration form |
| `styles.css` | Visual design, CSS Grid/Flexbox layouts, responsive breakpoints, theme colours and animations |
| `script.js` | Sample event data, rendering, search, category filtering, validation, localStorage and countdown |
| `README.md` | Project overview, links, local setup and implementation documentation |

## Run locally

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern browser.

Alternatively, run a local server from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. No package installation, framework or build command is required. Event photographs are loaded from Unsplash URLs, so internet access is required for those images.

## Implementation overview

HTML5 provides the page structure and semantic form controls. CSS3 supplies the layout, visual system, responsive media queries, dark-theme variables, transitions and keyframe animations. Vanilla JavaScript defines the sample event dataset, generates event cards, searches and filters events, opens detail and registration dialogs, validates form values, stores demonstration registration records and theme preference in `localStorage`, and updates the featured-event countdown every second.

The countdown is set for 18 January 2027 at 6:30 PM India Standard Time. Registration records are stored under the localStorage key `eventoraRegistrations`.

## Data, security and project scope

This is a **front-end demonstration**, not a production ticketing service. Registration data is stored only in the current browser; it is not sent to a server, organiser, database or email service. No real ticket is issued and no email is sent. Do not enter real personal information. Browser localStorage is not a secure database.

A production system would require a secure backend and database, server-side validation, organiser authentication, privacy and retention controls, email notifications, payment integration and ticket management.
