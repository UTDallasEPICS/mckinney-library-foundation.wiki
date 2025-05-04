**User ensures PostgreSQL is installed and running locally or on a remote host.**

**User creates or confirms access to a PostgreSQL database instance.**

**User updates the `.env` file with the correct `DATABASE_URL`.**

```env
DATABASE_URL="postgresql://username:password@localhost:5432/mckinney_library?schema=public"
```

**User installs Prisma CLI (if not already installed):**

```bash
npm install prisma --save-dev
npx prisma
```

**User runs `npx prisma generate` to create the client from the schema.**

**User runs `npx prisma migrate dev --name init` to apply migrations to the local database.**

- This will create tables defined in `schema.prisma`
- It may also seed the database if a `seed.ts` file is configured

**User can introspect an existing DB schema using:**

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
- Make sure `DATABASE_URL` points to the correct environment (local vs. production).
- Prisma uses the schema file (`schema.prisma`) as the source of truth — edit that first before migrating.
- Prisma Studio is helpful for manually testing new fields or debugging.
- Avoid committing `.env` files or pushing local DB URLs.