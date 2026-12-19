<p align="center">
  <a href="https://r9inly.github.io/Decofy/"><img src="decofy-banner.jpg" alt="Decofy" width="100%"></a>
</p>

<h1 align="center">Try on every Discord decoration before you buy it</h1>

<p align="center">
  Decofy is a free website that shows how avatar decorations, nameplates, profile effects and frames look on <b>your</b> profile.
</p>

<h3 align="center"><a href="https://r9inly.github.io/Decofy/">Open Decofy</a></h3>

![Decofy's home page, with shop banners and a live profile preview](docs/home.jpg)

## How is Decofy better than Discord's shop preview?

Discord's shop is made for buying. Decofy is made for trying things on.

- **You see your whole look.** Mix a decoration, nameplate, effect and frame from any collection, all on one profile.
- **You get more to try.** Items from collections that already left the shop are here too.
- **You can change everything else.** Try a new picture, banner, name style, colors and bio with your items.
- **You can make your own.** Build banners, profile pictures and emojis, then download them.
- **You can share it.** Save your looks and send a friend a code.
- **You don't need an account.** Open the site and click.

### Side by side

| | Discord's shop preview | Decofy |
| --- | --- | --- |
| **See an item on your profile** | ✅ Yes | ✅ Yes |
| **Mixing items** | Mostly one item or bundle at a time | ✅ Any decoration, nameplate, effect and frame together |
| **Items that left the shop** | ❌ Only what's in the shop now | ✅ Older collections too |
| **Account** | Needs a Discord account | ✅ Works without one |
| **Trying a new picture, banner, colors or bio with the item** | ❌ Not part of the shop | ✅ Change it all on the same card |
| **Making your own banner, picture or emojis** | ❌ Not part of the shop | ✅ Three studios, with downloads |
| **Sending a friend your whole look** | ❌ Not part of the shop | ✅ Copy a share code |
| **Looks made by other people** | ❌ Not part of the shop | ✅ Community looks |
| **Buying and using the item** | ✅ Yes | ❌ No, Decofy is only for trying on |
| **New items** | ✅ Shows them first | Can take a while to show up |

**In short:** use Decofy to plan your whole look for free, then use Discord's shop to buy it. Discord's own preview is the most exact, so check it there before you pay.

## What it does

1. **Open the site.** There is nothing to install, and you don't need an account.
2. **Log in with Discord if you want to.** Your name, picture, banner, server tag, badges and public connections fill in. Your own decorations stay off, so you start fresh.
3. **Click an item to wear it, and click again to take it off.** The preview updates right away, with effects playing the way they do on Discord.

New to this? The [Help page](https://r9inly.github.io/Decofy/#help) explains everything in plain words and has a one-minute tour.

### Try things on
- More than 1,500 avatar decorations, nameplates, profile effects and profile frames
- Over 150 bundles you can wear in one click
- Buy on Discord buttons that open the item in Discord's shop
- Search, shop banners, newest items and a Shuffle button
- Saved looks, share codes, undo and redo
- A [What's new](https://r9inly.github.io/Decofy/#news) page, with an Update button when there's a newer version

### Make your own
| Tool | What it's for |
| --- | --- |
| [Banner studio](https://r9inly.github.io/Decofy/#banner) | Build a banner in layers, with name logos, GIFs and a live profile next to it |
| [Picture studio](https://r9inly.github.io/Decofy/#avatar) | Build a profile picture, cut it to a shape and see it at every size |
| [Emoji studio](https://r9inly.github.io/Decofy/#emoji) | Cut a picture into emojis that line up, or grab one from a code |
| [Text and markdown](https://r9inly.github.io/Decofy/#text) | Fancy fonts, colored text and a message preview |
| [Embed builder](https://r9inly.github.io/Decofy/#embed) | Design an embed and copy the JSON |
| [Rich Presence](https://r9inly.github.io/Decofy/#rpc) | Design your own activity and get the code to run it |
| [Community looks](https://r9inly.github.io/Decofy/#community) | Wear looks other people made, or share yours |
| [Profile lookup](https://r9inly.github.io/Decofy/#lookup) | See the profile of anyone who shares theirs on Lanyard |

![Banner studio, with a live Discord-style preview](docs/banner-studio.jpg)

It works on phones with touch controls, has light and dark mode, and exports pictures in up to 4K.

## Your privacy

- Decofy has no server and no database. Your profile and saved looks stay in your own browser.
- Logging in shares your basic profile and your connections. Decofy can't read your messages, post as you or change your account.
- Only connections you already show on your Discord profile appear.
- If you share a look with the community, it becomes a public post in this repository. Your connections and uploaded pictures are left out.
- Profile lookup sends the ID you type to [Lanyard](https://github.com/Phineas/lanyard). Pictures load from Discord, and fonts load from Google.

## Good to know

- Decofy only shows you how things look. To use an item on Discord, you still get it from Discord's shop.
- Discord doesn't share bios, pronouns or every badge with websites, so you can type those in yourself.
- Brand-new shop items can take a while to show up. If one is missing or looks wrong, [open an issue](https://github.com/r9inly/Decofy/issues).

## For developers

Plain HTML, CSS and JavaScript, with no build step.

| File | What's in it |
| --- | --- |
| `index.html` | The site, the profile preview and the built-in item list |
| `studio.js` | The banner, picture and emoji studios |
| `gif.js` | Reads and writes GIFs |
| `tools.js` | Community looks, lookup, markdown, embeds, Rich Presence, help and the tour |
| `news.json` | The What's new list. A new version at the top offers everyone an update |
| `shop.json` | Shop banners, bundles and new items the main list doesn't have yet |

<details>
<summary><b>Run your own copy</b></summary>

1. Fork this repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. For Discord login, create an app at [discord.com/developers/applications](https://discord.com/developers/applications). Under **OAuth2**, add your site's address as a redirect, then put your Client ID in `CLIENT_ID` in `index.html`.
4. In `tools.js`, change `REPO` to your own repository so community looks come from there.

The Client ID is public. Never put a client secret, bot token or account token in these files.
</details>

<details>
<summary><b>How new items get added</b></summary>

The page reads the newest [item list](https://github.com/pervertir/SillyTavern-Discord) each time it opens, and every 3 hours while it stays open. A copy is built in, in case the list can't be reached.

`shop.json` adds anything that list doesn't have yet, in the same format. Item ids start with `d` (decoration), `n` (nameplate), `e` (effect) or `f` (frame).
</details>

<details>
<summary><b>How to post an update</b></summary>

1. Open [news.json](news.json) and press the pencil to edit it.
2. Under the first `[`, paste this and change the words. The version has to be a new one.

```json
  {
    "version": "2.2",
    "date": "2026-12-20",
    "title": "What you added",
    "changes": [
      "First thing that changed.",
      "Second thing that changed."
    ]
  },
```

3. Press **Commit changes** and wait a minute or two.

Anyone with Decofy open gets an **Update** button within about 10 minutes, or when they come back to the tab. People who open it later see a note that links to What's new. Changes without a new version in `news.json` still go live, but nobody gets the button.
</details>

<details>
<summary><b>How community looks are approved</b></summary>

"Share my look" opens a new issue here. The look shows on the site once the issue has the `approved` label. Removing the label takes it down.
</details>

## Credits

- Made by [r9inly](https://github.com/r9inly)
- Item list from [pervertir/SillyTavern-Discord](https://github.com/pervertir/SillyTavern-Discord) (MIT, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md))
- Badge list from [mezotv/discord-badges](https://github.com/mezotv/discord-badges) (MIT), connection icons from [Simple Icons](https://simpleicons.org/) (CC0)
- December 2026 items looked up on [Shop Archives](https://yapper.shop/) and [Discosmetics](https://discosmetics.xyz/)

Decofy is a fan-made site. It is not affiliated with or endorsed by Discord. Item art belongs to Discord and its partners, and loads from Discord's servers.
