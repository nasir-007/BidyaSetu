# Use Case Diagrams

## 1. System use case diagram

Actors: **Student, Parent, Teacher, Admin**.

![System use case diagram](system-use-case.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart LR
    Student(["👤 Student"])
    Parent(["👤 Parent"])
    Teacher(["👤 Teacher"])
    Admin(["👤 Admin"])

    subgraph BidyaSetu["BidyaSetu System"]
        direction TB
        UC1(["Sign Up"])
        UC2(["Log In"])
        UC3(["Dashboard"])
        UC4(["E-Library"])
        UC5(["Notice Board"])
        UC6(["Download Center"])
        UC7(["Reports & Analysis"])
        UC8(["About School"])
        UC9(["Settings"])
        UC10(["Log Out"])
    end

    Student --- UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC8 & UC9 & UC10
    Parent  --- UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10
    UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10 --- Teacher
    UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10 --- Admin
```

</details>

## 2. Role-wise use case diagrams

Original: [role-use-cases.jpg](role-use-cases.jpg) · [PDF](role-use-cases.pdf)

### 2.1 Parent

![Parent use case diagram](parent-use-case.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart LR
    Parent(["👤 Parent"])
    subgraph S["BidyaSetu"]
        direction TB
        P1(["View Attendance"])
        P2(["View Exam Schedule & Results"])
        P3(["Receive Notifications"])
        P4(["Download Materials"])
        P5(["Access E-Library"])
        P6(["Chat with Teacher"])
        P7(["Submit Feedback"])
    end
    Parent --- P1 & P2 & P3 & P4 & P5 & P6 & P7
```

</details>

### 2.2 Teacher

![Teacher use case diagram](teacher-use-case.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart LR
    Teacher(["👤 Teacher"])
    subgraph S["BidyaSetu"]
        direction TB
        T1(["Mark Attendance"])
        T2(["Manage Assignments"])
        T3(["Upload Resources"])
        T4(["Post Notices"])
        T5(["Generate Reports"])
        T6(["Chat with Parents"])
        T7(["Access E-Library"])
    end
    Teacher --- T1 & T2 & T3 & T4 & T5 & T6 & T7
```

</details>

### 2.3 Admin

![Admin use case diagram](admin-use-case.png)

<details>
<summary>Editable version (Mermaid)</summary>

```mermaid
flowchart LR
    Admin(["👤 Admin"])
    subgraph S["BidyaSetu"]
        direction TB
        A1(["Manage Users"])
        A2(["Manage Notices"])
        A3(["Oversee E-Library"])
        A4(["Generate Reports"])
        A5(["Configure Settings"])
        A6(["Configure SMS & Notifications"])
        A7(["System Backup"])
    end
    Admin --- A1 & A2 & A3 & A4 & A5 & A6 & A7
```

</details>

> Note: every use case also requires **Sign In / Log Out** (shown in the system diagram above).
