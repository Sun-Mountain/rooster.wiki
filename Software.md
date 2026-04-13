# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass] {
    string id PK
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
  t[Term]
  u[User] {
    string id PK
    strings[] classes
  }
  cd only one to one cc : classId
  cd only one to one t : termId
  cd only one to zero or many u : teacherIds
```
