# Super — Superhero Landing Page

A fully responsive, superhero-themed landing page built with pure **HTML & CSS** — no frameworks and no build step. Just open it in a browser and it works.

![Super — landing page preview](preview.jpg)

## Live Demo

**[super.ahmedanwar.site](https://super.ahmedanwar.site/)**

## Sections

- **Header** — sticky navigation with a drop-down mega menu ("Other Links")
- **Landing** — hero with an animated illustration and a scroll-down cue
- **Articles** — superhero character cards (Iron Man, Spider-Man, Hulk, and more)
- **Gallery** — image grid with hover effects
- **Features** — what the world of Super offers
- **Testimonials** — what the heroes say
- **Team Members** — the team behind the world
- **Services & How It Works** — services with a step-by-step guide
- **Our Skills** — animated skill progress bars
- **How It Works** — three steps from idea to launch
- **Events** — next event with a countdown and a subscribe form
- **Pricing Plans** — three plans, the middle one highlighted as most popular
- **Top Stories** — most-read hero stories with a featured preview
- **Stats** — heroes, stories, comics and awards in numbers
- **Request a Discount** — offer panel with a request form
- **Footer** — links, contact info and social icons

## Features

- Fully responsive layout — mobile, tablet and desktop
- CSS custom properties for easy theming (colors, transitions)
- Smooth scroll, hover animations and a back-to-top button
- Font Awesome icons and Google Fonts (Cairo + Open Sans)
- Clean, organized code with a comment banner for every section

## Built With

- HTML5
- CSS3 — flexbox, grid, custom properties, keyframe animations
- Font Awesome 6 (bundled locally in `css/all.min.css` + `webfonts/`)
- Normalize.css
- A tiny bit of vanilla JavaScript (`script.js`, back-to-top behaviour)

## Run Locally

No build step needed:

1. Clone or download this repository.
2. Open `index.html` in your browser — or serve the folder:

   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```

## Project Structure

```text
super/
├── index.html          # the whole page (header, sections, footer)
├── script.js           # back-to-top behaviour
├── preview.jpg         # screenshot used in this README
├── css/
│   ├── super.css       # main stylesheet
│   ├── normalize.css   # CSS reset
│   └── all.min.css     # Font Awesome
├── images/             # landing, articles, gallery, features,
│                       # skills, team and testimonial images
└── webfonts/           # Font Awesome font files
```

## License

Released under the MIT License — see [LICENSE](LICENSE).

## Author

**Ahmed Anwar** — front-end developer
Portfolio: [ahmedanwar.site](https://www.ahmedanwar.site/)
