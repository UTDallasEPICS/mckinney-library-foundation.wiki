### 🔌 Third Party Integrations

This project uses several third-party tools and libraries to manage authentication, database operations, and development workflows.

---

### 🛡️ Auth.js (Authentication)

- **Purpose**: Handles user login and authentication logic.
- **Usage**: Enables secure user sessions and supports role-based access (Viewer, Editor, Admin, Main Admin).
- **Integration**: Used within the Nuxt app to protect routes and restrict actions based on roles.

---

### 🧬 Prisma (ORM)

- **Purpose**: Provides a type-safe, declarative way to interact with the PostgreSQL database.
- **Usage**:
  - Generates types and client functions based on the schema
  - Manages schema migrations and data seeding
- **Integration**: The Prisma CLI is used for migration and introspection. Data fetching logic in `composables/` and API routes in `server/api/` use the generated Prisma client.

---

### 🗃️ PostgreSQL (Database)

- **Purpose**: Primary database used for storing users, donors, donations, and grants.
- **Integration**: Connected via the `DATABASE_URL` in the `.env` file. Used locally with Prisma and remotely for deployment (if applicable).

---

### 🎨 Figma (UI Design)

- **Purpose**: Used to prototype and visualize the application’s layout and user interface.
- **Integration**: Screenshots and design files are stored in the `/figma` folder at the root of the repository (if used).

---

### 🧪 Postman (Optional)

- **Purpose**: Used to test backend API endpoints during development.
- **Usage**: Helps developers verify responses and debug edge cases before hooking into frontend logic.

---

### Notes

- These tools should be installed or configured before starting local development.
- Check the [Getting Started](Getting-Started) page for full setup instructions.