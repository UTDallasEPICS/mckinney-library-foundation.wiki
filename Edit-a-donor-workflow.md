# 📝 Workflow: Editing an Existing Donor

**Goal:** To modify the contact information or other editable details associated with an existing donor record.

**User Role(s):** Main Admin, Admin, Editor  
*Users with these roles should be able to edit donors. Role enforcement should apply both in the UI and backend.*

---

## 📄 Pages Involved

- `/donors` — Donors List page  
- "Edit Donor" Modal — launched from the `/donors` page

---

## 🧭 Workflow Steps

1. **Navigate to Donors:**  
   User opens the **Donors** tab to view the list of all donors.

2. **Find the Donor:**  
   User locates the donor they want to edit in the table.

3. **Click Edit:**  
   User clicks the **Edit** button in the corresponding row.

4. **Load Edit Modal:**  
   A modal opens with the donor’s current info pre-filled.

5. **Update Donor Fields:**  
   User modifies one or more fields — most often contact information or donor-specific fields like `lastContacted`.

6. **Click Update:**  
   User submits changes via the **Update** button.

7. **Data Processing:**
   - Frontend composable validates inputs (e.g., proper email format)
   - `useDonors` composable calls `PUT /api/donors/[id]`
   - Backend updates the donor’s record and sets `lastEditorID`

8. **Success Outcome:**
   - Donor info updates in DB
   - Modal closes
   - Donors list refreshes
   - Optional success toast may appear

9. **Failure Outcome:**
   - If validation or DB error occurs (e.g., duplicate email), an error is returned
   - Error appears near the modal form
   - User stays in modal to fix input

---

## 🗂 Key Data Fields Modified

Editable Fields:
- `firstName`, `lastName`, `organizationName`
- `email`, `phoneNumber`, `address`, `contactNotes`
- `lastContacted`, `donorNotes`

Read-Only/System-Managed Fields:
- `donorID`, `contactInfoID`, `firstDonationDate`
- `lastDonationDate`, `numDonations`, `lifetimeDonations`

---

## 📝 Notes

- `lastEditorID` is set automatically based on logged-in user
- Aggregate donation data is calculated based on actual donation records — not edited here
- Contact changes may affect other related tables depending on `contactInfoID` reuse (currently not shared)