# Architecture

## Important Notes

### Class Table Rename
Because of `mermaid.ai`'s restriction on certain words the `Class` table in the database will be referred to as `ClientClass`.

### Session vs. Term
Because better-auth uses the `Session` table in the database, we use the `Term` database to refer to sessions managed by clients.

## Database

```mermaid
erDiagram
 a[Account]
 ca[ContactAddress]
 cc[ClientClass]
 cd[ClassTermDetails]
 ct[ClassTeacherProfile]
 ec[EmergencyContact]
 ri[RosterItem]
 s[Session]
 t[Term]
 u[User]
 a zero or many to one u : belongs_to
 s zero or many to one u : belongs_to
 ca one to one u : belongs_to
 ec one to one u : belongs_to
 ri zero or many to one cd : belongs_to
 ct one or many to zero or many cd : belongs_to
 t one to zero or many cd : has
 cc one to zero or many cd : has
 u one to zero or many ri : has
 u one to zero or many ct : has
```