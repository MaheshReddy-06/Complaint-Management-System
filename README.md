
# Complaint Management System

A full-stack MERN application that enables citizens to submit and track complaints, while administrators can manage complaints, assign workers, and monitor resolution progress.

## Features

- User authentication with JWT
- Role-based access for users, admins, and workers
- Submit complaints with image attachments
- Track complaint status and history
- Admin dashboard for complaint management
- Assign complaints to workers
- Update complaint progress and resolution status
- Real-time notifications using Socket.io
- Complaint analytics and statistics
- Automatic escalation of overdue complaints

## Tech Stack

- **Frontend:** React.js, Tailwind CSS, Chart.js
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Real-time Communication:** Socket.io
- **Authentication:** JWT
- **Deployment:** Docker, Vercel

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <project-folder>
```

### 2. Start the Backend

```bash
cd backend
npm install
npm run dev
```

Configure the `.env` file using `.env.example`.

### 3. Start the Frontend

```bash
cd frontend
npm install
npm start
```

Configure the frontend environment variables.

## Complaint Status

Submitted → Under Review → In Progress → Resolved → Closed

## Project Structure

```text
Complaint-Management-System/
├── frontend/
├── backend/
├── docker-compose.yml
└── README.md
```

---

**Built with MongoDB, Express.js, React.js, and Node.js.**
