## Header Navigation Component
Location:** components/Header.vue**

Functionality:
Provides main navigation between Dashboard, Donations, Grants, and Settings sections
Shows contextual sub-navigation based on the current section
Adapts to route changes automatically to highlight the current page
Includes a logout button

APIs Involved: None (purely client-side)
Implementation Details:

Uses useRoute and watch to track navigation changes
Dynamically updates active tab and subtab based on the current route
Responsive design that works on different screen sizes

## Dashboard
Location: **pages/index.vue**

User Journey:
User logs in and lands on the dashboard
Sees an overview of recent activity and summary statistics
Can navigate to other sections through the main navigation

APIs Involved:

/api/donations (GET) - Fetches recent donations
/api/grants (GET) - Fetches active grants

Implementation Details:

Dashboard is designed to be the central hub for quick information
Summary statistics are calculated on the client side from API data
Provides quick access to common actions

## Donations Management
View Donations Page
Location: pages/donations/index.vue

User Journey:
User navigates to Donations > View Donations
Sees a table of all donations with details like donor name, amount, and date
Can add, edit, or delete donations
Table supports sorting and will support filtering in future updates

APIs Involved:

/api/donations (GET) - Fetches all donations
/api/donations/:id (DELETE) - Deletes a specific donation

Implementation Details:

Uses the useDonations composable to handle API interactions
Implements a confirmation modal before deletion
Table design is consistent with other listing pages
Uses standard fetch API instead of Nuxt's $fetch to avoid potential issues

## Add Donation Page
Location: **pages/donations/add.vue**

User Journey:
User navigates to Donations > Add Donation
Fills out the donation form with donor and donation details
Can mark a donation as anonymous
Submits the form to create a new donation
Is redirected to the donations list on success

APIs Involved:

/api/donations (POST) - Creates a new donation

Implementation Details:

Form has a blue background that extends across the entire page
Anonymous option simplifies the form by hiding donor fields
Includes validation for required fields
Uses a centralized composable for API communication

# Donor Management

## View Donors Page
Location: **pages/donations/donors.vue**
User Journey:

User navigates to Donations > View Donors
Sees a table of all donors with contact information and donation history
Can add, edit, or delete donors
Can select donors and send mass emails

APIs Involved:

/api/donors (GET) - Fetches all donors
/api/donors/:id (DELETE) - Deletes a specific donor

Implementation Details:

Uses checkboxes for donor selection for mass emailing
The Mass Email button is disabled when no donors are selected
Uses the custom useDonors composable for data fetching
Has modals for adding, editing, and email composition
Implements the email functionality through the useEmails composable

## Mass Email Feature
Location: Part of pages/donations/donors.vue
User Journey:

User selects one or more donors using checkboxes
Clicks the "Mass Email Donors" button
Fills out an email template or creates a custom message
Sends the email to all selected donors

APIs Involved:

No dedicated API yet (currently mocked)
Future implementation would use an email service API

Implementation Details:

Uses a modal for email composition
Provides predefined templates for common email types
Shows a list of selected recipients
Option to include an unsubscribe link
Separated email logic into a dedicated composable for reusability

## Grants Management
View Grants Page
Location: pages/grants/index.vue
User Journey:

User navigates to Grants > View Grants
Sees a table of all grants with status, amounts, and dates
Can add, edit, or delete grants

APIs Involved:

/api/grants (GET) - Fetches all grants
/api/grants/:id (DELETE) - Deletes a specific grant

Implementation Details:

Uses the useGrants composable for API interactions
Color-coded status badges for quick visual identification
Similar pattern to the donations page for consistency

## Add Grant Page
Location: pages/grants/add.vue
User Journey:

User navigates to Grants > Add Grant
Fills out the grant form with details like grantor, amount, and dates
Submits the form to create a new grant
Is redirected to the grants list on success

APIs Involved:

/api/grants (POST) - Creates a new grant

Implementation Details:

Form has a blue background that extends across the entire page
Labels are aligned to the right for a clean appearance
Fields follow a logical sequence for grant application process
Includes both required and optional fields


# Settings Section
## User Accounts Management
Location: pages/settings/accounts.vue
User Journey:

User navigates to Settings > Manage Accounts
Sees a table of user accounts with names, roles, and statuses
Can change user roles, freeze/unfreeze accounts, or delete users

APIs Involved:

Currently using mock data
Future implementation will have proper user management APIs

Implementation Details:

Table displays all users in the system
Role dropdown for changing permissions
Freeze/Unfreeze toggle for temporarily disabling accounts
Color-coded buttons for clear action identification