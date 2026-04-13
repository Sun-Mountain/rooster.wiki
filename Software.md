# Architecture

## Important Notes

### Class Table Rename
Because of `mermaid.ai`'s restriction on certain words the `Class` table in the database will be referred to as `ClientClass`.

### Session vs. Term
Because better-auth uses the `Session` table in the database, we use the `Term` database to refer to sessions managed by clients.

## Database

```mermaid
erDiagram
 a[Account] {
   string id PK
   string accountId
   string providerId
   string userId FK
   string accessToken
   string refreshToken
   string idToken
   DateTime accessTokenExpiresAt
   DateTime refreshTokenExpiresAt
   string scope
   string password
 }
 ca[ContactAddress]{
   string id PK
   string street1
   string street2
   string city
   string state
   string country
   string secondaryEmail
   string phone
   string preferredContact
   string userId FK
 }
 cc[ClientClass]
 cd[ClassTermDetails]{
   string id PK
   ClientClass classId FK
   Term termId FK
   float price
   int capacity
   string dayOfTheWeek
   string startTime
   string endTime
   string termSpecificDescription
 }
 ct[ClassTeacherProfile]{
   string id PK
   string userId FK
   ClientClass[] classIds FK
 }
 ec[EmergencyContact]{
   string id PK
   string firstName
   string lastName
   string relationship
   string phone
   string userId FK
 }
 er[EquipmentRental_tbd]
 eq[EquipmentItem_tbd]
 ri[RosterItem]{
   string id PK
   string classId FK
   string userId FK
 }
 s[Session]{
   string id PK
   DateTime expiresAt
   string token
   string ipToken
   string userAgent
   string userId FK
 }
 t[Term]{
   string id PK
   string name
   string description
   DateTime startDate
   DateTime endDate
   TermStatus status
   ClassTermDetails[] classes FK
 }
 u[User]{
   string id PK
   string name
   string firstName
   string lastName
   string email
   boolean emailVerified
   Role role
   ContactAddress contact
   EmergencyContact emergency
   string pronouns
   string otherPronouns
   string image
   ClassTeacherProfile teacherProfile
   Session[] sessions
   Account[] accounts
   RosterItem[] classes
 }
 a zero or many to one u : belongs_to
 s zero or many to one u : belongs_to
 ca one to one u : belongs_to
 ec one to one u : belongs_to
 ri zero or many to one cd : belongs_to
 ct one or many to zero or many cd : belongs_to
 u one to zero or many er : has
 er one to one eq : has
 t one to zero or many cd : has
 cc one to zero or many cd : has
 u one to zero or many ri : has
 u one to zero or many ct : has
```


```mermaid
erDiagram
 a[Account] {
   string id PK
   string accountId
   string providerId
   string userId FK
   string accessToken
   string refreshToken
   string idToken
   DateTime accessTokenExpiresAt
   DateTime refreshTokenExpiresAt
   string scope
   string password
 }
 ca[ContactAddress]{
   string id PK
   string street1
   string street2
   string city
   string state
   string country
   string secondaryEmail
   string phone
   string preferredContact
   string userId FK
 }
 cc[ClientClass]{
   string id PK
   string name
   string description
   ClassTermDetails[] classDetails FK
 }
 cd[ClassTermDetails]{
   string id PK
   ClientClass classId FK
   Term termId FK
   float price
   int capacity
   string dayOfTheWeek
   string startTime
   string endTime
   string termSpecificDescription
 }
 ct[ClassTeacherProfile]{
   string id PK
   string userId FK
   ClientClass[] classIds FK
 }
 ec[EmergencyContact]{
   string id PK
   string firstName
   string lastName
   string relationship
   string phone
   string userId FK
 }
 er[EquipmentRental_tbd]
 eq[EquipmentItem_tbd]
 ri[RosterItem]{
   string id PK
   string classId FK
   string userId FK
 }
 s[Session]{
   string id PK
   DateTime expiresAt
   string token
   string ipToken
   string userAgent
   string userId FK
 }
 t[Term]{
   string id PK
   string name
   string description
   DateTime startDate
   DateTime endDate
   TermStatus status
   ClassTermDetails[] classes FK
 }
 u[User]{
   string id PK
   string name
   string firstName
   string lastName
   string email
   boolean emailVerified
   Role role
   ContactAddress contact
   EmergencyContact emergency
   string pronouns
   string otherPronouns
   string image
   ClassTeacherProfile teacherProfile
   Session[] sessions
   Account[] accounts
   RosterItem[] classes
 }
 a zero or many to one u : belongs_to
 s zero or many to one u : belongs_to
 ca one to one u : belongs_to
 ec one to one u : belongs_to
 ri zero or many to one cd : belongs_to
 ct one or many to zero or many cd : belongs_to
 u one to zero or many er : has
 er one to one eq : has
 t one to zero or many cd : has
 cc one to zero or many cd : has
 u one to zero or many ri : has
 u one to zero or many ct : has
```