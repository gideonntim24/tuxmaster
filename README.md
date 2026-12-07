# TuxMaster website

Gaming creator site for TuxMaster (Gideon Ntim). Plain HTML, CSS and JavaScript, no build step and no backend.

## Structure

```
index.html        pages: Home, Mini Games, Links (switched with #home, #games, #links)
css/styles.css    all styling (light and dark themes)
js/main.js        page routing, video rows, Mini Games
assets/logo.png   TuxMaster logo
```

## Run it locally

Open `index.html` in a browser. That's it.

## Put it online (free)

- **Netlify:** drag this whole folder onto app.netlify.com/drop.
- **GitHub Pages:** push the repo, then Settings > Pages > deploy from the `main` branch, root folder.
- **Own domain:** buy one (e.g. tuxmaster.com) and add it in your host's domain settings.

## Things you can edit

All in `js/main.js`:

- `TOP_SUPPORTER`: `{name:'Name', amount:'£25'}` for the Top supporter card.
- `TT` and `YT`: the scrolling TikTok and YouTube rows. YouTube: `{id:'VIDEO_ID', title:'...'}`. TikTok: `{url:'https://www.tiktok.com/@gideonntim24/video/...', img:'assets/thumb.jpg'}`. Empty entries show your logo and link to your channels.
- `DB`: the streamer list for Guess the Streamer. Use `null` for anything unverified (it shows "Unknown"). Only add stats from reliable public sources, and set `asOf` to the date.
- `TRIVIA`, `TFQ`, `CLUES`: questions for Gaming Trivia, True or False and Name That Game.

About me text is in `index.html`.

## What is not built

Needs a backend (database, login, server), so it is not in this version: accounts, shared leaderboards, achievements, admin dashboard, live Twitch status, contact form, OBS donation alerts. Scores are saved in each visitor's own browser only.
