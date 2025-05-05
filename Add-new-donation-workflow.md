## Add New Donation Workflow

1. User navigates to the **"Donations"** tab.
2. User clicks the **"Add Donation"** subtab.
3. User fills out the donation form. There are two types of donations:
   - **Existing Donor**:  
     The user begins typing to search for a donor already in the database. They then fill in:
     - Donation amount (monetary or non-monetary)
     - Date of donation
     - Donation method (e.g., card, check, cash)
   - **New Donor**:  
     Similar to the existing donor flow, but includes:
     - Donor contact information (name, phone number)
     - Optional **Anonymous** checkbox to save the donor anonymously
4. User clicks **"Submit"** to add the donation to the database.
5. User is redirected to the **donations list**.

---

### Pages involved:
- `pages/donations/add.vue`

---

### User roles:
- `Main Admin`, `Admin`, and `Editor` should be able to add new donations.
- Users with the `Viewer` role **should not** be able to add donations. *(Note: this restriction has not been implemented yet.)*