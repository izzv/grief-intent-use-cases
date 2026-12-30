# grief — Privileged Intents Use Cases

Static page for grief's Discord privileged-intents review. It explains how grief uses the Server Members, Presence and Message Content intents, with screenshots from a live Discord test server.

Live URL: <https://discord.grief.lat>

## Files

- `public/index.html` — the page (HTML and styles, no build step).
- `public/assets/` — seven Discord screenshots, the grief icon, and the `grief` logo SVGs for the dark and light themes.
- `public/icon.png` — favicon.
- `wrangler.jsonc` — Cloudflare Workers configuration (static assets Worker `grief-intent-use-cases`, custom domain `discord.grief.lat`).

## Deploy to Cloudflare Workers

You need Node.js 20 or newer, a Cloudflare account with the `grief.lat` zone, and access to that account.

```bash
npm install
npx wrangler login
npx wrangler deploy
```

`wrangler.jsonc` uploads `public/` as an assets-only Worker and attaches `discord.grief.lat` as a Custom Domain. If your login has more than one Cloudflare account, pass the account that owns `grief.lat`:

```bash
CLOUDFLARE_ACCOUNT_ID=<account-id> npx wrangler deploy
```

On Windows PowerShell, set `$env:CLOUDFLARE_ACCOUNT_ID = "<account-id>"` before running the deploy.

If the domain is not attached automatically, open **Cloudflare Dashboard → Workers & Pages → grief-intent-use-cases → Settings → Domains & Routes** and add `discord.grief.lat` as a Custom Domain.

To test locally:

```bash
npm run dev
```

## Cloudflare Workers Builds (Git deploy)

Connect this repository in **Workers & Pages → Create → Workers → Import a repository** (or connect it to the existing `grief-intent-use-cases` Worker):

- Root directory: `/`
- Build command: leave empty (or `npm install`)
- Deploy command: `npx wrangler deploy`

No secrets, bindings or environment variables are needed.

## Notes

- The page follows the docs.grief.lat look: dark theme by default with a light theme toggle, left section sidebar, right "On this page" rail and a mobile navigation drawer. It uses the Outfit, Unbounded and JetBrains Mono fonts from Google Fonts and falls back to system fonts if they are unavailable.
- Internal section anchors used in the Discord Developer Portal form: `#server-members`, `#presence`, `#message-content`, `#privacy`.
- Deletion and privacy wording follows <https://grief.lat/privacy> and <https://grief.lat/data-deletion>. Update the page if those policies change.
