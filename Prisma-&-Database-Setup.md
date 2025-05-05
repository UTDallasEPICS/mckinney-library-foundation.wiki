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

### Pages Involved

- `prisma/schema.prisma`
- `migrations/` folder
- `.env`
- `server/api/` endpoints

---

### User Roles

Only team members working on backend/database logic should run migrations or inspect schema.

---

### Notes

- Ensure `DATABASE_URL` matches your environment (local vs production).
- Prisma uses `schema.prisma` as source of truth.
- Avoid pushing `.env` or local DB credentials.
- Prisma Studio is useful for manual testing.