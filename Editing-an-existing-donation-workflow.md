# 📝 Workflow: Editing an Existing Donation

**Goal:** To modify the details of an existing donation record in the system.

**User Role(s):** Main Admin, Admin, Editor  
*Users with these roles are allowed to edit donation records. Viewer roles should not have access to this functionality.*

---

## 📄 Pages Involved

- `/donations` — Donations List page  
- "Edit Donation" Modal — launched from the `/donations` page

---

## 🧭 Workflow Steps

1. **Navigate to Donations:**  
   User navigates to the **Donations** tab, loading the `/donations` page with all donation records.

2. **Locate Donation:**  
   User identifies the specific donation record they wish to edit in the table.

3. **Click Edit:**  
   User clicks the **Edit** button in the row of the target donation.

4. **Load Edit Modal:**  
   Modal opens, pre-filled with the current data for the donation (via `editDonation`).

5. **Modify Fields:**  
   User updates one or more fields:
   - `monetaryAmount`
   - `nonmonetaryAmount`
   - `amountSpent`
   - `donationMethod`
   - `allocatedFor`
   - `date`
   - `status`
   - `boardMemberID`
   - `notes`
   - (Optional) update `donorID` to reassign the donation

6. **Submit Changes:**  
   User clicks **Update Donation** or **Save Changes**.

7. **Data Processing:**
   - Client-side validation checks input formats
   - `updateDonation` in `useDonations` sends a `PUT` request to `/api/donations/[id]`
   - Backend updates the record, including `lastEditorID`
   - If `monetaryAmount` changes, donor's `lifetimeDonations` is recalculated
   - If `date` changes, donor's `lastDonationDate` is updated

8. **On Success:**
   - API returns success response
   - Donation modal closes
   - List refreshes with updated info
   - (Optional) Toast or success notification shown

9. **On Failure:**
   - If validation fails or server error occurs, API returns an error
   - Error message shown inside or near the modal
   - User remains in modal to fix input or cancel

---

## 🗂 Key Data Fields Modified

- `donorID`
- `monetaryAmount`, `nonmonetaryAmount`, `amountSpent`
- `donationMethod`, `allocatedFor`, `date`
- `status`, `boardMemberID`, `notes`

---

## 📝 Notes

- `lastEditorID` is automatically updated
- Changing `monetaryAmount` updates the donor’s `lifetimeDonations`
- Changing `date` may update the donor’s `lastDonationDate`