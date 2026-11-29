# 🎬 Movie Watchlist App

A modern, fast, and responsive web application to discover, track, and manage your favorite movies and TV series. Built with **Astro** and **Tailwind CSS**, this project focuses on delivering a seamless user experience with zero-JS defaults and powerful client-side interactions.

---

## 📖 Table of Contents

1. [About The Project](#about-the-project)
2. [Core Features](#core-features)
3. [Tech Stack](#tech-stack)
4. [Project Architecture & Directory Structure](#project-architecture--directory-structure)
5. [How It Works (Under the Hood)](#how-it-works-under-the-hood)
6. [Getting Started (Local Setup)](#getting-started-local-setup)
7. [Future Scope & Backend Integration](#future-scope--backend-integration)
8. [Contributing](#contributing)
9. [License](#license)

---

## 📌 About The Project

**Movie Watchlist** is a frontend-focused web application designed to solve a simple problem: keeping track of movies and series you want to watch versus what you have already watched. 

Currently, this project operates entirely on the frontend without a database. It uses **Local Storage** to persist your watchlist and watched statuses, meaning your data stays on your device even if you refresh the page.

---

## ✨ Core Features

### 1. Advanced Filtering & Search
- **Live Search:** Instantly search for movies by title.
- **Type Filter:** Separate Movies from TV Series.
- **Status Filter:** Filter by "Watched" or "To Watch".
- *Note:* Filters work together dynamically. (e.g., Search for "Inception", select "Movie", and select "Watched").

### 2. Watchlist Management
- Add or remove movies from your personal watchlist with a single click.
- Visual feedback (green button) indicates if a movie is already in your watchlist.

### 3. Watched Status Tracking
- Mark a movie as "Watched" using the eye icon.
- The UI dynamically updates, allowing you to filter out movies you've already seen.

### 4. Dynamic Routing & Details
- Every movie has a dedicated, statically generated detail page (`/movie/[id]`).
- Shows deep information: Year, Type, Genre, Rating, and Description.

### 5. Fully Responsive Design
- The UI is built with Tailwind CSS and adapts seamlessly from 1 column on mobile to 5 columns on large desktop screens.

---

## 🛠️ Tech Stack

| Technology | Purpose | Why we chose it? |
| :--- | :--- | :--- |
| **Astro** | Meta-framework | For static site generation (SSG), zero-JS by default, and blazing-fast page loads. |
| **Tailwind CSS** | Styling | Utility-first CSS framework for rapid UI development without writing custom CSS files. |
| **Vanilla JS** | Logic | Used for filtering, local storage management, and UI toggles without needing React/Vue. |
| **JSON** | Mock Data | Acts as a temporary database for movie information. |
| **Git & GitHub**| Version Control | For tracking code changes and collaboration. |

---

## 📂 Project Architecture & Directory Structure

Here is a detailed breakdown of how the project is structured:

```text
movie-watchlist-astro/
├── public/                 # Static assets (favicons, images) accessible via root URL
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── Filters.astro   # Search bar and dropdowns
│   │   ├── Header.astro    # Top navigation bar
│   │   └── MovieCard.astro # The individual movie card UI
│   ├── data/
│   │   └── movies.json     # The local JSON file acting as our database
│   ├── layouts/
│   │   └── Layout.astro    # Base HTML shell (imports global CSS, sets meta tags)
│   ├── pages/              # Astro file-based routing
│   │   ├── movie/
│   │   │   └── [id].astro  # Dynamic detail page for each movie
│   │   ├── 404.astro       # Custom error page
│   │   ├── index.astro     # Home page (Movie Grid)
│   │   └── watchlist.astro # User's saved movies page
│   ├── styles/
│   │   └── global.css      # Tailwind directives
│   └── utils/              # Helper functions
└── astro.config.mjs        # Astro configuration


⚙️ How It Works (Under the Hood)
1. Data Flow
The app reads data from src/data/movies.json. During the build process, Astro uses getStaticPaths() in [id].astro to pre-render a unique HTML page for every movie.

2. State Management (localStorage)
Since there is no backend, we rely on the browser's localStorage API.

Watchlist: Saved under the key myWatchlist as a JSON string array of IDs (e.g., ["1", "3"]).

Watched Status: Saved under the key watchedMovies as a JSON string array.

On Page Load: The <script> tags read these arrays and apply CSS classes dynamically (turning the button green if the ID exists).

3. Filtering Logic
The filtering is done entirely on the client side. When a user types or changes a dropdown, a JavaScript function iterates through all DOM elements with the class .movie-item. It checks data-title, data-type, and localStorage arrays to determine if the item should have display: none or display: block.

🚀 Getting Started (Local Setup)
To get a local copy up and running, follow these simple steps.

Prerequisites
Node.js (v22.23.4 or higher)

npm (installed with Node.js)

Installation
Clone the repo:
git clone https://github.com/theharshadramayane-ship-IT/movie-watchlist-astro.git


Install dependencies:

bash
npm install
Run the development server:

bash
npm run dev
Open your browser:
Navigate to http://localhost:4321

🔮 Future Scope & Backend Integration
This project is currently "Frontend Only", but it is fully prepared for a backend architecture.

1. Database Integration
Currently, data is hardcoded in movies.json. In the future, we will connect a PostgreSQL or MongoDB database to fetch real-time data.

2. User Authentication
Right now, data is stuck in localStorage. If a user clears their browser, data is lost. We plan to add:

Supabase Authentication or Firebase Auth.

Cloud synchronization so users can log in from any device and see their watchlist.

3. Real Movie API
We will integrate The Movie Database (TMDB) API to replace our static JSON. This will give users access to millions of movies, real posters, and live ratings.

4. Backend Technology (Planned)
When moving to the backend, the recommended stack for this project will be:

Node.js + Express or Hono (for the API).

PostgreSQL (for relational user data and watchlists).

Prisma (as the ORM).

🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request

📄 License
Distributed under the MIT License. See LICENSE for more information.

Built with ❤️ by Harshad Ramayane