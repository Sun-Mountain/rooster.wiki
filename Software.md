# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  CLASSDETAILS {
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
  CLASS {
    string id PK
  }
```
