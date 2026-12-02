<div align="center">

# 🎉 College TechFest Website

### Team project to plan and build the official website for our annual tech fest

![Status](https://img.shields.io/badge/status-in%20progress-orange?style=for-the-badge)
![Node](https://img.shields.io/badge/backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/license-educational-blue?style=for-the-badge)

**Browse events · Register solo or with a team · Track schedules · Manage everything from an admin panel**

</div>

---

## 📚 Table of Contents

| | | |
|:-:|:-:|:-:|
| 🚀 [Overview](#-overview) | 🎯 [Goals](#-goals) | 🛠️ [Tech Stack](#️-tech-stack) |
| 🗺️ [Project Plan](#️-project-plan) | 📁 [File Structure](#-file-structure) | 🗄️ [Database](#️-database-schema) |
| 🤝 [Team Activities](#-team-activities) | ⚙️ [Setup](#️-setup--installation) | 💬 [Contributing](#-contributing) |

---

## 🚀 Overview

The **TechFest website** is the central online home for the college's annual technical festival.

- 👩‍🎓 **Students** browse events, register for competitions and workshops, and form teams.
- 🧑‍💼 **Organizers** publish events, manage registrations, and export participant lists from an admin panel.
- 📱 **Everyone** gets a responsive site that works on phones, tablets, and laptops.

## 🎯 Goals

- ✅ Clean, responsive website for students and visitors
- ✅ Online event registration with full team support
- ✅ Schedules, venues, rules, and prizes in one place
- ✅ Admin dashboard to manage events and participants
- ✅ Modular codebase so the whole team can work in parallel

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|:--|:--|:--|
| 🎨 **Frontend** | HTML, CSS, JavaScript (React or plain JS) | Team's choice |
| ⚙️ **Backend** | Node.js + Express *(or Python + Flask/Django)* | Fast to build REST APIs |
| 🗄️ **Database** | MySQL *(or MongoDB)* | Relational data fits events and registrations |
| 🔐 **Auth** | JWT for students and admins | Stateless and simple |
| 🌿 **Version Control** | Git + GitHub | Branches, reviews, and history |
| ☁️ **Hosting** | Render / Vercel / college server | *To be decided* |

---

## 🗺️ Project Plan

The project runs in **7 phases**. Tick the boxes as tasks are completed.

```mermaid
flowchart LR
    P1[📋 1. Planning] --> P2[🎨 2. Design] --> P3[🗄️ 3. Backend]
    P3 --> P4[💻 4. Frontend] --> P5[✨ 5. Features]
    P5 --> P6[🧪 6. Testing] --> P7[🚀 7. Deploy]
```

<details open>
<summary><h3>📋 Phase 1 — Planning & Setup</h3></summary>

- [ ] Finalize tech stack and team roles
- [ ] Create GitHub repo and branch strategy (`main`, `dev`, feature branches)
- [ ] Define coding standards and folder conventions
- [ ] Set up development environment for all members
- [ ] Prepare wireframes for main pages

</details>

<details>
<summary><h3>🎨 Phase 2 — Design</h3></summary>

- [ ] Homepage layout (banner, featured events, countdown)
- [ ] Event listing and event detail pages
- [ ] Registration form and confirmation page
- [ ] Admin dashboard screens
- [ ] Responsive layouts for mobile and tablet

</details>

<details>
<summary><h3>🗄️ Phase 3 — Database & Backend</h3></summary>

- [ ] Create database schema ([see below](#️-database-schema))
- [ ] Set up database connection and environment config
- [ ] Build user registration and login APIs
- [ ] Build event CRUD APIs (create, read, update, delete)
- [ ] Build registration APIs (individual and team)
- [ ] Build admin APIs for events and participants
- [ ] Add input validation and error handling
- [ ] Write API documentation

</details>

<details>
<summary><h3>💻 Phase 4 — Frontend Development</h3></summary>

- [ ] Navigation bar and footer
- [ ] Homepage
- [ ] Events page with filters (category, date)
- [ ] Event detail page
- [ ] Login and signup pages
- [ ] Registration form with team member fields
- [ ] User dashboard (my registrations)
- [ ] Admin dashboard (manage events, view participants)
- [ ] Connect frontend to backend APIs

</details>

<details>
<summary><h3>✨ Phase 5 — Features & Enhancements</h3></summary>

- [ ] Event countdown timer
- [ ] Email confirmation on registration
- [ ] Search for events
- [ ] Downloadable participant lists (CSV) for admins
- [ ] Image upload for event posters

</details>

<details>
<summary><h3>🧪 Phase 6 — Testing</h3></summary>

- [ ] Unit tests for backend logic
- [ ] API testing (Postman or similar)
- [ ] Cross-browser and mobile testing
- [ ] Bug tracking and fixes
- [ ] User acceptance testing with a few students

</details>

<details>
<summary><h3>🚀 Phase 7 — Deployment & Handover</h3></summary>

- [ ] Production environment variables
- [ ] Deploy backend and database
- [ ] Deploy frontend
- [ ] Configure custom domain (if available)
- [ ] Final documentation and user guide
- [ ] Hand over to the college tech committee

</details>

---

## 📁 File Structure

<details open>
<summary><b>Click to collapse / expand the full tree</b></summary>

```text
college-techfest-website/
├── 📄 README.md
├── 📄 .gitignore
├── 📄 .env.example
├── 📄 package.json
│
├── 📂 docs/                        ← wireframes, API docs, meeting notes
│   ├── wireframes/
│   ├── api-docs.md
│   └── meeting-notes.md
│
├── 📂 database/                    ← SQL schema, seed data, migrations
│   ├── schema.sql
│   ├── seed.sql
│   └── migrations/
│
├── 📂 backend/                     ← server, APIs, business logic
│   ├── server.js
│   ├── config/
│   │   └── db.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── eventRoutes.js
│   │   ├── registrationRoutes.js
│   │   └── adminRoutes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── eventController.js
│   │   ├── registrationController.js
│   │   └── adminController.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Event.js
│   │   ├── Registration.js
│   │   └── Team.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── roleMiddleware.js
│   │   └── errorHandler.js
│   ├── utils/
│   │   └── emailService.js
│   └── tests/
│
├── 📂 frontend/                    ← everything users see
│   ├── index.html
│   ├── css/
│   │   ├── global.css
│   │   ├── home.css
│   │   └── admin.css
│   ├── js/
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── events.js
│   │   ├── registration.js
│   │   └── admin.js
│   ├── pages/
│   │   ├── events.html
│   │   ├── event-detail.html
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── signup.html
│   │   ├── dashboard.html
│   │   └── admin.html
│   └── assets/
│       ├── images/
│       └── icons/
│
└── 📂 uploads/                     ← not committed to Git
    └── event-posters/
```

</details>

### 🗂️ Folder Guide

| Folder | What lives here |
|:--|:--|
| 🖥️ `backend/` | Routes, controllers, models, middleware |
| 🎨 `frontend/` | Pages, styles, and client scripts |
| 🗄️ `database/` | Schema, seed data, migrations |
| 📝 `docs/` | Wireframes, API docs, meeting notes |
| 🖼️ `uploads/` | Event posters *(git-ignored)* |

---

## 🗄️ Database Schema

Five tables power the whole site.

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : makes
    EVENTS ||--o{ REGISTRATIONS : receives
    EVENTS ||--o{ TEAMS : has
    TEAMS ||--o{ REGISTRATIONS : "linked to"
    TEAMS ||--o{ TEAM_MEMBERS : contains
    USERS ||--o{ TEAM_MEMBERS : "is in"
    USERS ||--o{ EVENTS : "creates (admin)"

    USERS {
        int id PK
        string name
        string email UK
        string role
    }
    EVENTS {
        int id PK
        string title
        date event_date
        decimal registration_fee
        int created_by FK
    }
    TEAMS {
        int id PK
        int event_id FK
        string team_name
        int leader_id FK
    }
    TEAM_MEMBERS {
        int id PK
        int team_id FK
        int user_id FK
    }
    REGISTRATIONS {
        int id PK
        int user_id FK
        int event_id FK
        int team_id FK
        string payment_status
    }
```

### 📋 Table Details

<details>
<summary>👤 <b>users</b> — students and admins who log in</summary>

| Column | Type | Constraints | Description |
|:--|:--|:--|:--|
| `id` | INT | PK, AUTO_INCREMENT | Unique user ID |
| `name` | VARCHAR(100) | NOT NULL | Full name |
| `email` | VARCHAR(150) | UNIQUE, NOT NULL | Login email |
| `password_hash` | VARCHAR(255) | NOT NULL | Hashed password |
| `phone` | VARCHAR(15) | | Contact number |
| `college` | VARCHAR(150) | | College or department |
| `role` | ENUM('student','admin') | DEFAULT 'student' | User role |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Account creation time |

</details>

<details>
<summary>🎪 <b>events</b> — competitions, workshops, and talks</summary>

| Column | Type | Constraints | Description |
|:--|:--|:--|:--|
| `id` | INT | PK, AUTO_INCREMENT | Unique event ID |
| `title` | VARCHAR(150) | NOT NULL | Event name |
| `category` | VARCHAR(50) | | e.g., Coding, Robotics, Workshop |
| `description` | TEXT | | Full event details |
| `rules` | TEXT | | Event rules |
| `prize_pool` | VARCHAR(100) | | Prize information |
| `venue` | VARCHAR(150) | | Location |
| `event_date` | DATE | NOT NULL | Date of the event |
| `start_time` | TIME | | Start time |
| `end_time` | TIME | | End time |
| `team_size_min` | INT | DEFAULT 1 | Minimum team members |
| `team_size_max` | INT | DEFAULT 1 | Maximum team members |
| `registration_fee` | DECIMAL(8,2) | DEFAULT 0.00 | Fee in INR |
| `poster_url` | VARCHAR(255) | | Path to uploaded poster |
| `is_active` | BOOLEAN | DEFAULT TRUE | Show or hide event |
| `created_by` | INT | FK → users.id | Admin who created it |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Creation time |

</details>

<details>
<summary>👥 <b>teams</b> — teams formed for team-based events</summary>

| Column | Type | Constraints | Description |
|:--|:--|:--|:--|
| `id` | INT | PK, AUTO_INCREMENT | Unique team ID |
| `event_id` | INT | FK → events.id, NOT NULL | Event the team is for |
| `team_name` | VARCHAR(100) | NOT NULL | Team name |
| `leader_id` | INT | FK → users.id, NOT NULL | Team leader |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Creation time |

</details>

<details>
<summary>🧩 <b>team_members</b> — who belongs to each team</summary>

| Column | Type | Constraints | Description |
|:--|:--|:--|:--|
| `id` | INT | PK, AUTO_INCREMENT | Row ID |
| `team_id` | INT | FK → teams.id, NOT NULL | Parent team |
| `user_id` | INT | FK → users.id, NOT NULL | Member |
| `joined_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Join time |

</details>

<details>
<summary>🎟️ <b>registrations</b> — a user's registration for an event</summary>

| Column | Type | Constraints | Description |
|:--|:--|:--|:--|
| `id` | INT | PK, AUTO_INCREMENT | Registration ID |
| `user_id` | INT | FK → users.id, NOT NULL | Registered user |
| `event_id` | INT | FK → events.id, NOT NULL | Event registered for |
| `team_id` | INT | FK → teams.id, NULL | Team, if team event |
| `payment_status` | ENUM('pending','paid','free') | DEFAULT 'free' | Payment state |
| `status` | ENUM('confirmed','cancelled') | DEFAULT 'confirmed' | Registration state |
| `registered_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Registration time |

> 🔒 A unique key on `(user_id, event_id)` prevents duplicate registrations.

</details>

<details>
<summary>🧾 <b>Full SQL</b> — <code>database/schema.sql</code></summary>

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  phone VARCHAR(15),
  college VARCHAR(150),
  role ENUM('student','admin') DEFAULT 'student',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(150) NOT NULL,
  category VARCHAR(50),
  description TEXT,
  rules TEXT,
  prize_pool VARCHAR(100),
  venue VARCHAR(150),
  event_date DATE NOT NULL,
  start_time TIME,
  end_time TIME,
  team_size_min INT DEFAULT 1,
  team_size_max INT DEFAULT 1,
  registration_fee DECIMAL(8,2) DEFAULT 0.00,
  poster_url VARCHAR(255),
  is_active BOOLEAN DEFAULT TRUE,
  created_by INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (created_by) REFERENCES users(id)
);

CREATE TABLE teams (
  id INT AUTO_INCREMENT PRIMARY KEY,
  event_id INT NOT NULL,
  team_name VARCHAR(100) NOT NULL,
  leader_id INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (event_id) REFERENCES events(id),
  FOREIGN KEY (leader_id) REFERENCES users(id)
);

CREATE TABLE team_members (
  id INT AUTO_INCREMENT PRIMARY KEY,
  team_id INT NOT NULL,
  user_id INT NOT NULL,
  joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (team_id) REFERENCES teams(id),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE registrations (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  event_id INT NOT NULL,
  team_id INT NULL,
  payment_status ENUM('pending','paid','free') DEFAULT 'free',
  status ENUM('confirmed','cancelled') DEFAULT 'confirmed',
  registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uniq_user_event (user_id, event_id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (event_id) REFERENCES events(id),
  FOREIGN KEY (team_id) REFERENCES teams(id)
);
```

</details>

---

## 🤝 Team Activities

Recurring rhythms that keep the project moving:

| Activity | 🔁 When | 👤 Owner | 📌 Notes |
|:--|:--|:--|:--|
| 🗣️ Team standup / sync | Twice a week | Project lead | Progress and blockers |
| 🏃 Sprint planning | Start of each phase | All members | Assign tasks from the plan |
| 👀 Code review | Every pull request | Two reviewers | No direct pushes to `main` |
| 🖌️ Design review | End of Phase 2 | Designer + team | Approve wireframes before coding |
| 📖 API docs update | After each API change | Backend team | Keep `docs/api-docs.md` current |
| 🐞 Bug triage | Weekly | QA member | Label issues in GitHub |
| 🛢️ Database changes | As needed | Backend team | Add a migration, never edit schema directly |
| 📝 Meeting notes | After every meeting | Rotating member | Save in `docs/meeting-notes.md` |
| 🎤 Demo to committee | End of Phase 4 and 7 | Project lead | Collect feedback |

### 🌿 Git Workflow

```text
main ←── dev ←── feature/<task-name>
 🔒        🔀         🛠️
```

1. 🌱 Branch from `dev`: `git checkout -b feature/<task-name>`
2. 💾 Commit small, clear changes.
3. 📬 Open a pull request into `dev`.
4. ✅ Get one approval, then merge.
5. 🚀 Merge `dev` into `main` only at the end of each phase.

---

## ⚙️ Setup & Installation

```bash
# 1️⃣ Clone the repository
git clone https://github.com/<your-username>/college-techfest-website.git
cd college-techfest-website

# 2️⃣ Install dependencies
npm install

# 3️⃣ Create your environment file
cp .env.example .env

# 4️⃣ Create the database and load data
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql

# 5️⃣ Start the server
npm start
```

> ⚠️ Update `.env` with your database credentials and JWT secret before running.

---

## 💬 Contributing

We'd love your help! 🙌

1. 🎯 Pick a task from the [Project Plan](#️-project-plan).
2. 🌿 Create a branch using the Git workflow above.
3. 📂 Follow the folder conventions in [File Structure](#-file-structure).
4. 📬 Open a pull request with a short description.
5. 👀 Tag a reviewer.

---

## 📜 License

Educational use by the college tech committee. Add a license file before sharing publicly.

<div align="center">

**Built with ❤️ by the TechFest team**

⭐ Star this repo if it helped you!

</div>
