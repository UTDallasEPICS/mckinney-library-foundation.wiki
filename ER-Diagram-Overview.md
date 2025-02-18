## 1. Introduction

This ER (Entity-Relationship) diagram illustrates the key entities in our database and their relationships. It serves as a visual reference for developers and stakeholders to understand how different components of the system interact.

The ER diagram helps in:

Understanding how data is structured.

Clarifying how entities relate to each other.

Providing a foundation for database queries and application logic.

## 2. ER Diagram

![image](https://github.com/user-attachments/assets/33611dc1-5865-4fc0-8f4c-70e335a7e4e0)

The diagram above represents the major entities and their relationships in the McKinney Public Library Foundation’s Donor and Grant Tracking System.

## 3. Relationship Breakdown

### User Invitations → Users

Users can invite other users into the system.

Fields Involved:

InvitingUserID (references the user sending the invite).

InvitedUserID (references the user receiving the invite).

InvitationCreationDate, InvitationExpirationDate.

### Users → Role Permissions

Each user has a role, which determines their permissions.

Fields Involved:

Role (links to Role Permissions table).

CanAddUsers, CanFreezeUsers, CanDeleteUsers, CanViewPasswords, CanChangePasswords.

### Donors → Donations

A donor can make multiple donations.

Fields Involved:

DonorID (links donations to specific donors).

Value, DonationMethod, AllocatedFor, Date.

### Grants

Grants are independent and not directly linked to donors/users.

Fields Involved:

OrganizationName, ContactFirstName, ContactLastName, Email, PhoneNumber, Value, AllocatedFor, Date, Notes.

## 4. Future Updates

This documentation will be updated as the ER diagram evolves during development. If any structural changes are made to the database schema, the ER diagram and its corresponding relationships will be revised accordingly.