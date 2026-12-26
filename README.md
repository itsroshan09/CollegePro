# 🏫 CollegePro – College Management Web Application

**CollegePro** is a full-stack web application designed to streamline and digitalize college-level administrative and student interactions. It allows admins, staff, and students to manage academic workflows such as attendance, announcements, timetables, and more—all in one place.

---

## 🧠 Project Overview

This project demonstrates your ability to build scalable, database-driven, and user-role-based systems using modern web technologies. It simulates a real-world college portal system.

---

## 🧰 Tech Stack

- **Frontend**: HTML5, CSS3, Bootstrap
- **Backend**: PHP
- **Database**: MySQL
- **Tools**: VS Code, Git, XAMPP/WAMP, phpMyAdmin

---

## 📸 Features

- 🧑‍🏫 **Admin Panel**: Manage students, staff, subjects, schedules
- 👨‍🎓 **Student Portal**: View attendance, receive announcements, access timetable
- 🧑‍💼 **Staff Portal**: Mark attendance, upload assignments/resources
- 📬 Real-time announcements and messaging
- 🔐 Role-based access for Admin, Staff, and Students
- 📊 Dashboard with dynamic content (e.g., charts, tables)

---

## 📂 Project Structure

CollegePro/

├── admin/ # Admin dashboard & functionality

├── student/ # Student dashboard

├── staff/ # Staff portal

├── includes/ # DB connections, session handlers

├── css/, js/, assets/ # Static files

├── db/collegepro.sql # MySQL database schema

├── index.php # Login and main entry point

└── README.md


---

## 🚀 How to Run

### Prerequisites:
- XAMPP / WAMP installed
- MySQL + Apache running
- Web browser

### Steps:
1. Clone or download the repository:
   ```bash
   git clone https://github.com/itsroshan09/CollegePro.git
Place the folder in htdocs (for XAMPP) or www (for WAMP)

Import the collegepro.sql file into phpMyAdmin

Start Apache & MySQL

Go to http://localhost/CollegePro/ in your browser

Login using default credentials (from the database)

🔒 Default Roles (for Testing)
Role	Username	Password
Admin	admin	admin123
Staff	staff1	staff123
Student	student1	student123

Check your database or users table to modify credentials

🎯 Learning Outcomes
Building complete role-based systems

Mastering PHP + MySQL integration

Creating clean UI with Bootstrap

Validating forms, handling sessions, and securing access

🔮 Future Enhancements
Attendance analytics with graphs (Chart.js)

Student assignment uploads and evaluations

Notice board with image/file attachments

Email or SMS integration for notifications

Admin reports (PDF download/export)

👨‍💻 Author

Roshan Patil

LinkedIn | GitHub


📜 License
This project is open-source and available under the MIT License.
