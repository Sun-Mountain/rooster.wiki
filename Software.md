# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass]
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
  cd only one to one cc : has
  cd only one to one t : has
  cd only one to zero or many ct : has
  ct zero or many to zero or one : belongs to
```
