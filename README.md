# Clipline

Clipline turns Twitch and Kick VOD timestamps into clean, clickable links formatted for sharing in Discord. Add a title to each moment, generate the links, and copy the finished list.

## Features

- Find recent archived broadcasts for a Twitch channel using the Twitch API.
- Paste a Kick VOD URL directly; Kick VOD discovery is not built into the app.
- Enter moments using `MM:SS` or `HH:MM:SS` timestamps and a short description.
- Generate timestamped links for the selected VOD.
- Copy individual links or a Discord-ready list.
- Sign in with Twitch through Supabase Auth.
- Save, edit, and delete generated timestamp lists in a Supabase-backed dashboard.

## Requirements

- Node.js and npm.
- A Twitch Developer application.
- A Supabase project with Twitch OAuth configured.
- A Supabase `generated_links` table compatible with the fields used in `app/utils/database.js`, with row-level access policies appropriate to your app.

## Local setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env.local` in the project root, then fill in the values:

   ```dotenv
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   NEXT_PUBLIC_TWITCH_CLIENT_ID=your_twitch_client_id
   TWITCH_CLIENT_SECRET=your_twitch_client_secret
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
   ```

   The app also accepts `NEXT_PUBLIC_SUPABASE_ANON_KEY` as a fallback for the Supabase browser key. The server-side Twitch action reads `TWITCH_CLIENT_ID` as a fallback if `NEXT_PUBLIC_TWITCH_CLIENT_ID` is not set.

3. In Supabase Authentication, enable Twitch as an OAuth provider and configure its client credentials and callback URL. Add your local and production site URLs to the relevant redirect allowlists.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

## Commands

```bash
npm run dev    # Start the development server
npm run build  # Create a production build
npm run start  # Serve the production build
npm run lint   # Run ESLint
```

## How platform support works

- **Twitch:** The server action uses Twitch's Helix API and an app access token to find channels and archived broadcasts. The client secret must remain server-side.
- **Kick:** Paste a VOD URL in the expected `kick.com/channel/videos/video-id` format. Clipline formats the timestamp link; it does not currently discover Kick VODs through an official API.

Timestamps are converted to Twitch's time format or Kick's seconds-based `t` parameter. Validate the generated links before sharing them.

## Project structure

```text
clipline/
├── app/
│   ├── actions.js          # Server-side Twitch API access
│   ├── auth/               # OAuth callback route
│   ├── dashboard/           # Saved timestamp lists
│   ├── generator/           # Timestamp-link generator
│   ├── components/          # Shared UI
│   └── utils/               # Link formatting, auth, and Supabase data access
├── public/
├── package.json
└── README.md
```

## Security and deployment notes

- Never commit `.env.local`, Twitch client secrets, or privileged Supabase keys.
- The Supabase publishable/anonymous key is intended for browser use; protect user data with correctly configured database row-level security.
- Configure Twitch OAuth redirect URLs for each environment.
- The app uses an in-memory Twitch app-token cache. A server restart clears that cache and obtains a new token when needed.
- Review Twitch and Kick platform terms and API policies before public deployment.
