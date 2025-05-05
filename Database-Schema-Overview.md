This database stores and manages donor, grant, and user information for the McKinney Public Library Foundation’s donor and grant tracking system.

![image](https://github.com/user-attachments/assets/79f62ed5-0fb1-4137-a68c-86b11bfb70d8)

## Table Descriptions

 ### Users Table

Purpose: Stores all user accounts, roles, and authentication details.

Primary Key: UserID

Important Fields:

FirstName, LastName: User identity fields.

Role: Foreign key linking to Role Permissions.

Email: Unique user login.

Password: Encrypted user password.

Status: Defines if the user is active/inactive.

### User Invitations Table

Purpose: Stores user invitations and expiration details.

Primary Key: UserInvitationID

Foreign Keys: InvitingUserID, InvitedUserID

Important Fields:

InvitationCreationDate, InvitationExpirationDate.

### Role Permissions Table

Purpose: Defines different role-based permissions.

Primary Key: Role

Important Fields:

CanAddUsers, CanFreezeUsers, CanDeleteUsers, CanViewPasswords, CanChangePasswords.

### Donors Table

Purpose: Tracks donor information including contact details and donation history.

Primary Key: DonorID

Important Fields:

ContactFirstName, ContactLastName, OrganizationName.

PhoneNumber, Email, Address.

FirstDonationDate, LastDonationDate, LastContacted.

AmountDonated.

### Donations Table

Purpose: Stores individual donations linked to donors.

Primary Key: DonationID

Foreign Key: DonorID

Important Fields:

Value: Amount donated.

DonationMethod: Cash, card, check, etc.

AllocatedFor: Purpose of donation.

Date: Date of donation.

Notes: Additional information.

### Grants Table

Purpose: Tracks grants received by the foundation.

Primary Key: GrantID

Important Fields:

OrganizationName, ContactFirstName, ContactLastName.

PhoneNumber, Email, Address.

Value: Grant amount.

AllocatedFor: Purpose of grant.

Date, Notes.

## Data Flow & Relationships

Users can have different roles, which determine their permissions (e.g., adding/deleting users, viewing passwords).

Donors contribute donations, which are tracked and linked through the Donations table.

Grants are recorded separately from donations but serve a similar purpose in funding library initiatives.

Invitations allow new users to be onboarded into the system, maintaining administrative oversight.



(This documentation will be updated as the database schema evolves.)