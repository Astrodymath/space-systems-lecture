# Introduction to Space Systems: the pages of a guest lecture

A guest lecture given by Dr. Vlad Martinusi in *Introduction to Space Systems* at the Technion on 7 December 2026.

**The website: <https://astrodymath.github.io/space-systems-lecture/>**

The site holds the interactive pages shown in class. In class each page is open for a few minutes; the pages are made to be explored afterwards, at your own pace.

## How the site is laid out

- **`index.html`** opens the lecture on its first page. Each page fills the window.
  - **Moving through a page.** Page Down, the right arrow or the space bar runs the page step by step. On a touch screen, the small arrows at the sides do the same.
  - **Between pages.** After a page's last step, the next press opens the next page. Page Up on a page's first step goes back to the page before.
  - **Full screen.** F11 makes the browser full screen, and it stays so from page to page.
- **`pages/`** holds the pages themselves. Each one is a single file with its maps, photographs and music built in, so it also works with no network. Each page also works on its own.

## Versions

| Page | File | Version |
|---|---|---|
| The window of the ISS | `pages/iss-window.html` | 01.04 |
| From the plaza to space | `pages/plaza-zoom.html` | 01.16 |
| Space systems schematics | `pages/space-schematics.html` | 01.13 |
| Cutting the cone | `pages/cutting-the-cone.html` | 01.04 |
| Newton's cannon: the game | `pages/cannon-game.html` | 01.02 |
| The orbit zoo | `pages/orbit-zoo.html` | 01.07 |
| The sky right now | `pages/live-sky.html` | 01.05 |
| The magnetic shield | `pages/magnetic-shield.html` | 01.06 |
| Bz and magnetic reconnection | `pages/bz-reconnection.html` | 01.01 |
| Israel in space | `pages/israel-in-space.html` | 01.06 |
| Inside a satellite | `pages/satellite-anatomy.html` | 01.04 |
| The breathing atmosphere | `pages/breathing-atmosphere.html` | 01.04 |
| Arnold | `pages/arnold.html` | 01.00 |
| Flybys | `pages/flybys.html` | 01.05 |

The pages are built elsewhere and copied here by `build.py`. The copies carry small hooks that tell the site when a page has passed its first or last step. A page opened on its own behaves as before.

## Licence

CC BY-NC 4.0. The logos are not covered. The material built into the pages keeps its own licence. See [LICENSE.md](LICENSE.md) for the details.
