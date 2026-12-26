# M K Enterprise Stock Manager — web-based app

This is the web-based version. It runs on a small Node.js server, stores business data in one file on the server, and lets you log in from any browser that can reach the server.

## Run it on your computer (web browser, same Wi-Fi)

Requires Node.js 20 or newer.

```bash
cd server
npm install
npm run setup -- mahesh "YourStrongPassword123"
npm start
```

Open **http://localhost:3000** in Chrome or Edge and sign in.

To open it from another computer on the same Wi-Fi, use `http://<server-computer-IP>:3000` and allow port 3000 in the firewall.

## Put it on the internet (access from any computer)

Use Railway Hobby (about $5/month, 5 GB volume) or Render paid (about $7/month plus disk). Do not use Render's free web service for real data because its disk is temporary.

1. Upload the `server` folder to a new GitHub repository.
2. Railway → New Project → Deploy from GitHub repo.
3. Build command: `npm install` — start command: `node server.js`.
4. Add a Volume mounted at `/app/data`.
5. Set variables: `NODE_ENV=production` and `SESSION_SECRET` (a long random string).
6. Open the Railway shell and run: `npm run setup -- mahesh "YourStrongPassword123"`.
7. Settings → Networking → Generate Domain. Open the `https://...` address and log in.

To connect a custom domain, see `Guide.md` / the earlier domain steps: add the domain in Railway, then create both the CNAME and TXT records at your registrar.

## Login

- Username and password are created by `npm run setup`.
- Passwords are stored as bcrypt hashes.
- Login uses a signed HttpOnly cookie; data APIs reject requests without a valid login.
- Change the password in the app under **Settings → Change password**.
- If you forget the password, run `npm run setup -- <username> <new password>` again; business data is not deleted.

## Backups

- In the app: Settings → Export backup (JSON) / Download Excel workbook.
- On the server: `data/state.json`, with a daily copy in `data/backups/state-YYYY-MM-DD.json`.
