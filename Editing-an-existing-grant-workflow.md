Editing an Existing Grant:
User navigates to the "Grants" tab.
User finds the grant in the table under View Grants and clicks the "Edit" button.
User modifies details in the grant edit modal.
User clicks "Update".
The modal closes, and the updated grant information is shown in the table.

Pages involved:
pages/grants/index.vue

User roles:
Main Admin, Admin, and Editor can make edits. Viewer can only view. This has not been implemented/

TODO:
- The implementation of edit doesn't work yet. The code involved needed to make edits work is the server/api/grants api route files and the composables/useGrants.js. The composable file helps link the grants page file to the api. 