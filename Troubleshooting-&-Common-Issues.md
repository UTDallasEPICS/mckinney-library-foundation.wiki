**User encounters errors during local setup, development, or Prisma migration.**

**This page provides common problems and recommended fixes.**

---

### Common Issues & Fixes:

**🛑 `prisma generate` or `migrate` not working**  
- Ensure your `.env` has a valid `DATABASE_URL`  
- Check that PostgreSQL is running  
- Try deleting `node_modules` and `package-lock.json`, then run `npm install` again

**🧱 Can't connect to the database**  
- Make sure the DB server is running and listening on the correct port  
- Double-check your connection string (host, port, db name, credentials)  
- Try connecting with a GUI (like Postico or pgAdmin) to confirm

**🚫 Cannot add or edit donors/donations**  
- You might be logged in as a `Viewer` — only `Editor`, `Admin`, or `Main Admin` can make changes  
- Check the console for client-side validation errors

**⚠️ Prisma CLI not recognized**  
- Make sure you ran: `npm install prisma --save-dev`  
- Run Prisma commands with `npx prisma ...` instead of just `prisma ...`

**🧼 UI not updating after edit**  
- Check if the composable (e.g., `useDonations`) is refreshing data after update  
- Try a hard refresh (`Cmd + Shift + R` or `Ctrl + Shift + R`)

**🔄 Migration mismatch error**  
- You might have local schema changes that conflict with applied migrations  
- Run `npx prisma migrate reset` (⚠️ will wipe DB)  
- Or manually delete the `migrations/` folder and regenerate

**🔐 401 Unauthorized on API calls**  
- Your login token might be expired — try logging out and back in  
- Confirm that your role has permission to access the feature  
- Look for auth middleware in `server/api/`

---

### Pages involved:
- `.env`
- `prisma/`, `migrations/`
- `server/api/`
- `composables/`
- Any page using data fetch/mutate logic

---

### Notes:
- Most issues can be fixed by reinstalling node modules, checking the DB, and verifying `.env`
- Use Prisma Studio (`npx prisma studio`) to inspect real DB values when debugging
- Console logs and network tab are your friends — use DevTools!