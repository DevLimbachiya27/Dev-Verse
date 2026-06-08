Dev-Verse — Admin User Management Panel
Dev-Verse is a server-side rendered (SSR) web application built with Node.js + Express that provides an admin dashboard for managing users. It follows the classic MVC (Model-View-Controller) architecture.

Tech Stack
Layer	Technology
Runtime	Node.js
Framework	Express 5
Templating	EJS
Database	MongoDB (via Mongoose)
Authentication	Passport.js (Local Strategy)
File Uploads	Multer
Sessions	express-session + cookie-parser
Core Features
Authentication — Login, register, and logout with session-based auth via Passport.js. Users can log in with either email or username (first name).
User CRUD — Full create, read, update, and delete operations on users:
Add User (

addUser.ejs
) — Form with fields for name, email, password, phone, DOB, role, city, gender, and avatar upload.
View Users (

viewUser.ejs
) — Lists all users from the database.
Edit User (

editUser.ejs
) — Pre-populated edit form with avatar re-upload support.
Delete User — Removes a user by ID.
Avatar Uploads — Profile images stored in 

public/uploads/
 via Multer with timestamped filenames.
Route Protection — All dashboard routes are guarded by a checkAuth middleware that redirects unauthenticated users to /login.
Project Structure
Dev-Verse/
├── app.js                      # Express server entry point (port 9000)
├── config/
│   ├── db.js                   # MongoDB connection (localhost:27017/dev-verse)
│   └── passport-config.js      # Passport Local Strategy setup
├── controllers/
│   └── admin-controller.js     # All route handler logic
├── models/
│   └── admin-model.js          # Mongoose User schema
├── routes/
│   └── admin-routes.js         # Route definitions + auth middleware
├── views/                      # EJS templates (login, register, home, CRUD pages)
│   ├── header.ejs / footer.ejs / sidebar.ejs   # Layout partials
│   └── home.ejs, login.ejs, register.ejs, ...
└── public/
    ├── assets/                 # Static assets (CSS, JS, images)
    └── uploads/                # User avatar uploads
Notable Details
No password hashing — Passwords are stored and compared as plain text (a security concern for production).
Database — Connects to a local MongoDB instance at mongodb://localhost:27017/dev-verse.
Server — Runs on port 9000 via nodemon for hot-reloading during development.
The home page view (

home.ejs
) is the largest template (~32KB), suggesting it contains the main dashboard with significant UI/layout


"Here is the video link."
https://drive.google.com/file/d/1sbj8ZwlFZxieVMjBX2grNarJcLDF7YSb/view?usp=sharing
