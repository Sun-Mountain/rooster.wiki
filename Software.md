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
  t[Term]
  u[User]
  cd only one to zero to many cc : belongs_to
  cd only one to one t : has
  cd only one to zero or many ct : has
  ct only one to zero or one u : belongs_to
```
