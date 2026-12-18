# Raghunandan Kumar — Profile Card QA

## Summary

The card fits on all tested desktop screens, including a 1366 × 768 laptop. The theme, GitHub data, clipboard, links, keyboard navigation and skip controls passed the checks below. **Cold-start animation timing remains inconsistent** in headless mobile emulation.

Tested [index.html](index.html) on Windows with Playwright and headless Microsoft Edge 159.0.4402.55. Tests used a local HTTP server and a separate direct-file check. The browser tests ran outside the project. The page has no new dependencies.

## Findings and fixes

| Finding | Change | Retest |
| --- | --- | --- |
| A 64-character name and an 80-character skill made the card 816px tall on a 768px-high laptop. | Tightened spacing, line height and chip padding on short desktop screens. Kept text wrapping and allowed the card to grow. | The stress case fits at 739px with no document scrolling. |
| At 320px, the language column wrapped and the card grew by 48px when the statistics arrived. | Reduced side margins and gave the language column a larger share of the grid. | The sample card stayed at 1,061px throughout loading. |
| On desktop, Tab jumped down to GitHub Stats and back up to the social links. | Used row-based grid reading order and added a DOM-order fallback for browsers without that CSS feature. | Keyboard order follows each layout. Both the normal and fallback paths were exercised. |
| Retry disappeared while loading, moving keyboard focus to the document body. | Keep Retry focused and unavailable during the request. Ignore repeat activations, retain focus after failure and move it to the GitHub heading link after success. | Repeated failures kept focus on Retry. Successful recovery focused the heading link. |
| The page requested a missing favicon, producing a 404 on a normal visit. | Added an inline SVG favicon. | The normal live API run had no console warnings or errors. |
| The page tried to contact GitHub even when the browser already reported being offline. | Check the browser's offline signal before fetching. Keep the network-error handler for connections that fail during a request. | Offline Retry showed the network message without sending a request. |
| An initial resize event cancelled the intro on touch screens even when the viewport had not changed. This also consumed the session flag. | Compare actual viewport dimensions before skipping. | Both phone sizes played the intro. A genuine resize still revealed the card immediately. |
| A slow first paint could delay the animation and trigger its safety timeout. | Limited SVG rendering to pieces that intersect the header, synchronised flight start times and shortened the final stagger when little time remained. | Repeat runs met the target. A cold mobile run still exceeded 1.6 seconds. See timing details below. |

## Responsive layout

All dimensions are CSS pixels. The layout tests used the same three language chips across viewports so live data changes would not affect the comparison. The stress test replaced the name and one skill with unbroken strings of 64 and 80 characters in the test browser only.

| Viewport | Normal card width × height | Stress-test height | Page scrolling |
| --- | --- | --- | --- |
| 320 × 568 | 288 × 1,061 | 1,248 | Vertical only |
| 375 × 812 | 343 × 945 | 1,176 | Vertical only |
| 768 × 1,024 | 448 × 655 | 816 | None |
| 1,024 × 768 | 448 × 612 | 739 | None |
| 1,366 × 768 | 448 × 612 | 739 | None |
| 1,440 × 768 | 448 × 612 | 739 | None |
| 1,440 × 900 | 448 × 655 | 816 | None |

No horizontal overflow, clipped test strings or overlapping controls were detected. Phone scrolling is intentional. The touch tests used a device scale factor of 2. These measurements can vary with fonts, zoom and language names.

## Theme and storage

- With empty storage and a dark system preference, the first three sampled frames showed the dark palette and night landscape. Switching the system preference to light changed the page to daylight.
- Enter selected dark mode. Reloading with a light system preference restored the saved dark choice from the first sampled frame. Space switched back to light. The icon, landscape, theme colour metadata and `aria-pressed` state agreed.
- A separate direct-file test opened `index.html`, changed the theme and reloaded. The choice persisted in Edge.

## GitHub data and recovery

| Check | Observed result |
| --- | --- |
| Live public API for `Raghunandan2813` | Both requests returned HTTP 200. The snapshot showed 44 public repositories and 14 stars. JavaScript led with 17 repositories, followed by TypeScript with 10 and HTML with 6. Live values can change. |
| Simulated 101-repository response | One user request and two repository pages produced 117 stars. Forks and repositories with no language contributed to stars and were excluded from the language ranking. |
| Cache | An immediate reload kept the request count at three. Forcing the 10-minute entry to expire and reloading raised it to six. |
| Invalid username | A test username with a simulated 404 showed “GitHub user not found.” and Retry. |
| Offline and connection failure | Browser offline mode and an interrupted request each produced a connection message and Retry. |
| Rate limit and recovery | A simulated 403 displayed the local reset time. Returning a successful response on the next Retry restored the statistics. |

## Intro and accessibility

- The intro created 24 pieces. During the handoff, sampled frames showed an opaque, visible card behind the fading layer. No sampled frame showed the content and fragments fading together. The overlay was removed afterward.
- Reloading in the same tab created no fragments. A click, an ordinary keypress and enabling reduced motion mid-animation each revealed the final card. Starting with reduced motion created no fragments or running animations.
- With JavaScript disabled, the profile, selectable email, portfolio, social links and GitHub heading link remained visible. The inactive theme and copy controls and loading placeholders were hidden. Live stats and automatic copying need JavaScript.
- Desktop Tab order was theme, portfolio, copy, GitHub icon, LinkedIn icon, then GitHub Stats. On mobile, GitHub Stats precedes the social icons. Keyboard focus had a visible 3px outline. Enter and Space activated the buttons.
- Clipboard readback matched `raghu9555k@gmail.com`. Blocking the Clipboard API exercised the fallback copy command. Blocking both paths selected the full address for manual copying. Toast feedback cleared after three seconds.
- All four links opened separate tabs at the expected URLs with `noopener noreferrer` and no opener. The test intercepted destination responses, so it verified navigation and tab isolation without testing third-party site availability.

## Remaining limitations

- **Cold mobile timing** — the final 375px touch run in a fresh browser took about 1.93 seconds and included a 1.10-second gap between sampled frames. A plain control page in a separate fresh browser also paused for 316ms. The control does not explain the full delay. Repeat 375px and desktop runs took about 1.54 and 1.52 seconds. Smoothness on physical phones remains unverified.
- **Console** — normal runs produced no application exceptions, warnings or errors. Edge reported the deliberately simulated HTTP 404 and 403 responses as failed network resources. The page handled both responses and offered Retry. Browser network diagnostics were not suppressed.
- **Coverage** — these checks cover Edge on Windows with emulated touch screens. They do not establish compatibility with every browser or replace testing with a screen reader.
