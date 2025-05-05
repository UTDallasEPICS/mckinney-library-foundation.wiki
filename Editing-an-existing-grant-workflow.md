# 📝 Workflow: Editing an Existing Grant

**Goal:** To update the details of an existing grant record, including contact information, funding amounts, and status fields.

**User Role(s):** Main Admin, Admin, Editor  
*These users should be able to edit grant records. Viewers may only view grant information.*  
⚠️ *Note: Role enforcement is not currently implemented.*

---

## 📄 Pages Involved

- `/grants` — Grants List page (`pages/grants/index.vue`)  
- "Edit Grant" Modal — launched from the `/grants` page

---

## 🧭 Workflow Steps

1. **Navigate to Grants:**  
   User clicks on the **Grants** tab to view all existing grant records.

2. **Locate Grant:**  
   User finds the grant they wish to edit in the table.

3. **Click Edit:**  
   User clicks the **Edit** button in the corresponding row.

4. **Edit Modal Opens:**  
   Modal appears with the grant’s current data pre-filled in all relevant fields.

5. **Update Fields:**  
   User modifies one or more grant fields such as:
   - Contact name, organization, or email
   - Requested or received amount
   - Status, notes, or relevant dates

6. **Submit Changes:**  
   User clicks **Update** to save changes.

7. **On Success:**  
   - The modal closes  
   - Updated grant data is reflected in the table  
   - (Optional) Success notification may be displayed

---

## ⚠️ TODO / Known Issues

- Editing functionality is **not yet working**
- Required implementation updates:
  - Backend API logic in:  
    `server/api/grants/[id].ts` (or equivalent route)
  - Frontend composable logic in:  
    `composables/useGrants.ts`
    - This file connects the frontend modal to the grants API
    - `updateGrant()` function needs to be fully implemented

---

## 📝 Notes

- Editing should update `lastEditorID` on the backend when implemented
- Grant edits should not break the relationship with associated contact records
- Validation should be added for key fields (e.g., required dates or amounts)