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
    string classId
    string termId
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
  cd zero or many to only one cc : belongs_to
  cd zero or many to only one t : belongs_to
  cd only one to zero or many ct : has
  ct zero or one to only one u : belongs_to
  cd only one to zero or many r : has
  u only one to zero or many r : has
```
