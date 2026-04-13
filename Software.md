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
 t one to zero or many cd : has
 cc one to zero or many cd : has
 ri zero or many to one cd : belongs_to
 ri zero or many to one u : belongs_to
 u one to zero or many ct : has
 ct one or many to zero or many cd : belongs_to
```

### Enums

```mermaid
classDiagram
  class Role {
    USER
    ADMIN
    SUPER
  }
  class TermStatus {
    LIVE
    ENDED
    DRAFT
  }
```

### Class and Term

```mermaid
erDiagram
  cc[ClientClass] {
    string id PK
    string name
    string description
    classDetails[] ClassTermDetails
  }
  t[Term] {
    string id PK
    string name
    string description
    string name
    DateTime startDate
    DateTime endDate
    TermStatus status
    classes[] ClassTermDetails
  }
  cd[ClassTermDetails]
  cc only one to zero or many cd : has
  t only one to zero or many cd : has
```

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass]
  cd[ClassTermDetails] {
    string id PK
    string classId
    string termId
    float price
    int capacity
    string dayOfTheWeek
    string startTime
    string endTime
    string termSpecificDescription
    string[] teacherIds
    string[] roster
  }
  ct[ClassTeacherProfile] {
    string id PK
    string[] classIds
    string userId
  }
  ri[RosterItem] {
    string id PK
    string userId
    string classId
  }
  t[Term]
  u[User]
  cc only one to zero or many cd : has
  t only one to zero or many cd : has
  ct zero or many to zero or many cd : belongs_to
  ct zero or one to only one u : belongs_to
  cd only one to zero or many ri : has
  u only one to zero or many ri : has
```

### User, Account, Session

```mermaid
erDiagram
  u[User] {
    string id PK
    string name
    string firstName
    string lastName
    string email
    boolean emailVerified
    contact ContactAddress
    emergency EmergencyContact
    string pronouns
    string otherPronouns
    Role role
    Session[] sessions
    Account[] accounts
  }
  ca[ContactAddress] {
    string id PK
    string street1
    string street2
    string city
    string state
    string zip
    string country
    string secondaryEmail
    string preferredContact
    string userId
  }
  ec[EmergencyContact] {
    string id PK
    string firstName
    string lastName
    string relationship
    string phone
    string userId
  }
  s[Session] {
    string id PK
    DateTime expiresAt
    string token
    string ipAddress
    string userAgent
    string userId
  }
  a[Account] {
    string id PK
    string accountId
    string providerId
    string userId
    string accessToken
    string refreshToken
  }
  ct[ClassTeacherProfile]
  ri[RosterItem]
  u only one to zero or one ca : has
  u only one to zero or one ec : has
  u only one to zero or one ct : has
  s zero or many to only one u : belongs_to
  a zero or many to only one u : belongs_to
  ri zero or many to only one u : belongs_to
```