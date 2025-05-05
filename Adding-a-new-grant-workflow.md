# 📝 Workflow: Adding a New Grant

**Goal:** To create a new grant record in the system, including contact information and details about the grant request/award.

**User Role(s):** Main Admin, Admin, Editor  
*Users with these roles should be able to add new grants. Role restrictions should be enforced at both the UI and API layers.*

---

## 📄 Pages Involved
- `/grants` — Grants List page
- `/grants/add` — Add Grant page  
  *(or possibly a modal triggered from `/grants`)*

---

## 🧭 Workflow Steps

1. **Navigate to Grants:**  
   User navigates to the **Grants** tab (`/grants`) to view the current list of grants.

2. **Click "Add Grant":**  
   User clicks the **Add Grant** button.

3. **Grant Form Loads:**  
   Either a dedicated `/grants/add` page or a modal appears with the grant form.

4. **Fill Out Form:**  
   User completes the form:
   - **Contact Info:**  
     - First Name *(required)*  
     - Last Name *(required)*  
     - Organization Name  
     - Email  
     - Phone Number  
     - Address  
   - **Grant Request Info:**  
     - Monetary Amount Requested *(required)*  
     - Non-Monetary Amount Requested *(required)*  
     - Allocation Purpose *(required)*  
     - Proposal Date *(required)*  
     - Status *(required)*  
   - **Optional Details:**  
     - Monetary/Non-Monetary Amount Received  
     - Amount Spent  
     - Award Date  
     - Start/End Dates  
     - Board Member Contact  
     - Notes

5. **Submit the Form:**  
   User clicks **Submit** or **Add Grant**.

6. **Validation & Processing:**
   - Client-side: Required fields checked via composables.
   - Server-side: `POST /api/grants` endpoint validates and creates:
     - Contact record
     - Grant record
     - Links them appropriately

7. **On Success:**
   - User redirected back to `/grants`
   - Grant list is refreshed
   - (Optional) Success toast shown

8. **On Failure:**
   - Validation or DB error triggers a response
   - Error displayed near form
   - User stays on form to make corrections

---

## 🗂 Key Data Fields Captured

- `firstName`, `lastName`, `organizationName`
- `email`, `phoneNumber`, `address`, `contactNotes`
- `monetaryAmountRequested`, `nonmonetaryAmountRequested`
- `monetaryAmountReceived`, `nonmonetaryAmountReceived`
- `monetaryAmountSpent`, `allocatedFor`, `proposalDate`
- `awardDate`, `startDate`, `expirationDate`, `status`
- `boardMemberID`, `grantNotes`

---

## 📝 Notes

- `status` should default to `"Pending"` upon creation
- `lastEditorID` is auto-assigned by backend based on logged-in user