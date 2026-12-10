# QuantShips

Battleship, but every ship is in two places at once. Your shot decides which one is real.

A free browser game: one page, no build step, no server, no tracking. It works offline once loaded and can be installed like an app on phones and computers.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole game |
| `fonts/` | The game's fonts, hosted with the site (no Google Fonts requests) |
| `icons/` | Favicon and app icons |
| `og.png` | The picture shown when the link is shared on X, Discord, WhatsApp and so on |
| `manifest.webmanifest` | Lets people "install" the game on their phone or computer |
| `sw.js` | Offline support |
| `404.html` | The "page not found" page |
| `robots.txt`, `.nojekyll` | Housekeeping for search engines and GitHub Pages |

## Put it online with GitHub Pages (free, about 5 minutes, no coding)

1. Sign in at [github.com](https://github.com) (or create a free account).
2. Click **+** (top right), then **New repository**. Name it `quantships`, set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip the QuantShips site zip, open the folder, select **everything inside it** (including the `fonts` and `icons` folders), and drag it onto the page. Then click **Commit changes**.
5. Go to **Settings**, then **Pages**. Under "Build and deployment", set **Source** to *Deploy from a branch*, **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
6. Wait 1–2 minutes and refresh. Your site's address appears at the top of that page: `https://vautl.github.io/quantships/`

`.nojekyll` is a hidden file and may not be selected when you drag files on a Mac. That's fine; the site works without it.

## Link previews

The preview picture and page address are already set to `https://vautl.github.io/quantships/`. If you rename the repository or add your own domain, update the addresses in the `og:url`, `canonical`, `og:image` and `twitter:image` lines of `index.html`.

## Updating the game later

1. Upload the changed files to the repository (same "Add file", "Upload files" flow) and commit.
2. Open `sw.js` and change `qs-v1` to `qs-v2` (then `qs-v3`, and so on, each time). This makes returning players get the new version instead of the copy saved for offline play.

## Using your own domain (optional)

Buy a domain (for example quantships.com) from any registrar. In the repository, go to **Settings**, then **Pages**, then **Custom domain**, type your domain and save. Then follow GitHub's on-screen instructions to add the DNS records at your registrar, and tick **Enforce HTTPS** once it's available. Update the `og.png` addresses to the new domain.

## Notes

- **Privacy:** the site sets no cookies and sends no analytics. It only saves the player's captain name in their own browser.
- **Quick Match** pairs the player with a computer opponent under a random captain name. There is no server.
