# Leo Hart, a portfolio template

The source code of the portfolio from the HankTheTank tutorial: one page for a made-up design engineer called Leo Hart, built with Next.js and [DiMaac UI](https://ui.dimaac.com) components, then put online for free with GitHub and Vercel.

This is the free version. Your work shows as a grid of project cards, and each card plays its video when you hover it. The video also shows a Pro Project Folder; it isn't in this repo.

## What's on the page

- **Clothes Rack** at the top: a rail of 3D tees that turn to face you ([DiMaac UI](https://ui.dimaac.com/components/clothes-rack), free)
- **Postcard Word** for the name and the city: hover for a stack of photos, click to flip ([DiMaac UI](https://ui.dimaac.com/components/postcard-word), free)
- **Resizable Text** for the role: drag a corner like a text layer in Figma ([DiMaac UI](https://ui.dimaac.com/components/resizable-text), free)
- The email copies itself when you click it
- Your work as a grid of cards
- A menu that follows you to the work section, and a footer clock in Leo's time

## Make it yours

Everything personal lives in `lib/site.ts`: your name, role, city, time zone, email, photos, links, the shirts on the rack and your projects. Photos and videos go in `public/`.

## Run it

You need [Node.js](https://nodejs.org/en/download) and [Git](https://git-scm.com/downloads).

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Put it online

Push it to your own GitHub repository, then import that repository on [Vercel](https://vercel.com) and click Deploy. Every push after that updates the live site.

Built with Next.js, React, Tailwind CSS, Lenis and three.js.
