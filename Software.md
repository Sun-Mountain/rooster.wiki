# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  cc[ClientClass]
  cd[ClassDetail] {
    string id PK
    string classId cc : id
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
