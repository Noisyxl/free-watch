# free.watch

A guide to phone plans, banks and shops that already include Netflix and Disney+. US, UK and Poland.

Plain HTML, no build step. Import the repo in Vercel and press Deploy.

Independent site, not connected to Netflix or Disney. It never asks for a password or a card. Names and logos belong to their owners.

## How the guide opens

1. The visitor pastes the link to the post in `POST` (in `data.js`).
2. The visitor follows the account in `FOLLOW` (in `data.js`).

Without X keys the guide opens when the visitor comes back from X. That does not prove the follow.

## Turn on the real follow check (Vercel)

1. Make an app at https://console.x.com and buy credits.
2. Turn on OAuth 2.0, type "Web App", permission "Read".
3. Callback URL: `https://YOUR-DOMAIN/api/callback`
4. In Vercel add `X_CLIENT_ID` and `X_CLIENT_SECRET` under Environment Variables. Never put them in this repo.
5. Redeploy. `/api/status` must show `"ready":true`.

## Change the offers

All offers are in `data.js`, in `WAYS`. They change often: check them, then update `CHECKED`. An offer with `end` hides itself after that day.
