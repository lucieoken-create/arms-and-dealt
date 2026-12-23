# Arms & Dealt

A recruitment site for elite operatives. The arms are biceps. The dealing is cards.

Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![Are you built for this business, in tall poster type on midnight navy](docs/readme/hero.jpg)

## The idea

A spoof spy-thriller site for a gym and a poker night. The whole joke rests on playing it straight, so it borrows the seriousness of an arms-dealer movie poster and a casino at 2am: navy, charcoal, gold, condensed capitals and classified stamps. Nobody on the page ever admits they're talking about arm day.

## How it plays

- **Turn over the cards.** The operation is dealt face down. Tap each card to read your briefing.
- **Read the intel.** Testimonials from operatives whose names have been redacted.
- **Join us.** The application is a dossier form where you declare your suit.

![Three playing cards flip over one by one to reveal Arms Acquisition, Strategic Dealing and Field Operations](docs/readme/cards.gif)

## How it's made

React, Vite and Tailwind CSS, set in Bebas Neue and Inter. Applications go through Netlify Forms.

**One interesting thing:** the card flip is plain CSS. Each card is two panels back to back in 3D space, and a click only turns the pair around.

## Run it

```bash
npm install
npm run dev
```

## Put it online

**Netlify is the best fit**, because the application form only collects answers there. Connect the repo with the build command `npm run build` and the publish folder `dist`, or drag the `dist` folder onto [netlify.com/drop](https://netlify.com/drop).

**GitHub Pages works too**, without the form. Set `base` in `vite.config.js` to `'/arms-and-dealt/'`, run `npm run deploy`, then choose the `gh-pages` branch under Settings, Pages.

## Change it

The cards and testimonials are lists at the top of `src/pages/Home.jsx`. The application form is `src/pages/Apply.jsx`. Colors and fonts are in `tailwind.config.js`.

All operatives are fictional. Any resemblance to real biceps is a coincidence.
