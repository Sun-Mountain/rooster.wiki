# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass] {
    string id PK "classId"
  }
  cd[ClassDetail] {
    string id PK
    string classId FK
    string termId
    float price
    int capacity
    string dayOfTheWeek
    string startTime
    string endTime
    string[] teacherIds
    string[] rosterIds
  }
  cd ||--|| cc : has
```
