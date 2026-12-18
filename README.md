# Raghunandan Kumar — Profile Card

A responsive profile card that brings together my technical skills, live GitHub stats, portfolio and contact links.

**[View the live profile card](https://raghunandan-profile-card.vercel.app/)**

## Screenshots

The following previews are planned for the `screenshots/` folder.

| Preview | File to add |
| --- | --- |
| Light mode | `screenshots/light-mode.png` |
| Dark mode | `screenshots/dark-mode.png` |
| Mobile layout | `screenshots/mobile.png` |
| Paper pieces intro | `screenshots/intro.gif` |

<!-- Replace the placeholder table with these images once the files are available.
![Profile card in light mode](screenshots/light-mode.png)
![Profile card in dark mode](screenshots/dark-mode.png)
![Profile card on a phone](screenshots/mobile.png)
![Paper fragments assembling into the profile card](screenshots/intro.gif)
-->

## Features

- **Profile** — Raghunandan Kumar, Full Stack & Agentic AI Engineer, with three skill chips for TypeScript, Next.js and LangGraph.
- **Availability** — An “Open to work” badge with a gently pulsing green dot.
- **Light and dark modes** — A keyboard-accessible toggle remembers the selected theme.
- **Responsive layout** — Actions stack on narrow phones. On desktop, the portfolio, email and social links share a row.
- **Live GitHub stats** — Public repositories, total stars, top language and three language chips ranked by repository count.
- **Copy email** — A confirmation appears after copying. If automatic copying fails, the address is available for manual selection.
- **Portfolio and social links** — Open my [portfolio](https://portfolio-me-nu-eight.vercel.app/), [GitHub](https://github.com/Raghunandan2813) or [LinkedIn](https://www.linkedin.com/in/raghunandan-kumar-730747253/) in a new tab from the card.
- **Paper pieces intro** — 24 fragments assemble into the card before the profile details appear. Click or press any key to skip.

## How to run

Open [index.html](index.html) directly in a browser. Alternatively, open the project folder in VS Code, right-click `index.html` and choose **Open with Live Server** if the extension is installed.

There are no project dependencies or build steps. An internet connection is needed to fetch fresh GitHub stats.

## Requirements checklist

| Assignment requirement | How the card meets it |
| --- | --- |
| Name, professional role and three technical skills | A heading and role identify Raghunandan Kumar as a Full Stack & Agentic AI Engineer. A list displays exactly three skills — TypeScript, Next.js and LangGraph. |
| Light/dark toggle | A native button switches themes. Its icon and `aria-pressed` state update together. |
| Responsive UI | Mobile-first CSS uses Flexbox for wrapping chips and actions, plus Grid for the compact desktop layout. Buttons stack below 380px. |
| Extra feature | The card fetches live GitHub data, totals stars across public repositories and ranks languages by repository count. |

## Technical decisions and why

### Single-file implementation

The assignment requires one `index.html`. Inline CSS, JavaScript and SVG keep the card portable and let it run directly in a browser without a build tool or external libraries.

### Theming without a flash

CSS custom properties define the palette. A `[data-theme="dark"]` override changes the colours across the card without duplicating component styles. The inline script in `<head>` sets the theme before the first paint so the page opens in the correct colours.

The card follows `prefers-color-scheme` until the visitor chooses a theme. It saves that choice in `localStorage` so it survives reloads. If storage is blocked, the toggle still works on the current page.

### GitHub data and error handling

The browser requests public data from the GitHub REST API without a token, keeping credentials out of the HTML. It fetches up to 100 repositories per page and reuses those results for both star totals and language rankings. Each non-fork repository with a primary language counts once toward that language.

A 10-minute `sessionStorage` cache reduces repeat requests and helps avoid rate limits. While data loads, placeholders reserve space for the results. A missing user (404), a rate limit (403 or 429) or a network failure produces a specific message and a **Retry** button. When GitHub supplies a reset time, the card displays it in the visitor’s local time.

### Paper pieces animation

The Web Animations API gives each piece its own starting position, rotation and delay. The script generates the irregular edges once and animates only `transform` and `opacity` to avoid recalculating layout on every frame. Once all 24 pieces land, the temporary layer fades away and the profile details appear in sequence.

A `sessionStorage` flag limits the intro to once per tab session. Clicking or pressing any key skips it immediately. The card skips the intro entirely when `prefers-reduced-motion: reduce` is active, and the profile remains visible if JavaScript is unavailable.
