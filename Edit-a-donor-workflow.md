# Workflow: Editing an Existing Donor

**Goal:** To modify the contact information or other editable details associated with an existing donor record.

**User Role(s):** (Specify which roles can perform this, e.g., Editor, Admin) *[TODO: Verify correct roles based on permissions setup]*

---

## Pages Involved

* `/donors` (Donors List page)
* "Edit Donor" Modal (Launched from the `/donors` page)

---

## Workflow Steps

1.  **Navigate to Donors:** From the main application interface, the user navigates to the "Donors" section, loading the `/donors` page which displays the list/table of existing donors.
2.  **Locate Donor:** The user identifies the specific donor record they wish to edit within the displayed table.
3.  **Initiate Edit:** The user clicks the "Edit" button located in the row of the desired donor.
4.  **Load Edit Modal:** The application opens the "Edit Donor" modal window. The form fields within the modal are pre-populated with the current data for the selected donor (this typically includes contact information fields and donor notes).
5.  **Modify Donor Details:** The user changes the values in one or more form fields. Editable fields primarily relate to the donor's contact information or specific donor fields like `lastContacted` date or notes.
6.  **Submit Update:** The user clicks the "Update" or "Save Changes" button within the modal.
7.  **Data Processing:**
    * Client-side validation (within the component/composable) may check input formats (e.g., email).
    * If validation passes, the `updateDonor` function in the `useDonors` composable sends the changed data to the `PUT /api/donors/[id]` backend endpoint, where `[id]` is the ID of the donor being edited.
    * The backend API endpoint (`server/api/donors/[id].js`).js] updates the corresponding `contactInfo` record and/or the specific editable fields (`lastContacted`, `notes`) on the `donors` record in the database. The `lastEditorID` field on the donor record is updated automatically by the API.js].
8.  **Outcome (Success):**
    * The API responds with success.
    * The `updateDonor` function in the composable typically triggers `WorkspaceDonors` to refresh the donors list data displayed on the page.
    * The "Edit Donor" modal closes.
    * The donors table on the `/donors` page updates instantly to show the modified information.
    * (Optional) A success notification message might be displayed briefly.
9.  **Outcome (Failure):**
    * If validation fails or a database error occurs (e.g., trying to use an email address that already exists for another contact), the API responds with an error.
    * The `error` ref in the `useDonors` composable might be updated.
    * An error message is displayed to the user, typically within or near the "Edit Donor" modal form.
    * The user remains in the "Edit Donor" modal to potentially correct the input or cancel.

---

## Key Data Fields Modified

Users can typically modify the following fields through this workflow:

* **Contact Info:** `firstName`, `lastName`, `organizationName`, `email`, `phoneNumber`, `address`, `contactNotes`
* **Donor Info:** `lastContacted`, `donorNotes`

**Fields NOT typically modified here:** `donorID`, `contactInfoID`, `firstDonationDate`, `lastDonationDate`, `numDonations`, `lifetimeDonations`. These are usually system-managed or derived from donation activities.

*(Note: Specific fields might be read-only depending on application logic or user permissions).*

---

## Notes

* The `lastEditorID` field is updated automatically by the system upon successful edit.
* Aggregate donation information (`lifetimeDonations`, `numDonations`, `lastDonationDate`) is *not* edited directly via this workflow; it is updated automatically when donations are added, edited, or deleted.
* Changes to contact information might affect other records (like Grants or Users) if they share the same `contactInfoID`, although the current API logic primarily targets updates initiated via the donor edit workflow.