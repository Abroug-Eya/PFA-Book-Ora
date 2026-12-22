# BOOK-ORA (ISSAT-BIB)

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JS-E34F26?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

A full-stack academic library management and student productivity platform built for the **ISSAT Kasserine** community. **BOOK-ORA (ISSAT-BIB)** brings together a digital book catalog, borrowing workflows, an interactive book assistant, a gamified community forum, a study planner, and an administrative dashboard.

---

## Features

### Student & Professor Portal (`ISSAT_LIB/Front_end/User`)
- **Authentication & Profiles**: Role-based registration (`student` / `professor`), login, profile management, password updates, and email OTP password reset via Nodemailer.
- **Digital Library & Uploads**: Browse approved books by category, view book details, borrow and return books, and submit new books/PDFs for admin review.
- **Chat-Ora Assistant**: Interactive book assistant (`BIB Assistant`) supporting catalog search, availability checks, category/mood recommendations, author lookups, reading-time estimates, and quizzes.
- **Community Hub**: Publish posts, write nested replies, view community statistics, and earn contributor points on the leaderboard.
- **Study Planner**: Manage tasks, notes, study sessions & streaks, reading goals, and calendar events (with `localStorage` fallback when offline).

### Admin Dashboard (`ISSAT_LIB/Front_end/Admin`)
- **Submission Moderation**: Live pending-approval notifications to approve or reject user-submitted books.
- **Collection & Loan Management**: Add or delete books, monitor active borrows and return history, view analytics charts, and manage user accounts.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express 5, Mongoose, Multer, Bcryptjs, Nodemailer, dotenv, CORS |
| **Database** | MongoDB |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Testing** | Python, Selenium (`test_login.py`) |

---

## Project Structure

```text
PFA-Book-Ora/
├── ISSAT_LIB/
│   ├── Back_end/
│   │   ├── middleware/        # Session auth helpers
│   │   ├── uploads/           # Uploaded covers & PDFs (git-ignored)
│   │   ├── .env.example       # Environment variable template
│   │   ├── Auth.js            # Auth, profile, user management & OTP email routes
│   │   ├── BookRoutes.js      # Book listing, upload & delete routes
│   │   ├── BorrowRoutes.js    # Borrow & return workflow routes
│   │   ├── Communityroutes.js # Community posts, replies & leaderboard routes
│   │   ├── notification.js    # Admin pending approvals & notifications
│   │   ├── plannerroutes.js   # Study planner routes
│   │   ├── seedBooks.js       # Initial catalog seed script
│   │   └── server.js          # Express entry point & MongoDB connection
│   └── Front_end/
│       ├── Admin/             # Admin dashboard (HTML, CSS, JS, assets)
│       └── User/              # Student/Professor portal (HTML, CSS, JS, assets)
├── test_login.py              # Selenium UI test suite for login
├── LICENSE                    # MIT License
└── .gitignore
```

---

## API Overview

| Base Path | Purpose |
| :--- | :--- |
| `/api` | Registration, login, profile updates, password reset OTP, and user management |
| `/books` | Approved catalog, admin book list, user uploads, and file submission |
| `/borrows` | Borrowing, returning, book status, and user borrow history |
| `/admin` | Pending book notifications, approvals, and rejections |
| `/community` | Posts, nested replies, community stats, and leaderboard |

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) running locally or a MongoDB Atlas URI

### Installation & Setup
1. **Clone the repository**
   ```bash
   git clone https://github.com/Abroug-Eya/PFA-Book-Ora.git
   cd PFA-Book-Ora/ISSAT_LIB/Back_end
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your `MONGO_URI`, `PORT` (default `3000`), and optional SMTP settings (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`) for welcome and OTP emails.

4. **Seed the initial book catalog (optional)**
   ```bash
   node seedBooks.js
   ```

5. **Start the server**
   ```bash
   npm start
   ```
   Open `http://localhost:3000/User/html/login.html` in your browser.

---

## Running Login UI Tests (Optional)

```bash
pip install selenium webdriver-manager
python test_login.py
```

Configure `BASE_URL`, `TEST_USERNAME`, and `TEST_PASSWORD` environment variables before running to test valid login against your running instance.

---

## Team

Built by students of **ISSAT Kasserine**:
- **Elies** — Full Stack Developer
- **Dhia** — Full Stack Developer
- **Eya** — Front-end Developer
- **Achref** — Frontend Developer
- **Amin** — Front-end Developer
- **Louay** — Front-end Developer
- **Yakin** — Conception

---

## License

This project is licensed under the [MIT License](LICENSE).
