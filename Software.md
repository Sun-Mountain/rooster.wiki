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
  t[Term] {
    string id PK
  }
  u[User] {
    string id PK
  }
  cd ||--|| cc : has
  cd ||--|| t : has
  cd ||--o{ u : belongs_to
```
