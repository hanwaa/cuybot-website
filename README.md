# CuyBot Website

The landing page for **CuyBot**, a simple, interactive Discord bot I worked on in 2022. The page introduces the bot, lists its feature groups and has an **Invite Now** button that adds the bot to a Discord server.

## Features

- Hero section with an animated particles background
- Feature cards: General, Moderation, Fun and Game (coming soon)
- Sticky navbar that changes on scroll, with a mobile menu
- Section reveal on scroll
- Invite link using Discord's OAuth2 bot authorization URL

## Tech stack

- React 18 and React Router 5
- tsParticles (`react-particles`) for the background
- Create React App (`react-scripts`)
- Plain CSS

## Getting started

```bash
git clone https://github.com/hanwaa/cuybot-website.git
cd cuybot-website
npm install
npm start
```

The site opens at [http://localhost:3000](http://localhost:3000).

| Command | What it does |
| --- | --- |
| `npm start` | Start the dev server |
| `npm run build` | Production build into `build/` |
| `npm test` | Run tests in watch mode |

To point the **Invite Now** button at your own bot, change the `client_id` in the invite URL in `src/Components/pages/LandingPage/Section/Home.js`.

## Project structure

```
src/
├ App.js                       routes
└ Components/pages/LandingPage/
  ├ index.jsx                  page layout
  ├ Navbar.js, Footer.js
  ├ ParticlesBackground.js     tsParticles setup (particlesOptions.json)
  └ Section/
    ├ Home.js                  hero and invite button
    └ Features.js              feature cards
```
