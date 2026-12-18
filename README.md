# Decofy

A Discord profile try-on site. It is one file, `index.html`, with no build step.

## New items
The page reads the newest item list each time it opens, and every 3 hours while it stays open:
https://github.com/pervertir/SillyTavern-Discord (MIT). New releases appear after that list adds them.
A copy is built into the page in case the list can't be reached. To use another list, change `LIVE` in `index.html`.

## Shop banners and brand-new items
`shop.json` adds things the item list doesn't have yet: `banners`, `bundles`, and items in the same format as the main list.
Item ids start with `d` (decoration), `n` (nameplate), `e` (effect) or `f` (frame). Banner images load from Discord's servers.

December 2026 item details were looked up on [Shop Archives](https://yapper.shop/).

## Host it on GitHub Pages
1. Put these files in a public repository.
2. Open Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

## Log in with Discord
1. Create an application at https://discord.com/developers/applications
2. Under OAuth2, add your site's address as a redirect, for example `https://r9inly.github.io/Decofy/`.
3. Put the Client ID in `CLIENT_ID` in `index.html`. The login button then appears.
The Client ID is public. Never put a client secret, bot token or account token in this file.
