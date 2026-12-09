# Activity Diagrams

## 1. System activity diagram

Overall flow from app launch to session end for all four roles.

![System activity diagram](system-activity.png)

Original: [system-activity.pdf](system-activity.pdf)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart TD
    Start([Start]) --> Auth[Sign In / Sign Up] --> Role{Verify User Role}

    Role -->|Student| S1[View Dashboard<br/>Profile, Results, etc.] --> S2[Access E-Library<br/>& Downloads] --> S3[View Notices]
    Role -->|Parent| P1[View Child's Report,<br/>Attendance & Notices] --> P2[Give Feedback] --> P3[Admin / Teacher<br/>Receive Feedback]
    Role -->|Teacher| T1[Manage Class<br/>Attendance, Results, etc.] --> T2[Upload Classwork<br/>/ Materials] --> T3[Post Notices]
    Role -->|Admin| A1[Manage Users<br/>Add / Edit / Delete] --> A2[Upload / Manage Resources<br/>Library / Books] --> A3[Generate Reports]

    S3 & P3 & T3 & A3 --> Out[Log Out] --> End([End Session])
```

</details>

## 2. Role-wise activity diagrams

Original: [role-activities.jpg](role-activities.jpg) · [PDF](role-activities.pdf)

### 2.1 Parent: viewing child progress

![Parent activity diagram](parent-activity.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart TD
    Start([Parent logs in]) --> A[Open Child Profile / Select Child]
    A --> B[View Attendance Summary]
    B --> C[View Exam Results & Graphs]
    C --> D[Read Notices / Messages]
    D --> E[Provide Feedback / Chat]
    E --> End([End])
```

</details>

### 2.2 Teacher: taking attendance

![Teacher activity diagram](teacher-activity.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart TD
    Start([Teacher logs in]) --> A[Open Attendance Module]
    A --> B[Select Class & Date]
    B --> C[Mark Present / Absent]
    C --> D[Save]
    D --> Net{Network available?}
    Net -->|Yes| E[Sync to Database]
    Net -->|No| Q[Queue for Sync<br/>offline]
    Q -.->|when online| E
    E --> N[Notify Parents<br/>SMS / App]
    N --> End([End])
```

</details>

### 2.3 Admin: monitoring and managing data

![Admin activity diagram](admin-activity.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart TD
    Start([Admin]) --> L[Admin Login]
    L --> V{Credentials valid?}
    V -->|No| Err[Show Error & Retry] --> L
    V -->|Yes| D[Open Dashboard]
    D --> M[Manage Users / Reports / Library]
    M --> B[Perform Backup / Configure SMS]
    B --> P[Provide DB Access for Separate Users]
    P --> End([End])
```

</details>
