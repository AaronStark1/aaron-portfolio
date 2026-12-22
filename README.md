<div align="center">

<img src=".github/assets/home-light.png" alt="Aaron Correya portfolio — home sheet with the split serif title, meta strip and three colour-tile navigation cards" width="100%" />

<br /><br />

# Spec-Driven Engineering meets a Kinetic Editorial Frontend

**Aaron Correya** · Junior Software Engineer (.NET) at Bytestrone · Kochi, India<br />
[djaaronmirage123@gmail.com](mailto:djaaronmirage123@gmail.com) · [github.com/AaronStark1](https://github.com/AaronStark1) · [linkedin.com/in/aaron-correya](https://www.linkedin.com/in/aaron-correya/) · [aaron-correya-portfolio.netlify.app](https://aaron-correya-portfolio.netlify.app/)

<br />

[![React 19](https://img.shields.io/badge/React-19-20232a?style=for-the-badge&logo=react&logoColor=61dafb)](https://react.dev/)
[![Vite 7](https://img.shields.io/badge/Vite-7-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Motion](https://img.shields.io/badge/Motion-13-fff42b?style=for-the-badge&logo=framer&logoColor=black)](https://motion.dev/)
[![.NET](https://img.shields.io/badge/.NET-Engineer-512bd4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)

<br />

**[▶ Live Interactive Experience](https://aaron-correya-portfolio.netlify.app/)** &nbsp;·&nbsp;
**[💼 LinkedIn](https://www.linkedin.com/in/aaron-correya/)** &nbsp;·&nbsp;
**[📄 Resume](#)** <sub>TODO: add resume URL</sub>

</div>

<br />

> [!TIP]
> **Three-second version.** A .NET developer in Kochi who also cares about frontend craft. This is the portfolio site: every route is a physical *sheet* that lifts out as the next rises in, headlines are split into letters and raised from a mask, and there are two themes with one deliberate colour inversion and zero flash on load. Screenshots below, setup at the bottom.

<br />

## Scene 01 — Layered Sheet Architecture

<table>
  <tr>
    <td width="50%"><img src=".github/assets/sheet-transition.png" alt="Home sheet mid-exit: faded, lifting upward, the Projects tile mid ink-wipe" width="100%" /></td>
    <td width="50%"><img src=".github/assets/home-title-entrance.png" alt="Home sheet just after load: the serif letters of Aaron Correya rising from the baseline mask at staggered heights" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Outgoing sheet mid-exit after clicking <b>Projects</b></sub></td>
    <td align="center"><sub>Incoming title mid-rise on first paint</sub></td>
  </tr>
</table>

Every page renders inside one `Sheet` component: a rounded panel that enters with `opacity 0 → 1`, `y 48 → 0`, `scale 0.985 → 1` over **0.6 s** and exits upward in **0.32 s**. Routes sit inside `AnimatePresence mode="wait"`, so the old sheet always finishes leaving before the next one mounts. It reads like turning a page in a booklet rather than swapping a DOM tree.

> [!NOTE]
> **One motion vocabulary.** The two easing curves and the core durations and staggers live in `src/lib/motion.js`; pages tune their own entrance offsets on top of them. The same curves are mirrored as CSS custom properties, so Motion and plain CSS transitions feel identical. The intro plays in full on the first Home visit and is compressed to 45 % on later visits.

<br />

## Scene 02 — Dual-Tone & Colour Inversion

<table>
  <tr>
    <th align="left">Stone · light</th>
    <th align="left">Charcoal · dark</th>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/about-light.png" alt="About page in light mode: two-line sans headline with hairline rules, serif lede, four paragraphs and a facts table on the stone sheet" width="100%" /></td>
    <td width="50%"><img src=".github/assets/about-dark.png" alt="About page in dark mode: the same layout on the charcoal sheet with cream type" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>/about</code> · stone sheet, ink type</sub></td>
    <td align="center"><sub><code>/about</code> · ink sheet, cream type</sub></td>
  </tr>
</table>

**The inverted moment.** The contact sheet is the one inverted route in the site (the mobile menu borrows the same `data-invert` trick). In light mode it drops an ink panel on the stone page; in dark mode it drops a cream panel on the charcoal page. Same component, one `invert` prop.

<table>
  <tr>
    <td width="50%"><img src=".github/assets/contact-light.png" alt="Contact in light mode: a dark ink sheet with a cream Let's Connect headline, cream line doodles of a phone, an envelope and a chat bubble, a paper plane looping through the Connect row on a dotted trail, and an ochre pixel robot pointing at the focused Name field" width="100%" /></td>
    <td width="50%"><img src=".github/assets/contact-dark.png" alt="Contact in dark mode: the same scene on a cream sheet, with ink doodles and the robot outlined in ink beside the brick-red Send message tile" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>/contact</code> · light theme → ink sheet</sub></td>
    <td align="center"><sub><code>/contact</code> · dark theme → cream sheet</sub></td>
  </tr>
</table>

**A desk that writes back.** Contact-themed line doodles (an envelope that lets a heart float out, a phone that rings, a chat bubble that types, a buzzing smartphone, an at sign that spins) draw themselves on once the headline lands, then drift on slow, out-of-phase loops in the panel's text colour, so they read as cream outlines on the ink sheet and ink outlines on the cream one. A paper plane loops through the empty half of the "Connect" row every few seconds, trailing dotted ink. Beside the form, a small pixel robot in the site's ochre, brick and cream glides to whichever field has focus, points at it (or, on narrow screens, perches on its label row), hops as you type, greets you by name, squints at an email that doesn't look right and waits by the button while your message is on its way. Hovering or focusing **Send message** previews what will happen: the envelope folds into a paper plane that revs in place; sending launches it, success draws a check while the robot cheers and every doodle hops. All of it is decorative and `aria-hidden`; the form, its labels and its live status line are unchanged. Under reduced motion everything settles into a still composition, and the robot and doodles load in their own small chunk, so no other page pays for them.

> [!NOTE]
> **Zero-flash theme engine.** An inline script in `index.html` reads `localStorage.theme`, falls back to `prefers-color-scheme`, and sets `data-theme` on `<html>` before first paint. Components never touch raw colours: they use semantic tokens that are re-mapped once for dark mode and once more for `[data-invert]`, and Tailwind v4 reads them through an `@theme inline` block.

| Token | Light | Dark |
|---|---|---|
| `--page` | `#b3b2a8` stone-deep | `#2a2825` charcoal |
| `--panel` | `#c1c0b6` stone | `#3f3b37` ink |
| `--fg` | `#3f3b37` ink | `#fbefdf` cream |
| `--accent` | `#bf3d34` brick | `#e7aa2c` ochre |
| Tiles | cream · brick · ochre | unchanged |

<br />

In the facts, **Bytestrone** links to the company's own site and, on hover or keyboard focus (a small "+" beside it on touch screens, so the name stays a one-tap link), raises a small ink card out of its row: the company's official logo, stored unaltered in `public/about/`, its tagline and what it does. Below the facts, **What I work with** sets one technology at a time at display size on its own hairline. The list (.NET, Next.js, React, TypeScript, Node.js, MongoDB, Tailwind CSS, Motion) is limited to what the About copy states or a showcased project's `package.json` contains, and `src/data/stack.js` records the evidence beside each entry. Names turn over the way the headlines arrive: the outgoing name lifts out of its mask a character at a time while the next rises in behind it, and a one-line description in the statement voice follows a beat later. An index of every name doubles as navigation, with a hairline under the current one that fills while it is on show. Rotation runs only while the section is on screen, holds while the pointer or keyboard focus is in the index, and stops when a name is chosen or **Pause** is pressed. Heights never change as names rotate, and under reduced motion nothing rotates: chosen names cross-fade in place.

About ends with **Elsewhere**: six platform cards in the NavCard family (GitHub, LinkedIn, DEV, Discord, Spotify, Email), three across on desktop, two on tablets, one on phones. At rest they wear the site mattes; on hover or focus the platform's own colour rises from the bottom edge, the glyph lifts, the handle appears and a soft brand-tinted shadow settles under the tile. The marks are the platforms' official vectors (Simple Icons paths; LinkedIn's from Font Awesome, since Simple Icons no longer ships it), filled with the current text colour so they follow the wipe.

Behind each card's furniture lives a **micro-world**: a flat-vector illustration in the platform's own palette that plays while the card is hovered or keyboard-focused. All six are drawn from one small library: filled shapes on shared corner radii and two stroke weights, one flat drop-shadow model, palette roles (surface, detail, shade, accents) supplied per platform in `src/data/socials.js`, and a particle set taken from Phosphor's fill icons (MIT, the family the site already uses). Every scene plays in three phases on a shared clock: **activation** (the hero enters, props follow in a stagger), a **signature** action, then quiet **ambient** motion that runs until the pointer leaves, after which everything fades and resets unseen. GitHub's terminal powers on, types `git merge feat` and draws a branch that merges back with a "merged" tag; LinkedIn's network grows from your profile, connections draw in sequence, a message pops and a dot keeps travelling along one link; DEV's article opens, types its title and fills its body as a code snippet slides in behind; Discord's gamepad bounces in, presses its buttons and bursts a pixel heart; Spotify's record slides out of its sleeve, spins up and releases notes over a pulsing equalizer; Email's envelope opens, its letter folds into a paper plane that flies off along a dotted arc, and the next letter rises. The card is the Motion variant root (`rest` → `hover` via `whileHover` / `whileFocus`), so scenes are declarative variants with no React state or timers, built from `motionKit()` in `src/lib/worlds.js`. Under reduced motion each settles on its final composition without movement, and on touch devices, which have no hover, that still tableau is shown in a monochrome remap of the palette so it sits on the site mattes.

<br />

## Scene 03 — Editorial Typography & Dynamic Motion

<table>
  <tr>
    <td width="75%"><img src=".github/assets/home-navcard-hover-light.png" alt="Home with the About tile hovered: the cream tile has filled with ink from the bottom and reveals a one-line description in cream" width="100%" /></td>
    <td width="25%"><img src=".github/assets/home-mobile-light.png" alt="Phone-width home: name on one line, DARK and MENU controls, right-aligned .NET Developer and Based in Kochi, three stacked tiles" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Nav tile hover: ink wipe from the bottom, description fades in</sub></td>
    <td align="center"><sub>Phone width: same type scale, stacked tiles</sub></td>
  </tr>
</table>

- **Two faces, one voice.** *Newsreader* (variable serif, weight 300) carries the name and ledes with single italic letters: A*a*ron, Corr*e*ya. *Instrument Sans* sets the two-line display statements, each pinned left or right under a hairline rule that draws itself in.
- **Split-letter reveals.** Headlines split into words, then characters, and rise out of a mask with a 0.02 s stagger. A screen-reader copy stays in plain text, and kerning is re-measured after fonts load.
- **Fluid scale.** One `clamp()` lands the display size on 124 px at 1440 wide and never below 44 px.
- **Live clock.** The meta strip pairs the label *Kochi* with a ticking clock in tabular numerals, updated every second, shown in the visitor's local time.
- **Hover as choreography.** Tiles rise on entry; on hover an ink wipe scales up from the bottom and the one-line description fades in. Hover effects only run on devices that can hover.
- **Respectful by default.** Motion-driven page components read `useReducedMotion()` and degrade to opacity fades; the hover and reveal CSS transitions collapse under `prefers-reduced-motion`.

<details>
<summary><b>Motion and type constants</b></summary>
<br />

| Constant | Value |
|---|---|
| `EASE` | `[0.215, 0.61, 0.355, 1]` (mirrors CSS `--ease-out`) |
| `EASE_INOUT` | `[0.645, 0.045, 0.355, 1]` (mirrors CSS `--ease-inout`) |
| `DUR` | `char 0.8 · rule 0.9 · card 0.7 · sheetIn 0.6 · sheetOut 0.32 · fade 0.5` |
| `STAGGER` | `char 0.02 · word 0.06 · card 0.1 · item 0.08` |
| Character reveal | `y 118% → 0%` over `DUR.char`, parent `staggerChildren: STAGGER.char` |
| Nav tile hover | `::before` wipe `scaleY 0 → 1`, origin bottom, 0.6 s; description delay 0.18 s |
| `--fs-display` | `clamp(2.75rem, 8.6vw, 7.75rem)`, line-height 0.76 |
| Tracking | serif `−0.03em` · sans `−0.045em` |
| Theme cross-fade | `html.theme-switching` for 720 ms, colour properties only |

</details>

<br />

## Scene 04 — Interactive Project Gallery

<table>
  <tr>
    <td width="50%"><img src=".github/assets/projects-light-top.png" alt="Selected Projects in light mode: numbered colour mattes in an asymmetric grid, each with a screenshot bleeding off the bottom-right and Live site / GitHub links" width="100%" /></td>
    <td width="50%"><img src=".github/assets/projects-dark-top.png" alt="Selected Projects in dark mode: the same mattes on the charcoal sheet" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>/projects</code> · light</sub></td>
    <td align="center"><sub><code>/projects</code> · dark</sub></td>
  </tr>
</table>

<div align="center">
  <img src=".github/assets/projects-hover-light.png" alt="The first project tile hovered: a small dark LIVE pill with an arrow follows the cursor over the screenshot" width="88%" />
  <br /><sub>Hover a tile and a cursor-following <b>LIVE</b> pill appears, driven by spring motion values</sub>
</div>

<br />

Nine tiles on a 15-column grid, each with its own tone (cream, ochre, ink, brick, cream, ink, ochre, brick, cream) and layout kind (split, wide, half, phone). The phone kind frames a portrait reel as a handset rising off a 4:5 matte, and its showcase plays upright. Screenshots reveal through an animated `clip-path` inset; the first image loads eagerly, the rest lazily. Each tile opens the live site, and its caption carries the Live site and GitHub links.

| # | Project | Live | Repo |
|---|---|---|---|
| 01 | **El Conceptz** · Next.js 16, GSAP, Tailwind v4 | — | [el-conceptz](https://github.com/AaronStark1/el-conceptz) |
| 02 | **DEVentHub** · MERN, Stripe, Google OAuth | [vercel](https://deventhub-mern.vercel.app) | [deventhub-mern](https://github.com/AaronStark1/deventhub-mern) |
| 03 | **SpecShield QA** · Mastra agents on local Gemma, Sentry tracing | [dev.to](https://dev.to/aaronstark1/specshield-qa-turning-nda-locked-specs-into-playwright-suites-with-local-gemma-mastra-and-sentry-3jp0) | [specshield-qa](https://github.com/AaronStark1/specshield-qa) |
| 04 | **Simple Bank App** · vanilla JS, sessionStorage | [github.io](https://aaronstark1.github.io/ourbank-website/) | [ourbank-website](https://github.com/AaronStark1/ourbank-website) |
| 05 | **Gotta Match 'Em All** · React, NES.css, PokéAPI | [netlify](https://pokemon-gotta-match-em-all.netlify.app/) | [gotta-match-em-all](https://github.com/AaronStark1/gotta-match-em-all) |
| 06 | **rBuild** · React 19, MUI, json-server, WebGL ink-bleed theme | [vercel](https://resume-builder-react-jsonserver.vercel.app/) | [resume-builder-react-jsonserver](https://github.com/AaronStark1/resume-builder-react-jsonserver) |
| 07 | **TrailSnack** · on-device EmbeddingGemma, Transformers.js, offline PWA | [render](https://trailsnack.onrender.com) | [trailsnack-hacktoberfest-2026](https://github.com/AaronStark1/trailsnack-hacktoberfest-2026) |
| 08 | **calc** · React 19, TypeScript, WebGL2 glass prism, spectral ray tracer | [netlify](https://prism-calculators.netlify.app/) | [calculators](https://github.com/AaronStark1/calculators) |
| 09 | **BlogList** · React 19, Express, MongoDB, pure-CSS 3D blog orbit | [render](https://bloglist-app-op8x.onrender.com) | [bloglist-app](https://github.com/AaronStark1/bloglist-app) |

<sub>01 has no public deployment yet, so its tile opens the repository. 03 is a local-first app, so its tile opens the DEV write-up with the recorded demo.</sub>

<details>
<summary><b>Full-page captures</b></summary>
<br />
<table>
  <tr>
    <td width="50%"><img src=".github/assets/projects-light.png" alt="Full-page Selected Projects, light theme" width="100%" /></td>
    <td width="50%"><img src=".github/assets/projects-dark.png" alt="Full-page Selected Projects, dark theme" width="100%" /></td>
  </tr>
</table>
</details>

<br />

## Scene 05 — Proof of Progress

<table>
  <tr>
    <td width="50%"><img src=".github/assets/achievements-light.png" alt="Achievements page in light mode: Proof of Progress headline with line doodles, serif statement beside three statistics, three featured badge tiles on cream, ochre and brick mattes, and an index of fourteen credentials with Badge, Certificate and Verify actions" width="100%" /></td>
    <td width="50%"><img src=".github/assets/achievements-dark.png" alt="Achievements page in dark mode: the same composition on the charcoal sheet with cream type" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><code>/achievements</code> · light</sub></td>
    <td align="center"><sub><code>/achievements</code> · dark</sub></td>
  </tr>
</table>

<br />

`/achievements` is the credentials page: a two-line **Proof of / Progress** headline, a serif statement beside three numbers that are computed from the data (credentials, issuers, fields) and count up from zero, eased out and a beat apart, the first time they come into view (no re-renders while they count; under reduced motion they simply show), featured tiles that carry the official badge artwork on the cream / ochre / brick / ink mattes, and an index of every credential with its issue date, field and a **Verify** link to the issuing platform. Filters by field appear only once there are enough entries to need them.

Badge images are the issuers' own artwork, stored under `public/achievements/badges/` with the source URL kept in the data; if one fails to load, a hairline **seal** with the issuer's initial takes its place so the composition never breaks. Each entry offers **Badge** and, where the platform publishes one, **Certificate**: both open a gallery that steps through that kind of artwork only, with arrow keys, swipes and a Download PDF action when the original is public (`public/achievements/certificates/`). The page ends with the Projects and Contact tiles, in the Home tones.

<br />

## Engineering Core & Philosophy

Aaron is a **Junior Software Engineer at Bytestrone**, working in .NET with **Spec-Driven Development**, **Domain-Driven Design** and **Vertical Slice Architecture**. Two habits from that work shape this frontend:

- **One source of truth for constants.** Easing curves, core durations and staggers live in `src/lib/motion.js`; every colour lives in the token block of `src/index.css`. Components read tokens and never use raw colours.
- **Small, self-contained pages.** Each route composes `Sheet` and the `TitleLines` system, reaching for `NavCard` where it needs a tile. Adding a page touches one file plus the router.

The contact form is a single client-side `fetch` to Web3Forms with field validation, a 3-second client rate limit and a hidden honeypot checkbox: people never see it, so a tick is passed to Web3Forms as `botcheck` and the submission is flagged as spam.

<br />

## Interactive Specs & Quickstart

| Layer | Choice |
|---|---|
| **Framework** | [React 19](https://react.dev/) · [Vite 7](https://vite.dev/) · [React Router 7](https://reactrouter.com/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) via `@tailwindcss/vite` · semantic CSS tokens · `@theme inline` |
| **Motion** | [Motion 13](https://motion.dev/) (`motion/react`), the only JS animation dependency · `AnimatePresence` · `useReducedMotion` |
| **Typography** | [Newsreader Variable](https://fontsource.org/fonts/newsreader) + [Instrument Sans Variable](https://fontsource.org/fonts/instrument-sans), self-hosted via Fontsource |
| **Icons** | [Phosphor Icons](https://phosphoricons.com/) |
| **APIs** | [Web3Forms](https://web3forms.com/) for the contact form |

### One-minute local setup

Everything except the contact form runs without any environment variables.

```bash
git clone https://github.com/AaronStark1/aaron-portfolio.git
cd aaron-portfolio
npm install
cp .env.example .env        # optional: only the contact form needs a Web3Forms key
npm run dev                 # http://localhost:5173
```

```env
# .env
VITE_WEB3FORMS_KEY=your_web3forms_access_key
```

| Command | Does |
|---|---|
| `npm run dev` | Vite dev server with HMR |
| `npm run build` | Production bundle to `dist/` |
| `npm run preview` | Serve the production bundle locally |
| `npm run lint` | ESLint (flat config, React Hooks + React Refresh) |

> [!TIP]
> **Deploying.** Any static host works (Vercel, Netlify, Cloudflare Pages). Build with `npm run build`, publish `dist/`, set `VITE_WEB3FORMS_KEY` in the dashboard, and add an SPA rewrite so every route falls back to `index.html`.

### Project blueprint

```text
aaron-portfolio/
├── index.html                  # anti-flash theme script, meta theme-color
├── src/
│   ├── App.jsx                 # Router + AnimatePresence(mode="wait") around the routes
│   ├── index.css               # Tailwind v4 import, palette, semantic tokens, type scale, 15-col grid, hover CSS
│   ├── lib/motion.js           # EASE / DUR / STAGGER, rise & fade variants, intro scale, fonts-ready hook
│   ├── lib/worlds.js           # micro-world system: palette roles, geometry tokens, phases, motionKit() builders
│   ├── components/
│   │   ├── Sheet.jsx           # the page sheet: enter/exit variants, `invert` prop, scroll reset
│   │   ├── TitleLines.jsx      # word → character split, mask reveal, hairline rule, kerning repair
│   │   ├── NavCard.jsx         # tonal tile (cream / ochre / brick / ink) as button, Link or anchor
│   │   ├── RevealLink.jsx      # CSS double-label slide link, NavLink-aware
│   │   ├── Lightbox.jsx        # credential gallery: badges or certificates, keyboard, swipe, focus return
│   │   ├── CountUp.jsx         # a figure that counts up with its block's entrance, written straight to the DOM
│   │   ├── about/              # TechShowcase ("What I work with" rotation) · CompanyMark (employer link + identity card)
│   │   ├── SocialTile.jsx      # Elsewhere tile: site matte at rest, platform colour wipes up on hover
│   │   ├── BrandIcons.jsx      # official platform marks as currentColor SVG paths (Simple Icons; LinkedIn via Font Awesome)
│   │   ├── worlds/             # one scene per platform (GithubWorld … EmailWorld), World stage, kit (particles), glyphs, shapes
│   │   ├── contact/            # Contact extras: pixel Robot (sprite as ASCII art), SendButton, line doodles + paper-plane flight
│   │   ├── Navbar.jsx          # layoutId active underline, inverted mobile menu sheet
│   │   └── ThemeToggle.jsx     # half-filled dot that turns over
│   ├── context/                # ThemeContext + ThemeProvider (localStorage "theme")
│   ├── data/                   # projects.js (the nine tiles) · achievements.js (credentials) · socials.js (platform tiles) · stack.js (What I work with, with evidence)
│   ├── pages/                  # Home · About · Projects · Achievements · Contact · NotFound
│   └── styles/                 # projects.css (tile tones, hover, cursor pill) · achievements.css · socials.css · contact.css · notfound.css · about.css
├── public/projects/            # project1–9 card stills · showcase/ (reels and their posters)
├── public/achievements/        # badges/ (official artwork, one per credential) · certificates/ (PNG view + PDF where public)
├── public/about/               # bytestrone-logo.webp (the company's published header logo, unaltered)
├── docs/                       # portfolio-enhancement-audit.md (animation and polish audit, recommendations only)
├── public/_redirects           # Netlify SPA fallback so deep links and refreshes resolve
└── .github/assets/             # the screenshots in this README
```

<br />

## Credits & End Roll

<div align="center">

<img src=".github/assets/home-dark.png" alt="Home in dark mode: charcoal sheet, cream type, the cream, brick and ochre tiles unchanged" width="100%" />

<br /><br />

**Aaron Correya**<br />
Junior Software Engineer · .NET & Full-Stack · Kochi, India

[![Email](https://img.shields.io/badge/Email-djaaronmirage123%40gmail.com-bf3d34?style=flat-square&logo=gmail&logoColor=white)](mailto:djaaronmirage123@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-AaronStark1-3f3b37?style=flat-square&logo=github&logoColor=white)](https://github.com/AaronStark1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aaron_Correya-0a66c2?style=flat-square)](https://www.linkedin.com/in/aaron-correya/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live-e7aa2c?style=flat-square&logo=googlechrome&logoColor=black)](https://aaron-correya-portfolio.netlify.app/)

<sub>Typefaces: Newsreader & Instrument Sans · Design benchmark: editorial print layouts with hairline rules and tonal tiles</sub>

</div>
