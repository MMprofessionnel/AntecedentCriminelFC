```mermaid
flowchart TD
  A[Start - For each Employee] --> B{Have Last Background<br/>Check Submission?}
  B -- Yes --> C[ref_date = LastBackgroundCheckDate]
  B -- No --> D{Have Hire Date?}
  D -- Yes --> E[ref_date = HireDate]
  D -- No --> Z[Flag data issue & skip] --> END
  C --> F[Compute due_date = ref_date + 5yrs]
  E --> F

  F --> G{LatestSubmissionDate >= due_date?}
  G -- Yes --> H[Already covered - Skip] --> END
  G -- No --> I["anchor_month = (Birthday in Jul/Aug ? Jun : Birthday month)"]

  I --> J[raw_6m = due_date - 6m]
  J --> K[raw_3m = due_date - 3m]
  K --> L[raw_1m = due_date - 1m]

  L --> M["Adjust each raw notice:<br/>If raw in Jul/Aug → June 1 (same year)<br/>Else prefer anchor_month 1st (don’t delay past raw)"]
  M --> N[Determine FormType from EmploymentGroup]
  N --> O[Output: EmployeeId, DueDate,<br/>Notice6m, Notice3m, Notice1m, FormType]
  O --> END[End]
```
