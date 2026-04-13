# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  ClassDetails {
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
  Class {
    string id PK
  }
```
