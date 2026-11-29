# Astro Starter Kit: Minimal




# 🎬 Movie Watchlist

A fast, responsive movie and series tracking web app built with **Astro** and **Tailwind CSS**.

## 🌟 Features

- **Search & Filter:** Find movies by title, type (Movie/Series), and watched status.
- **Watchlist:** Save movies to your personal watchlist using browser `localStorage`.
- **Watched Status:** Mark movies as watched to keep track of what you've seen.
- **Responsive Design:** Looks great on mobile, tablet, and desktop.
- **Detailed View:** Click any movie to see its description, rating, and details.

## 🚀 Tech Stack

- **Framework:** [Astro](https://astro.build/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **State Management:** Vanilla JavaScript (`localStorage`)
- **Data:** Local JSON file (ready to be replaced with an API backend in the future)

## 🛠️ Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/theharshadramayane-ship-IT/movie-watchlist-astro.git
   
```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
