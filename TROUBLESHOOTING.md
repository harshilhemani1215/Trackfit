# Troubleshooting

Common problems when setting up TrackFit, and how to fix them.

## "Registration failed" on the sign-up page

This is a generic message. The real reason is in the backend terminal.

1. Make sure the backend is running (`npm run dev` inside `backend/`) and shows `TrackFit API running on port 5000`.
2. Click **Create account** again and watch the backend terminal for the error.
3. Open the browser DevTools (F12), go to the **Network** tab, click the failed `register` request and read the **Response** tab.
4. Check that `VITE_API_URL` in `frontend/.env` uses the same port as `PORT` in `backend/.env`. Restart the frontend after editing `.env`.

## `ER_ACCESS_DENIED_ERROR` / "Access denied for user 'root'@'localhost'"

MySQL rejected the login. The username or password in `backend/.env` doesn't match your MySQL server.

1. Open `backend/.env` and set `DB_PASSWORD` to your real MySQL password (no quotes, no spaces). Leave it empty if your MySQL root user has no password.
2. Confirm the password works by logging in with MySQL Workbench or `mysql -u root -p`.
3. Save the file, then restart the backend: press `Ctrl+C` and run `npm run dev`.

If you forgot the root password, reset it using the MySQL documentation, or create a new MySQL user and use it in `DB_USER` and `DB_PASSWORD`.

## `ER_BAD_DB_ERROR` / "Unknown database 'trackfit'"

The database doesn't exist yet. Run this in MySQL:

```sql
CREATE DATABASE IF NOT EXISTS trackfit;
```

Then restart the backend.

## `ECONNREFUSED` when the backend starts

The MySQL server isn't running or the host and port are wrong.

- On Windows, open **Services**, find **MySQL80** (or similar) and start it.
- Check `DB_HOST` and `DB_PORT` in `backend/.env`.

## `npm error ENOENT ... package.json`

You ran an npm command in the wrong folder. `package.json` files live in `backend/` and `frontend/`, not in the project root.

```bash
cd backend    # for npm run dev / npm run seed
cd frontend   # for the frontend's npm run dev
```

## `secretOrPrivateKey must have a value`

`JWT_SECRET` is missing in `backend/.env`. Add any long random string and restart the backend.

## Frontend can't reach the API / CORS error

- Make sure the backend is running.
- Make sure `VITE_API_URL` points to the right host and port, including the `/api` part if your routes use it.
- Restart `npm run dev` in `frontend/` after changing `.env`.

## `npm run seed` fails

- Start the backend once first (`npm run dev`) so the tables are created.
- Run the seed from inside the `backend/` folder.
- Check that your database credentials in `backend/.env` are correct.

## I accidentally committed my `.env` file

1. Change your MySQL password and `JWT_SECRET` immediately, because they are now exposed.
2. Remove the file from Git tracking:

   ```bash
   git rm --cached backend/.env
   git commit -m "Remove .env from repository"
   git push
   ```

3. Make sure `.env` is listed in `.gitignore`.

The file may still exist in older commits, so changing the secrets in step 1 is what keeps you safe.
