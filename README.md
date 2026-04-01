# 🏛️ Dr. Harisingh Gour University - Department Complaint Management System

A robust, full-stack grievance and complaint portal designed specifically for **Dr. Harisingh Gour University (Sagar University)**. This system allows students to securely file, track, and provide feedback on complaints across various university departments. It features a modern **Glassmorphism** UI, a **Python Flask** backend, and a persistent **SQLite database**.

---

## 🚀 Key Features

### 👨‍🎓 For Students
- **Account Management**: Secure student registration and login. Validates duplicate Roll Numbers or Emails.
- **Dynamic Complaint Filing**:
  - **AI-Powered Priority Detection**: The backend analyzes complaint text and categories to automatically assign a priority tier (High, Medium, Low).
  - **Evidence Upload**: Support for attaching image evidence (saved as Base64 strings in the database).
  - **Dynamic Departments**: Includes a custom text input if the 'Other' department is selected.
- **Automated Tracking**:
  - Unique Complaint Reference IDs generated (e.g., `DHGU-XXXXXXXX`).
  - Integrated tracking history synced automatically with the student's local session.
- **Feedback Loop**: Students can submit experience feedback on their complaints once the admin marks them as "Resolved".

### 👨‍💼 For Administrators
- **Secure Admin Portal**: Centralized login area for university officials.
- **Advanced Control Dashboard**:
  - **Complaints Management**: View and update the status of complaints (Pending Review -> In Process -> Resolved).
  - **Dynamic Filtering**: Instantly sort and filter complaints by priority to address the most critical issues first.
  - **Feedback Viewing**: Review student feedback on resolved complaints.
- **Student Registry**: A full directory of registered students with the ability to manage and remove accounts if necessary.

---

## 🛠️ Technology Stack

### **Frontend**
- **HTML5**: Semantic web structure.
- **CSS3 (Custom)**: Modern **Glassmorphism** design, responsive layout, CSS variables, gradients, and interactive animations. No external UI frameworks.
- **Vanilla JavaScript (ES6)**: State management, DOM manipulation, File Reader API (for image base64 conversion), and Fetch API for backend communication.
- **Local Storage**: Client-side session management (`jhaSession`).

### **Backend**
- **Python 3.x**: Core backend server language.
- **Flask**: Lightweight WSGI web application framework to serve static files and handle API routes.
- **Flask-CORS**: Handles Cross-Origin Resource Sharing for seamless API requests.

### **Database**
- **SQLite**: Lightweight, persistent relational database for storing students and complaints.
- **Flask-SQLAlchemy**: Object-Relational Mapping (ORM) for secure and efficient database interactions safely mitigating SQL injection risks.

---

## 🔄 Application Workflow

1. **User Authentication (Signup/Login)**:
   - Student creates an account using their Full Name, Roll Number, Email, and Password.
   - The system checks the database to prevent duplicate Roll Numbers or Emails.
   - On successful login, the application syncs previously filed complaint IDs to the user's dashboard utilizing `localStorage`.

2. **Filing a Complaint**:
   - The authenticated student fills out the complaint form (Department, Category, Issue description, and optional Evidence Image).
   - Information is sent via the `POST /api/complaints` endpoint.
   - The backend runs an `analyze_priority` function scanning the text for keywords (e.g., *harassment*, *emergency*, *urgent*) to assign a High, Medium, or Low severity.
   - The SQLite database is updated, and the student receives a secure `DHGU-XXXX` tracking reference ID.

3. **Tracking & Feedback**:
   - The student navigates to the "Track Status" section and enters their Reference ID.
   - The frontend queries `GET /api/track/<id>` and displays the rich visual status (Pending, Processing, Resolved), along with the originally submitted image evidence.
   - If the status is **Resolved**, the UI dynamically displays a feedback form allowing the student to comment on the resolution experience via `POST /api/feedback/<id>`.

4. **Admin Resolution Workflow**:
   - The Admin logs into the portal using the master credentials.
   - The dashboard dynamically fetches all records (`GET /api/admin/complaints` and `GET /api/admin/students`).
   - Admins can sort complaints using the dropdown filter (event listeners dynamically re-render the view).
   - Admins change the complaint status using a dropdown that triggers `PUT /api/admin/complaint/<id>`.

---

## 📂 Project Structure

```text
/Department_Complaint_System
│
├── backend/
│   ├── app.py              # Main Python Flask server, models, & API routes
│   └── university.db       # Persistent SQLite Database (Auto-generated on run)
│
├── index.html              # Main Single-Page Application (SPA) HTML
├── style.css               # Modern UI & Responsive Glassmorphism styles
├── script.js               # Frontend business logic, session handling, API calls
├── university-logo.png     # Official University Logo
└── hero-bg.png             # Hero background asset
```

---

## 📝 Setup & Installation

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system.

### 2. Install Dependencies
Navigate to the root directory or `backend` directory and install the required Python packages:
```bash
pip install flask flask-sqlalchemy flask-cors
```

### 3. Start the Server
Run the Flask server. Be sure to run it from within the `backend` directory so the database generates properly:
```bash
cd backend
python app.py
```
*(The server will typically start on `http://127.0.0.1:5000`)*

### 4. Access the Portal
The Flask backend serves the frontend files automatically!
Open your web browser and navigate to:
**`http://127.0.0.1:5000`**

---

## 🔐 Default Admin Credentials
To access the Admin Portal, use the following default credentials built into the backend:
- **Email**: `admin@dhgu.edu.in`
- **Password**: `admin123`

---

## 🌐 API Endpoints Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| **POST** | `/api/register` | Register a new student |
| **POST** | `/api/login` | Authenticate a student and retrieve history |
| **POST** | `/api/complaints` | Submit a new complaint (with Base64 image) |
| **GET**  | `/api/track/<id>`| Get status & details of a complaint by ID |
| **POST** | `/api/feedback/<id>` | Submit feedback for a resolved complaint |
| **POST** | `/api/admin/login` | Authenticate the admin |
| **GET**  | `/api/admin/complaints`| Fetch all complaints for the admin dashboard |
| **GET**  | `/api/admin/students`| Fetch the student registry |
| **PUT**  | `/api/admin/complaint/<id>`| Update complaint status |
| **DELETE**| `/api/admin/complaint/<id>`| Delete a complaint |
| **DELETE**| `/api/admin/student/<id>` | Delete a student account |

---

## ✨ Developed For
**Dr. Harisingh Gour University**, Sagar (M.P.).  
*Built for a transparent, efficient, and student-first administrative experience.*
# AI-based-complain-management-system
