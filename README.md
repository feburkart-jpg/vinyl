# Spinning vinyl display: iPad + Spotify

One self-contained file, `index.html`. Search for an album; a glossy record in colours taken from its cover lifts onto the platter, the old one is lifted off, and the album plays through Spotify on your iPad, then out to your Bluetooth speaker.

Without Spotify connected it runs in preview mode and uses the example records, which is how the claude.ai preview works. Spotify can't be reached from inside that preview, so for music it has to be hosted on its own https address (step 2).

## How it fits together

iPad Safari (this page) → Spotify Web API → **the Spotify app on the same iPad** → Bluetooth speaker.

Spotify doesn't allow its in-browser player on iPhone or iPad, so the page acts as a remote control for the Spotify app. The Spotify app does the playing, and sound goes to whatever speaker the iPad is connected to.

## Setup (about 15 minutes, once)

### 1. Make a Spotify developer app
1. Go to https://developer.spotify.com/dashboard and log in with your **Premium** account. Since Feb 2026, the app owner needs Premium.
2. Click **Create app**. Use any name and description (e.g. "Record display").
3. Leave **Redirect URI** for step 3. Under "Which API/SDKs are you planning to use?", tick **Web API**. Accept the terms and save.
4. Open the app's **Settings** and copy the **Client ID**. You do not need the Client Secret, so never put it in the page.
5. Under **User Management**, add your own Spotify email if it isn't already listed. Personal-tier apps allow at most 5 users, and only listed users can sign in.

### 2. Host the page on https
Spotify only accepts https redirect addresses (or `http://127.0.0.1:<port>` on the same computer, which doesn't help an iPad). Either option is free:

- **GitHub Pages:** create a **public** repo (e.g. `vinyl`), upload `index.html`, then go to Settings → Pages → Deploy from branch `main` / root. Your address will be `https://<your-username>.github.io/vinyl/`.
- **Netlify Drop:** sign up at netlify.com, then drag the `vinyl-display` folder onto https://app.netlify.com/drop. You get an address like `https://something.netlify.app/`.

### 3. Tell Spotify the address
1. Open your hosted page, then open **Settings** (the sliders icon). It shows **"Redirect URI to paste"**, for example `https://<you>.github.io/vinyl/`.
2. In the Spotify dashboard, go to your app's Settings → Redirect URIs, paste that exact text, then **Add** and **Save**. It must match character for character, including the trailing `/`.

### 4. Connect on the iPad
1. Pair the Bluetooth speaker with the iPad (Settings → Bluetooth).
2. Open the **Spotify app**, play any song for a second and pause it. This wakes the app up as a "device" the page can control.
3. Open your hosted page in Safari → Settings → paste the Client ID → **Connect Spotify** → approve.
4. Tap the search button, type an album, and pick it. The record swaps in and the album starts.
5. Optional: Share → **Add to Home Screen** gives you a full-screen app icon. The Home Screen app keeps its own sign-in, separate from Safari, so connect once from inside it. If sign-in from there bounces you into Safari and doesn't come back, use it in Safari instead.

## Day to day
- **Play/pause, skip:** the buttons on screen control Spotify. Pausing or changing the album in the Spotify app also updates the record within about 4 seconds.
- **Starting the first album:** iPadOS puts the Spotify app to sleep whenever it isn't playing, and a sleeping app ignores remote commands. If the record shows "didn't start", tap **Open in Spotify**, press play there, and switch back. The record follows along. While Spotify keeps playing in the background, picking new albums here works directly.
- **"No Spotify device found":** iPadOS puts the Spotify app to sleep after it has sat idle for a while. Open it, tap play, and come back.
- **Colours:** the record button (two circles) lets you adjust vinyl, label, text colour and finish (solid, translucent, marbled, splatter), or pick from the cover's colours. Your choices are remembered per album on that iPad.
- **Clean display:** controls fade after 6 seconds; tap to bring them back. Settings → Hide controls hides them fully, and a double-tap shows them again. The screen stays awake while a record plays.
- Sign-in lasts about 6 months (Spotify refresh tokens). After that, press Connect again.

## Later: Raspberry Pi + RFID
The page still has the hooks for that build: `window.vinyl.play({id|title,artist,uri,...})`, `vinyl.pause()`, `vinyl.resume()`, or open with `?ws=ws://localhost:8765` and send those as JSON (`type`: `album` | `pause` | `resume`). `?kiosk=1` starts with the controls hidden.
