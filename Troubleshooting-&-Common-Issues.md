# 🛠️ Troubleshooting & Common Issues

**User encounters errors during local setup, development, or Prisma migration.**  
**This page provides common problems and recommended fixes.**

---

## 🚨 Common Issues & Fixes

### 🛑 `prisma generate` or `migrate` not working
- Ensure your `.env` has a valid `DATABASE_URL`
- Confirm PostgreSQL is running (or SQLite if used in your project)
- Delete `node_modules` and `package-lock.json`, then run `npm install` again

### 🧱 Can't connect to the database
- Verify the DB is running and listening on the correct port
- Double-check connection string details (host, port, db name, credentials)
- Use a GUI like Postico or pgAdmin to confirm connection manually

### 🚫 Cannot add or edit donors/donations
- Make sure you're logged in as `Editor`, `Admin`, or `Main Admin`
- Viewer role cannot make changes
- Check browser console for validation or auth errors

### ⚠️ Prisma CLI not recognized
- Install it using: `npm install prisma --save-dev`
- Always use Prisma commands with `npx`, e.g., `npx prisma generate`

### 🧼 UI not updating after edit
- Check if the relevant composable (e.g., `useDonations`) is calling its fetch method after update
- Try a hard browser refresh (`Cmd + Shift + R` or `Ctrl + Shift + R`)

### 🔄 Migration mismatch error
- Local schema may differ from applied migrations
- Run `npx prisma migrate reset` to reset and apply latest schema (⚠️ wipes data)
- Alternatively, delete `migrations/` and regenerate from scratch

### 🔐 401 Unauthorized on API calls
- Login token may be expired — log out and back in
- Confirm your role has access to the feature/API
- Middleware (e.g., `middleware/auth.ts`) might be blocking the call

---

## 📄 Pages Involved

- `.env`  
- `prisma/`, `migrations/`  
- `server/api/`  
- `composables/`  
- Pages with fetch/update functionality

---

## 📝 Notes

- Reinstalling node modules and checking your DB config solves most setup issues
- Use `npx prisma studio` to view real DB data and debug faster
- Console logs and browser DevTools are essential tools for tracing frontend bugs