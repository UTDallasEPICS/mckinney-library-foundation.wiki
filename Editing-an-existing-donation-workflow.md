# Workflow: Editing an Existing Donation

**Goal:** To modify the details of an existing donation record in the system.

**User Role(s):** (Specify which roles can perform this, e.g., Editor, Admin, Finance) *[TODO: Verify correct roles based on permissions setup]*

---

## Pages Involved

* `/donations` (Donations List page - displaying the donation table)
* "Edit Donation" Modal (Launched from the `/donations` page)

---

## Workflow Steps

1.  **Navigate to Donations:** From the main application interface, the user navigates to the "Donations" section, loading the `/donations` page which displays the list/table of existing donations.
2.  **Locate Donation:** The user identifies the specific donation record they wish to edit within the displayed table.
3.  **Initiate Edit:** The user clicks the "Edit" button located in the row of the desired donation.
4.  **Load Edit Modal:** The application opens the "Edit Donation" modal window. The form fields within the modal are pre-populated with the current data for the selected donation (this is handled by the `editDonation` function in the Donations List component).
5.  **Modify Donation Details:** The user changes the values in one or more form fields. Editable fields typically include:
    * Monetary Amount
    * Non-Monetary Amount/Items
    * Amount Spent (if applicable)
    * Donation Method
    * Allocated For
    * Date
    * Status
    * Board Member Contact (User ID)
    * Notes
    * (Potentially) Linking to a different Donor (`donorId`)
6.  **Submit Update:** The user clicks the "Update Donation" or "Save Changes" button within the modal.
7.  **Data Processing:**
    * Client-side validation (within the component/composable) may check input formats.
    * If validation passes, the `updateDonation` function in the `useDonations` composable sends the changed data to the `PUT /api/donations/[id]` backend endpoint, where `[id]` is the ID of the donation being edited.
    * The backend API endpoint (`server/api/donations/[id].js`).js] updates the corresponding donation record in the database. It also automatically updates the `lastEditorID`. If the `monetaryAmount` was changed, the backend also updates the associated donor's `lifetimeDonations`. If the `date` was changed, the donor's `lastDonationDate` might also be updated.
8.  **Outcome (Success):**
    * The API responds with success.
    * The `updateDonation` function in the composable triggers `WorkspaceDonations` to refresh the donations list data displayed on the page.
    * The "Edit Donation" modal closes.
    * The donations table on the `/donations` page updates instantly to show the modified information.
    * (Optional) A success notification message might be displayed briefly.
9.  **Outcome (Failure):**
    * If validation fails or a database error occurs, the API responds with an error.
    * The `error` ref in the `useDonations` composable might be updated.
    * An error message is displayed to the user, typically within or near the "Edit Donation" modal form.
    * The user remains in the "Edit Donation" modal to potentially correct the input or cancel.

---

## Key Data Fields Modified

Users can potentially modify any of the fields displayed in the "Edit Donation" modal, including:

* `donorID` (linking to a different donor)
* `monetaryAmount`
* `nonmonetaryAmount`
* `amountSpent`
* `donationMethod`
* `allocatedFor`
* `date`
* `status`
* `boardMemberID`
* `notes`

*(Note: Specific fields might be read-only depending on application logic or user permissions).*

---

## Notes

* The `lastEditorID` field is updated automatically by the system upon successful edit.
* Modifying the `monetaryAmount` will automatically trigger an update to the associated donor's `lifetimeDonations` total on the backend.
* Modifying the `date` may trigger an update to the associated donor's `lastDonationDate`.