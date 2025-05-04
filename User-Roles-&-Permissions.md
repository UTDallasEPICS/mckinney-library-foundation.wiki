**User roles are assigned upon account creation or by an admin through the user management system.**

**User roles determine access to features such as viewing, editing, adding, or deleting records.**

**Roles are stored and enforced on both frontend (for hiding UI elements) and backend (for API protection).**

---

### Defined Roles:

**Main Admin**  
- Full access to all features, settings, and user management  
- Can assign roles to others

**Admin**  
- Can add/edit/delete donors, donations, grants  
- Can view and manage user invitations  
- Cannot change other users' roles

**Editor**  
- Can add or edit records (donors, donations, grants)  
- Cannot delete records or manage users

**Viewer**  
- Read-only access to donor and grant data  
- Cannot add, edit, or delete anything  
- Intended for auditing or observational access

---

### Role Enforcement in the App:

- Role info is included in the user object retrieved after login.
- UI elements (e.g., Add buttons, Edit modals) are conditionally rendered based on role.
- API endpoints check permissions before performing mutations.
- Some permission checks are still TODO or WIP — tracked in issues.

---

### Pages involved:
- `server/api/users/` (role assignment logic)
- `middleware/auth.ts`
- Any page with edit/add/delete capabilities (e.g., `donations`, `grants`, `donors`)

---

### Notes:
- Roles are currently defined statically but can be extended using a role-permission matrix.
- Consider centralizing role checks into a reusable composable or utility.
- In the future, roles could be stored as enums or constants in a shared config file.