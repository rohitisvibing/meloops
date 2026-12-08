# Meloops

**The best bits of songs, on repeat.**

Meloops is a mobile-first web app for playlists of song *moments*. Paste a YouTube or Spotify link, mark where your favourite part starts and ends, and save it. Press play and Meloops runs through your moments back to back. Each song starts at your start time, stops at your end time, and the next one begins.

**Try it:** [meloops.vercel.app](https://meloops.vercel.app)

<p>
  <img src=".github/screenshots/login.jpg" alt="Sign-in screen with sunset bands and a Continue with Google button" width="200">
  <img src=".github/screenshots/home.jpg" alt="Home screen with a paste box for song links" width="200">
  <img src=".github/screenshots/create.jpg" alt="Trimmer with the video, an LCD showing 00:30 to 01:00 and a tape strip" width="200">
  <img src=".github/screenshots/dock.jpg" alt="Playlist with the player dock playing a moment" width="200">
</p>

## Features

- **Paste any song link.** YouTube, YouTube Music (including Shorts and `youtu.be` links) and Spotify tracks. Title, artist, artwork and length are filled in for you. A `?t=` timestamp in a YouTube link becomes the start time.
- **Trim on a tape strip.** The real song plays inside the app while you drag the start and end tabs, tap **Mark start** / **Mark end** during playback, or loop the moment while you fine-tune it.
- **Continuous playback.** Moments play back to back, with repeat modes Off, Repeat all and Repeat one.
- **Playlists.** Create, rename, duplicate, reorder by dragging and delete. Like, dislike or favourite any moment, and search your library by song, artist or note.
- **Sharing.** Turn on a playlist's link and anyone can play it. Signed-in friends can save it to their **Shared** tab.
- **Spotify Premium, optional.** Connect Spotify after sign-in to play whole Spotify songs in the app. Without Premium you get Spotify's 30-second previews and an **Open in Spotify** button. YouTube songs play with no setup.
- **Demo mode.** Without a Supabase project the app runs with sample data stored in your browser, no sign-in needed.

<p>
  <img src=".github/screenshots/library.jpg" alt="Library listing saved moments with time ranges" width="200">
  <img src=".github/screenshots/trim.jpg" alt="Editing a moment with like, dislike and favourite buttons" width="200">
  <img src=".github/screenshots/welcome.jpg" alt="Connect Spotify step with Connect and Skip buttons" width="200">
</p>

## How it plays music

Meloops never downloads or stores audio. Every second of music comes from the official players embedded in the page:

- **YouTube:** the YouTube IFrame Player API. The video stays visible (at least 200 × 200 px) while it plays, as YouTube's terms require.
- **Spotify:** the Spotify Web Playback SDK for Premium accounts, otherwise the Spotify embed.

The database stores only a song's ID, your labels and your start and end times.

## Built with

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Supabase (Google sign-in and Postgres with row-level security), deployed on Vercel.

## Run it yourself

### Quick start (demo mode)

You need Node.js 20 or newer.

```bash
git clone https://github.com/rohitisvibing/meloops.git
cd meloops
npm install
cp .env.example .env.local
npm run dev -- -H 127.0.0.1
```

Open http://127.0.0.1:3000. With the Supabase values left empty, the app runs in demo mode with sample playlists. YouTube moments play right away.

> Use `127.0.0.1`, not `localhost`. Spotify only accepts loopback IP addresses as local redirect URIs.

### Add sign-in and saved playlists (Supabase)

1. Create a project at [supabase.com](https://supabase.com).
2. In the SQL editor, run `supabase/migrations/0001_init.sql`, then `supabase/migrations/0002_media_provider.sql`.
3. Create a Google OAuth client in [Google Cloud Console](https://console.cloud.google.com/apis/credentials):
   - Authorized JavaScript origin: `http://127.0.0.1:3000`
   - Authorized redirect URI: `https://<project-ref>.supabase.co/auth/v1/callback`
4. In Supabase, go to **Authentication → Providers → Google**, turn it on and paste the client ID and secret.
5. In **Authentication → URL Configuration**, set the Site URL to `http://127.0.0.1:3000` and add the redirect URL `http://127.0.0.1:3000/auth/callback`.
6. In `.env.local`, set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (from **Project Settings → API**).

### Add Spotify (optional)

1. Create an app in the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and add the redirect URI `http://127.0.0.1:3000/api/spotify/callback`.
2. Under **User Management**, add the email of each Spotify account that will sign in.
3. In `.env.local`, set `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` and `SPOTIFY_REDIRECT_URI`.
4. Generate `SPOTIFY_TOKEN_KEY` with `openssl rand -base64 32` and add it to `.env.local`.

Spotify apps start in Development Mode, which allows up to 5 hand-added accounts. Opening it to everyone requires Spotify's extended quota, which Spotify grants only to registered businesses.

### Environment variables

| Variable | Required | What it's for |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | For sign-in | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | For sign-in | Supabase publishable (anon) key |
| `NEXT_PUBLIC_DEMO_MODE` | No | Set to `1` to force demo mode |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | For Spotify | Spotify app credentials |
| `SPOTIFY_REDIRECT_URI` | For Spotify | `<your-url>/api/spotify/callback` |
| `SPOTIFY_TOKEN_KEY` | For Spotify | 32 random bytes, base64, for encrypting Spotify tokens |
| `SPOTIFY_MARKET` | No | Two-letter country code for track lookups (default in example: `IN`) |
| `YOUTUBE_API_KEY` | No | Reads video length up front; otherwise read from the player |

### Deploy to Vercel

1. Import the repo in [Vercel](https://vercel.com/new) and add the variables from `.env.local`, with `SPOTIFY_REDIRECT_URI` set to `https://<your-app>.vercel.app/api/spotify/callback`.
2. Add your deployed URL everywhere you added `127.0.0.1:3000`:
   - Supabase: Site URL and the `/auth/callback` redirect URL
   - Google OAuth: Authorized JavaScript origins
   - Spotify: Redirect URIs

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run lint` | Lint the code |
