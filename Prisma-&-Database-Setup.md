### Prisma & Database Setup

**User ensures the `.env` file includes a valid `DATABASE_URL` for the local SQLite database.**

```env
DATABASE_URL="file:./dev.db"
```

**User installs Prisma CLI (if not already installed):**

```bash
npm install prisma --save-dev
npx prisma
```

**User runs `npx prisma generate` to create the Prisma client from the schema.**

**User runs `npx prisma migrate dev --name init` to apply schema changes and create the SQLite database.**

- This will create `dev.db` in the project directory
- If a `seed.ts` script exists, it will populate initial data

**User can introspect an existing database schema using:**

```bash
npx prisma db pull
```

**User can open Prisma Studio to browse and edit data visually:**

```bash
npx prisma studio
```
---

### Pages involved:
- `prisma/schema.prisma`
- `migrations/` folder
- `.env`
- `server/api/` endpoints connected to DB

---

### User roles:
Only team members working on backend or database logic need to run migrations or inspect schema.

---

### Notes:
- Make sure the `DATABASE_URL` is correct for your local file path (default: `file:./dev.db`)
- Edit `schema.prisma` to update your database structure before migrating.
- Use Prisma Studio to verify test data or inspect changes.
- Do **not** commit your `.env` or `dev.db` to version control.