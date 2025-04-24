# Workflow: Adding a New Grant

**Goal:** To create a new grant record in the system, including contact information and details about the grant request/award.

**User Role(s):** (Specify which roles can perform this, e.g., Editor, Admin, Finance) *[TODO: Verify correct roles based on permissions setup]*

---

## Pages Involved

* `/grants` (Grants List page)
* `/grants/add` (Add Grant page - *Note: Or potentially an "Add Grant" modal launched from the `/grants` page*)

---

## Workflow Steps

1.  **Navigate to Grants:** From the main application interface, the user navigates to the "Grants" section, loading the `/grants` page which displays the list of existing grants.
2.  **Initiate Add Grant:** The user clicks the "Add Grant" button (or similar action element) on the `/grants` page.
3.  **Load Form:** The application presents the "Add Grant" form. This might be by navigating to the `/grants/add` page or by opening a modal window.
4.  **Enter Grant Details:** The user fills out the form fields. Key required information includes:
    * **Contact Info:** First Name, Last Name (*required*). Organization Name, Email, Phone, Address are optional but recommended.
    * **Grant Request:** Monetary Amount Requested, Non-Monetary Amount Requested (*required*).
    * **Grant Details:** Allocation Purpose, Proposal Date, Status (*required*).
    * Optional fields like Amount Received (Monetary/Non-Monetary), Amount Spent, Award Date, Start Date, Expiration Date, Board Member Contact (User ID), and Notes can also be entered.
5.  **Submit Form:** The user clicks the "Submit" or "Add Grant" button.
6.  **Data Processing:**
    * Client-side validation (within the component/composable) checks for required fields.
    * If validation passes, the `addGrant` function in the `useGrants` composable sends the data to the `POST /api/grants` backend endpoint.
    * The backend API endpoint validates required fields again, creates the associated `contactInfo` record, creates the `grants` record in the database, and links them.
7.  **Outcome (Success):**
    * The API responds with success.
    * The `addGrant` function in the composable typically triggers `fetchGrants` to refresh the grants list data.
    * The user is usually redirected back to the main Grants list page (`/grants`).
    * (Optional) A success notification message might be displayed briefly.
8.  **Outcome (Failure):**
    * If validation fails (client or server-side) or a database error occurs, the API responds with an error.
    * The `error` ref in the `useGrants` composable is updated.
    * An error message is displayed to the user, typically on or near the form.
    * The user remains on the "Add Grant" form/modal to correct the input.

---

## Key Data Fields Captured

* **Contact Info:** `firstName`, `lastName`, `organizationName`, `email`, `phoneNumber`, `address`, `contactNotes`
* **Grant Info:** `monetaryAmountRequested`, `nonmonetaryAmountRequested`, `monetaryAmountReceived`, `nonmonetaryAmountReceived`, `monetaryAmountSpent`, `allocatedFor`, `proposalDate`, `awardDate`, `startDate`, `expirationDate`, `status`, `boardMemberID`, `grantNotes`

---

## Notes

* The `status` field should be set to an appropriate initial value (e.g., "Pending") upon creation.
* The `lastEditorID` is automatically set by the backend based on the logged-in user performing the action.