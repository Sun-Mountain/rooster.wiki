# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass] {
    string id PK
    strings[] classDetails
  }
  cd[ClassDetail] {
    string id PK
    string classId FK
    string termId FK
    float price
    int capacity
    string dayOfTheWeek
    string startTime
    string endTime
    string[] teacherIds
    string[] rosterIds
  }
  ct[ClassTeacherProfile] {
    string id PK
    string classId
    string teacherId
  }
  r[Roster] {
    string id PK
    string detailsId
    string studentId
  }
  t[Term]
  u[User]
  cc only one to zero or many cd : has
  cd only one to one t : has
  cd only one to zero or many ct : has
  ct only one to zero or one u : belongs_to
  cd only one to zero or many r : has
  u only one to zero or many r : has
```
