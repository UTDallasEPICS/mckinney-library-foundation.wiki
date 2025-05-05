### Project Structure Overview

**User opens the root directory of the project: `mckinney-library-nuxt-app/`.**

**User reviews the folders that define the structure of the Nuxt application.**

**User becomes familiar with where to find and edit frontend, backend, and config logic.**

---

### Pages Involved

- Root: `mckinney-library-nuxt-app/`
- Nuxt core folders: `pages/`, `components/`, `layouts/`, `server/`, `composables/`, `public/`
- Tooling folders: `prisma/`, `migrations/`, `.env`, `nuxt.config.ts`, `tsconfig.json`

---

### Folder Overview

**pages/**  
Route-based Vue components. Nuxt maps files here to routes (e.g., `pages/donations/index.vue` → `/donations`).

**components/**  
Reusable UI components (forms, tables, buttons).

**layouts/**  
Shared layouts like `default.vue`.

**composables/**  
Reusable Vue logic like `useDonations.ts`.

**server/**  
Backend API logic and endpoints (e.g., `donations/[id].ts`).

**prisma/**  
Contains `schema.prisma` and Prisma migration files.

**migrations/**  
Tracks database changes via Prisma.

**public/**  
Static files like icons and images.

**nuxt.config.ts**  
Main Nuxt config (modules, plugins, settings).

**app.vue**  
Root Vue wrapper.

---

### User Roles

All developers should understand the folder structure.  
No role-based restrictions apply here.

---

### Notes

- Nuxt auto-imports components/composables.
- `pages/` controls routing — no manual router config.
- `server/` replaces Express — backend handled inline.