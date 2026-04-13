# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  ClientClass
  ClassDetail {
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
  ClassDetail:::classId ||--|| ClientClass : requires
```
