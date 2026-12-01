# Ahmed Gamel: Senior QA Engineer Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20Arabic-blue)
![Hosted on Netlify](https://img.shields.io/badge/hosted%20on-Netlify-00C7B7?logo=netlify&logoColor=white)

A fast, single-screen personal portfolio for a Senior QA Engineer. Built with plain **HTML, CSS and JavaScript**: no framework, no build step, no package install. It runs offline by opening `index.html`.

**Live site:** https://ahmedgamel93.github.io/ahmedgamel.github.io/

![Home](docs/screenshots/home.jpg)

## Screenshots

| Projects | Honors & Awards |
|---|---|
| ![Projects](docs/screenshots/projects.jpg) | ![Awards](docs/screenshots/awards.jpg) |

| Resume | Dark mode |
|---|---|
| ![Resume](docs/screenshots/resume.jpg) | ![Dark mode](docs/screenshots/home-dark.jpg) |

| Arabic (right-to-left) | Mobile |
|---|---|
| ![Arabic](docs/screenshots/home-arabic.jpg) | <img src="docs/screenshots/mobile.jpg" alt="Mobile" width="260"> |

## Features

- **Single-screen layout:** a side navigation switches between sections (Home, About, Experience, Skills, Projects, Awards, Resume, Meet Me, Contact) with no page scrolling on laptops and desktops.
- **Bilingual:** English and Arabic with a full right-to-left layout. The choice is remembered, and Arabic is picked automatically for browsers set to Arabic.
- **Dark and light mode:** follows the device setting, with a manual toggle that is remembered.
- **Fully responsive:** tested from 320 px phones to 4K screens, including tablets and phones held sideways (bottom bar on phones, slim icon rail in landscape, scaled-up layout on very large screens).
- **Resume section:** page preview with click-to-enlarge and PDF / Word downloads.
- **Honors & Awards:** auto-playing photo gallery with a full-screen lightbox, plus certifications and degree honors.
- **Projects:** cards with logos, country flags, tags and links.
- **Two intro videos:** English and Arabic versions side by side on the Meet Me page.
- **Contact:** email, phone, WhatsApp (prefilled message), LinkedIn and GitHub links.
- **Playful bug theme (QA humor):** a ladybug mouse cursor, green bugs that crawl around to squash with a "Bugs fixed" counter (can be hidden), 3D card tilt, magnetic buttons and click ripples. These effects are off on touch devices and when the visitor prefers reduced motion.
- **Optional live visitors badge:** shows "N viewing now" using a free Firebase Realtime Database (hidden until configured).
- **Self-contained:** fonts, icons, flags and images are bundled in the repo.

## Tech stack

| Area | What is used |
|---|---|
| Markup / styling | HTML5, modern CSS (grid, flexbox, custom properties, `color-mix`, logical RTL overrides) |
| Behaviour | Vanilla JavaScript (no libraries) |
| Fonts | Inter and Inter Display (bundled); Cairo for Arabic (loaded from Google Fonts only when Arabic is chosen) |
| Icons | Inline SVG sprite (Material Design Icons and Simple Icons) |
| Hosting | Any static host (Netlify, GitHub Pages, ...) |

## Project structure

```
.
├── index.html                  Page markup (all sections)
├── css/
│   └── style.css               Styles, light/dark themes, responsive tiers, RTL, animations
├── js/
│   └── main.js                 Navigation, theme, language (EN/AR dictionary), gallery,
│                               lightbox, typing effect, live counter, bug effects
├── assets/
│   ├── images/                 Profile photo, award photos, resume preview
│   │   ├── logos/              Project logos
│   │   └── flags/              Country flags
│   ├── fonts/                  Bundled fonts + license
│   └── resume/                 Resume (PDF and DOCX)
├── favicon.ico, icon-*.png, apple-touch-icon.png    Site icons
└── docs/screenshots/           Images used in this README
```

## Getting started

No installation is needed.

```bash
git clone https://github.com/AhmedGamel93/<your-repo-name>.git
cd <your-repo-name>

# Option 1: just open the file
open index.html            # macOS  (Windows: start index.html)

# Option 2: serve it locally
python -m http.server 8000
# then visit http://localhost:8000
```

Sections can be linked directly with a hash, for example `index.html#projects`, `#awards`, `#resume`, `#contact`. The keyboard arrow keys also move between sections.

## Customize

| What | Where |
|---|---|
| Text and sections | `index.html`. Each section is `<section class="view" id="v-...">`. |
| Colors | CSS variables at the top of `css/style.css` (`--accent`, `--accent2`, ...). |
| Profile and award photos | Replace the files in `assets/images/` (keep the file names). |
| Resume | Replace the files in `assets/resume/` (keep `Ahmed_Gamel_Resume.pdf` / `.docx`), and the preview image `assets/images/resume-preview.jpg`. |
| New project | Copy an existing project card in `index.html` (section `v-projects`), add a logo in `assets/images/logos/` and a flag from `assets/images/flags/`. |
| Typing line on Home | The `words` array in `js/main.js`. |
| Intro videos | See below. |
| Site icon | Replace `favicon.ico`, `icon-32.png`, `icon-192.png`, `apple-touch-icon.png`. |

### Intro videos (English + Arabic)

In `index.html`, the Meet Me section has two cards, `.vid-en` and `.vid-ar`. Replace the placeholder inside each `.video` box with a video element and add your files to `assets/video/`:

```html
<div class="video">
  <video controls preload="metadata" src="assets/video/intro-en.mp4"></video>
</div>
```

Use `intro-ar.mp4` for the Arabic card. In Arabic mode the Arabic video is shown first.

## Languages (English / Arabic)

The language button sits next to the dark-mode button. All Arabic text lives in the `AR` dictionary at the bottom of `js/main.js`; **the English text is the key**:

```js
"Download PDF": "تحميل PDF",
```

- To change an Arabic sentence, edit its value.
- If you change an English sentence in `index.html`, update the matching key in the dictionary, otherwise that text stays English in Arabic mode.
- The page switches to `lang="ar"` and `dir="rtl"`; right-to-left layout fixes are in the `Arabic / RTL` block of `css/style.css`.
- The downloadable resume is the same (English) document in both languages.

## Live visitors counter (optional)

The "N viewing now" badge uses a free Firebase Realtime Database over its REST API (no SDK). It stays hidden until you add your database URL.

1. Go to the [Firebase console](https://console.firebase.google.com) and **Add project** (Google Analytics can be off).
2. **Build → Realtime Database → Create database** (locked mode).
3. Open the **Rules** tab, paste the rules below and **Publish**.
4. Copy the database URL from the top of the **Data** tab, for example `https://YOUR-PROJECT-default-rtdb.firebaseio.com`.
5. In `index.html`, add this line just before `<script src="js/main.js"></script>`:

   ```html
   <script>window.LIVE_DB_URL = "https://YOUR-PROJECT-default-rtdb.firebaseio.com";</script>
   ```

```json
{
  "rules": {
    "presence": {
      ".read": true,
      "$id": {
        ".write": "$id.matches(/^[a-z0-9]{8,20}$/)",
        ".validate": "newData.isNumber() && newData.val() === now"
      }
    }
  }
}
```

Each open page writes a server timestamp every 20 seconds and removes it when closed. A visitor counts as online if seen in the last 90 seconds. Only timestamps can be stored.

## The bug theme

The ladybug cursor, crawling bugs and card/button effects are in the last block of `js/main.js` (`Bug-themed pointer and motion effects`) and the `Bug theme` block of `css/style.css`. To remove them completely, delete those two blocks and the `#bugpill` button in `index.html`. Visitors can also hide the crawling bugs by clicking the "Bugs fixed" counter.

## Deployment

**Netlify (drag and drop):** open [app.netlify.com/drop](https://app.netlify.com/drop) and drag the whole project folder in.

**Netlify (from this repository):** *Add new site → Import an existing project*, leave the build command empty and set the publish directory to `.` (the repository root).

**GitHub Pages:** *Settings → Pages → Build and deployment → Deploy from a branch*, choose `main` and `/ (root)`. The site appears at `https://<username>.github.io/<repository>/`.

The project is plain static files, so any other static host works too.

## Browser support and accessibility

- Works in current versions of Chrome, Edge, Firefox and Safari.
- `prefers-reduced-motion` is respected: animations, the crawling bugs, tilt and ripples are switched off.
- Light/dark follows `prefers-color-scheme`; text is real text (not images) and images have alt text.
- On screens wider than 2200 px the layout is scaled up with CSS `zoom`, which needs a recent browser (Firefox 126+).

## Credits and licenses

- **Inter** font family, SIL Open Font License 1.1 (license included in `assets/fonts/`). **Cairo** (Arabic) is loaded from Google Fonts under the same license.
- **Country flags** are rendered from the Noto Color Emoji font by Google (open license).
- **Icons** are inline SVG paths from Material Design Icons and Simple Icons.
- **Project logos, award certificates and photos** belong to their respective owners (ArabDT, ZATCA, Egyptian Ministry of Tourism and Antiquities, Najm, Moddakir, Rentop and others) and are shown here only to describe the author's work. They are not covered by any open license.

Copyright © Ahmed Gamel. If you would like to use this project as a template, replace all personal content (text, photos, logos, certificates and resume) with your own.

## Contact

- Email: [Gamelyounis@gmail.com](mailto:Gamelyounis@gmail.com)
- LinkedIn: [linkedin.com/in/ahmedgamel](https://www.linkedin.com/in/ahmedgamel/)
- GitHub: [github.com/AhmedGamel93](https://github.com/AhmedGamel93)
- WhatsApp: [+20 100 826 8710](https://wa.me/201008268710)
