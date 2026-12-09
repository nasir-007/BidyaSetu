# 📘 BidyaSetu (বিদ্যা সেতু): Bridge of Knowledge

> A unified school-management app connecting **Students, Parents, Teachers and Admins**:
> attendance, classwork, results, notices, e-library, downloads, reports and parent–teacher communication,
> designed offline-first for primary schools in Bangladesh.

![Status](https://img.shields.io/badge/status-requirements%20%26%20design-blue)
![Planned](https://img.shields.io/badge/planned-Flutter-02569B?logo=flutter)

**Project status:** the requirements specification and UML design are complete.
The Flutter implementation is planned and not yet started.

---

## 📑 Documentation

| Document | Description |
|---|---|
| [Software Requirements Specification](docs/srs/SRS.md) | Scope, actors, functional & non-functional requirements |
| [Use case diagrams](docs/diagrams/use-case/README.md) | System-level and role-wise (Parent, Teacher, Admin) |
| [Activity diagrams](docs/diagrams/activity/README.md) | System flow, parent progress view, teacher attendance, admin monitoring |
| [Lab reports](docs/lab-reports) | Lab 1: Project selection & features · Lab 2: Use cases · Lab 3: Activity diagrams |

### Use case overview
![System use case diagram](docs/diagrams/use-case/system-use-case.png)

### System activity overview
![System activity diagram](docs/diagrams/activity/system-activity.png)

---

## 🎯 Vision
An intelligent, user-friendly and accessible educational platform that bridges traditional
classroom learning and digital education, designed for primary-level students in Bangladesh,
with offline capability and smart notifications.

## 🌟 Key Highlights
- 📱 **Offline-first:** works without internet, syncs when connected
- 🏫 **Primary focus:** child-friendly interface
- 📢 **Smart notifications:** critical updates via SMS, regular updates in-app
- 🌐 **Bilingual:** Bangla and English

## 🚀 Core Features
| Module | Features |
|---|---|
| 🔐 Authentication | Sign up / sign in with verification, password recovery, role-based access, secure logout |
| 🏠 Dashboard | Profile, attendance, classwork, exam schedule, results, timetable |
| 📢 Communication | School/class/individual notices, emergency SMS broadcast, parent–teacher chat |
| 📚 E-Library & Downloads | NCTB books, educational videos, bookmarks, search, offline downloads |
| 💬 Feedback | Parent-to-teacher feedback with response tracking |
| 📊 Reports | Attendance & performance analysis, subject-wise progress, teacher workload |
| 🎯 Learning Management | Assignments, homework tracker, grading |
| ⚙️ Settings | Language, notification preferences, accessibility |
| 🏫 School Info | Vision & mission, faculty, events, contact |

## 🎭 User Roles
| Role | Main responsibilities |
|---|---|
| 👨‍🎓 Student | View dashboard, results, notices, e-library and downloads |
| 👨‍👩‍👧 Parent | Monitor child's attendance and results, receive notifications, chat with teachers, submit feedback |
| 👨‍🏫 Teacher | Mark attendance, manage assignments, upload resources, post notices, generate reports |
| 👨‍💼 Admin | Manage users, notices, e-library, settings, SMS/notifications, reports and backups |

Full requirements: [SRS](docs/srs/SRS.md).

## 🧱 Planned Tech Stack
| Layer | Technology |
|---|---|
| Mobile app | Flutter, Riverpod/Provider, Hive/SQLite (offline storage), Dio |
| Backend | Firebase (Auth, Cloud Firestore, Storage) / Node.js + Express |
| Notifications | Firebase Cloud Messaging, local SMS gateway, email |

## 📂 Repository Structure
```
BidyaSetu/
├── docs/
│   ├── srs/SRS.md              Software Requirements Specification
│   ├── diagrams/
│   │   ├── use-case/           System + per-role use case diagrams (PNG, PDF, Mermaid)
│   │   └── activity/           System + per-role activity diagrams (PNG, PDF, Mermaid)
│   └── lab-reports/            Lab 1–3 reports (.docx)
└── README.md
```
The Flutter source (`lib/`, `test/`, `assets/`) will be added when implementation starts.

## 🔄 Roadmap
- [x] **Phase 0:** Project selection, requirements (SRS), use case & activity diagrams
- [ ] **Phase 1:** Authentication, role management, dashboard, attendance, basic notifications
- [ ] **Phase 2:** E-library, download center, assignments, parent–teacher chat, basic reports
- [ ] **Phase 3:** Advanced analytics, offline synchronization, SMS integration
- [ ] **Phase 4:** Optimization, testing, Play Store release

## 👥 Team
| Name | Role |
|---|---|
| Md. Nasir Uddin | Team Lead & Backend Developer |
| Mst. Sharmin Khatun Sultana | Frontend Developer |
| Mst. Nusrat Zahan | Database Designer & Quality Assurance |

**Course teacher:** Md. Sadi Al Huda, Lecturer, Dept. of CSE, Khwaja Yunus Ali University

## 📞 Contact
Md. Nasir Uddin: sknasirbd420@gmail.com

---
*"Connecting minds, bridging knowledge, building the future of education in Bangladesh."*
