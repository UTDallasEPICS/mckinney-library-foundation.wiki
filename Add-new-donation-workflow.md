1. User navigates to the "Donations" tab.
2. User clicks the "Add Donation" subtab.
3. User fills out the donation form. There are 2 types of donations that can be added, ones for existing donors and for new donors:
a. Existing: The user can start typing in existing donors in the database. They can then add a donation amount in monetary or non-monetary format. The user can then add the date of when the donation took place and the method used for it (card, check, cash, etc). 
b. New: This is similar to existing except that the user can add their personal donor information like their name and phone number. There is also an Anonymous checkbox that, when clicked, adds the donor info anonymously to the database.
4. User clicks "Submit" to add the donation to the database.
5. User is redirected back to the donations list.

Pages involved:
pages/donations/add.vue

User roles:
Main Admin, Admin, and Editor should be able to add new donations. A user with the role set to "Viewer" should not be able to add new donations. This has not been implemented yet.