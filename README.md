# Jesse Odoh — Portfolio

Personal portfolio site for Jesse Odoh, Senior Applications & Software Developer. It covers the services I offer, my background and skills, work experience, selected projects, and how to get in touch.

Built with plain HTML, CSS and JavaScript — no framework or build step.

## Sections

- **Home** — introduction and CV download
- **What I Do** — services (web apps, APIs, cloud & DevOps, financial systems, data, UI/UX)
- **About** — background, key numbers and skills
- **Experience** — work history, education and certifications
- **Selected Work** — project summaries with outcomes
- **Contact** — email, location and LinkedIn

## Project structure

```
.
├── index.html            # All page content
├── Resume.pdf            # Downloadable CV
├── J.png                 # Favicon
├── favicon.svg
├── style-guide.md        # Colours, type scale, spacing tokens
└── assets/
    ├── css/style.css     # Styles (mobile-first, breakpoints at 575/768/992/1200px)
    ├── js/script.js      # Preloader, mobile menu, sticky header, services slider
    └── images/           # Portrait, logo and icons
```

## Running locally

Open `index.html` in a browser, or serve the folder so links behave as they will in production:

```bash
# Python
python3 -m http.server 5501

# or Node
npx serve .
```

Then visit `http://localhost:5501`. The VS Code Live Server extension also works (port 5501 is set in `.vscode/settings.json`).

## Updating content

- **Text, jobs and projects** — edit the matching section in `index.html`; each one is marked with a `#SECTION` comment.
- **Resume** — replace `Resume.pdf`, keeping the same file name.
- **Portrait** — replace `assets/images/Ai2.jpg`.
- **Colours and fonts** — change the custom properties at the top of `assets/css/style.css` (documented in `style-guide.md`).

## Deployment

It's a static site, so any static host works: GitHub Pages, Netlify or Vercel. For GitHub Pages, push to `main`, then enable Pages under **Settings → Pages** with the source set to the `main` branch root.

## Credits

- Layout based on the free portfolio template by [codewithsadee](https://github.com/codewithsadee)
- Font: [Syne](https://fonts.google.com/specimen/Syne) via Google Fonts
- Icons: [Ionicons](https://ionic.io/ionicons)

## Contact

- Email: [jesseodoh96@gmail.com](mailto:jesseodoh96@gmail.com)
- LinkedIn: [linkedin.com/in/jesse-odoh](https://www.linkedin.com/in/jesse-odoh)
