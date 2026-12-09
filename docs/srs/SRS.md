# Software Requirements Specification (SRS)
## BidyaSetu (বিদ্যা সেতু): Bridge of Knowledge

| | |
|---|---|
| Document status | Draft: requirements & design phase |
| Institution | Dept. of CSE, Khwaja Yunus Ali University |
| Course teacher | Md. Sadi Al Huda, Lecturer |
| Team | Md. Nasir Uddin, Mst. Sharmin Khatun Sultana, Mst. Nusrat Zahan |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the requirements of **BidyaSetu**, a mobile school-management
application that connects students, parents, teachers and school administrators.
It is the reference for the design diagrams in [`../diagrams`](../diagrams) and for the
planned Flutter implementation.

### 1.2 Problem statement
Primary-level education in Bangladesh still faces challenges in digital transformation.
Many schools lack affordable, localized tools for managing academic activities,
parent–teacher communication and digital learning resources.

### 1.3 Scope
BidyaSetu integrates attendance, classwork, exams and results, notices, an e-library,
a download center, reports and parent–teacher communication in a single app. It is
designed to work offline in low-connectivity areas and to support Bangla and English.

### 1.4 Definitions
| Term | Meaning |
|---|---|
| NCTB | National Curriculum and Textbook Board, Bangladesh |
| Offline-first | Data is stored locally and synchronized when a network is available |
| RBAC | Role-based access control |

---

## 2. Overall Description

### 2.1 Product perspective
A stand-alone mobile application (Flutter) with a cloud backend for authentication,
data storage, file storage and notifications. See the [system activity diagram](../diagrams/activity/README.md#1-system-activity-diagram).

### 2.2 User classes (actors)

| Actor | Description |
|---|---|
| **Student** | Views dashboard, results, notices, e-library and downloads |
| **Parent** | Monitors child's attendance and progress, receives notifications, communicates with teachers, submits feedback |
| **Teacher** | Manages attendance, classwork and assignments, uploads resources, posts notices, communicates with parents |
| **Admin** | Manages users, notices, e-library and system settings, generates reports, handles backups |

### 2.3 Operating environment
- Android smartphones with basic specifications (primary target)
- Intermittent internet connectivity

### 2.4 Assumptions and constraints
- Users have a smartphone; critical alerts are also sent by SMS for users with limited data access.
- E-library content is based on NCTB textbooks.

---

## 3. Functional Requirements

### 3.1 Authentication & security
| ID | Requirement |
|---|---|
| FR-1.1 | The system shall allow users to sign up and sign in with email/SMS verification. |
| FR-1.2 | The system shall support password recovery via SMS or email. |
| FR-1.3 | The system shall enforce role-based access for Student, Parent, Teacher and Admin. |
| FR-1.4 | The system shall provide secure session management and logout. |

### 3.2 Dashboard
| ID | Requirement |
|---|---|
| FR-2.1 | The system shall show a personalized dashboard and profile for each role. |
| FR-2.2 | The system shall display attendance, exam schedule, results and timetable. |

### 3.3 Attendance
| ID | Requirement |
|---|---|
| FR-3.1 | Teachers shall mark attendance per class and date. |
| FR-3.2 | Attendance marked offline shall be queued and synchronized when online. |
| FR-3.3 | Parents shall be notified (SMS/app) after attendance is recorded. |
| FR-3.4 | Parents shall view their child's attendance summary. |

### 3.4 Classwork, exams & results
| ID | Requirement |
|---|---|
| FR-4.1 | Teachers shall create and manage assignments and homework. |
| FR-4.2 | Teachers shall grade submissions. |
| FR-4.3 | Students and parents shall view exam schedules, results and progress graphs. |

### 3.5 Communication
| ID | Requirement |
|---|---|
| FR-5.1 | Teachers and admins shall post notices at school, class or individual level. |
| FR-5.2 | Admins shall send emergency broadcasts via SMS. |
| FR-5.3 | Parents and teachers shall communicate through in-app chat. |

### 3.6 E-library & download center
| ID | Requirement |
|---|---|
| FR-6.1 | Users shall browse an e-library of NCTB books and educational videos. |
| FR-6.2 | Users shall search, filter and bookmark content. |
| FR-6.3 | Users shall download study materials for offline access. |
| FR-6.4 | Teachers and admins shall upload and manage resources. |

### 3.7 Feedback
| ID | Requirement |
|---|---|
| FR-7.1 | Parents shall submit feedback to teachers/admin. |
| FR-7.2 | Teachers/admin shall receive and respond to feedback. |

### 3.8 Reports & analytics
| ID | Requirement |
|---|---|
| FR-8.1 | The system shall generate attendance and performance reports. |
| FR-8.2 | The system shall provide subject-wise progress reports. |
| FR-8.3 | Admins shall view teacher performance and workload reports. |

### 3.9 Administration
| ID | Requirement |
|---|---|
| FR-9.1 | Admins shall add, edit and delete user accounts. |
| FR-9.2 | Admins shall configure system, SMS and notification settings. |
| FR-9.3 | Admins shall perform data backups. |
| FR-9.4 | Admins shall manage school information (vision, faculty, events, contact). |

### 3.10 Settings
| ID | Requirement |
|---|---|
| FR-10.1 | Users shall switch between Bangla and English. |
| FR-10.2 | Users shall configure notification preferences. |
| FR-10.3 | The app shall provide accessibility controls. |

Use cases per actor: [Use case diagrams](../diagrams/use-case/README.md).
Process flows: [Activity diagrams](../diagrams/activity/README.md).

---

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Availability | Core features shall work offline; data shall sync automatically when connected. |
| NFR-2 | Usability | The interface shall be child-friendly and usable by parents with limited technical experience. |
| NFR-3 | Localization | Full Bangla and English support. |
| NFR-4 | Security | Sensitive data shall be encrypted; access shall follow RBAC; activity shall be logged. |
| NFR-5 | Performance (target) | App size < 50 MB; main screens load in < 3 s; sync completes in < 10 s; RAM usage < 200 MB. |
| NFR-6 | Compatibility | Android 6.0+ (iOS planned). |

---

## 5. Notification Strategy

| Channel | Used for |
|---|---|
| SMS | Emergency alerts, exam reminders, important announcements |
| Push | Daily updates, assignment deadlines, general notices |
| In-app | Chat messages, system updates |
| Email | Weekly / monthly summaries for parents |
