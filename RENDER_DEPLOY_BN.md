# JXE GLORY V3 — Render deployment

## Deploy with a free Render subdomain

1. Extract this ZIP and upload the complete folder to a **private GitHub repository**.
2. Sign in to Render and choose **New + → Blueprint**.
3. Connect the GitHub repository and select the branch containing `render.yaml`.
4. Render reads `render.yaml`, installs `requirements.txt`, and starts `python app.py`.
5. Wait until the service is **Live**. Open the generated `https://jxe-glory-v3.onrender.com` address (the exact hostname may differ if already taken).
6. Check `https://YOUR-SERVICE.onrender.com/api/ping`. A healthy service returns JSON with `pong: true`.

## Admin password

`render.yaml` generates a secret `ADMIN_PASSWORD` automatically. In Render, open the service's **Environment** page to reveal/reset that value. Use it for the admin login. Do not publish it or commit it to GitHub.

The built-in admin username remains `rai` for the user portal. The separate Admin Panel password is the `ADMIN_PASSWORD` environment variable.

## Important free-plan storage limitation

Render's free web service has an ephemeral filesystem. The app currently stores accounts, users, coupons, notices, token cache, and team state in local JSON files. Those files can be lost when the free service restarts, redeploys, or moves hosts. The free service can also spin down after inactivity. This ZIP does **not** pretend that free hosting provides permanent storage. For durable user/account data and 24/7 operation, use a persistent disk/database on a suitable paid service or migrate the JSON stores to a managed database.

## Keep the repository private

This project contains game-service protocol/client code and runtime account/token handling. Keep the repository private. Never upload real account credentials, access tokens, `accounts.json`, or generated runtime data.

## Files

- `app.py`: aiohttp web application entry point
- `templates/`: existing login, dashboard, console, and admin pages
- `assets/`: existing image assets
- `requirements.txt`: Python dependencies
- `render.yaml`: Render Blueprint configuration
