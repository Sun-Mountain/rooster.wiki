# Architecture

## Database

### ClassDetails

```mermaid
erDiagram
  ClassDetails {
    string id PK
    string classId
    string termId
    string[] teacherIds
  }
```
