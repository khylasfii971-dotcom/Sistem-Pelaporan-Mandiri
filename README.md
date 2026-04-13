# Sistem-Pelaporan-Mandiri
This project is a web-based reporting system designed to help Posyandu (community health service) manage and monitor health data efficiently. The system allows cadres to input data such as child growth, pregnant women check-ups, and generate reports automatically.

# HOW TO RUN THE APPLICATION
1. Clone Repository
git clone https://github.com/your-username/sistem-pelaporan-mandiri.git
cd sistem-pelaporan-mandiri

2. Move to Local Server
XAMPP → htdocs/
Laragon → www/

3. Setup Database
Open: http://localhost/phpmyadmin
Create database: posyandu_db
Import .sql file (if available)

4. Configure Database
Edit file:
config/koneksi.php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "posyandu_db";

5. Run Server
Start:
Apache
MySQL

6. Access Application
http://localhost/sistem-pelaporan-mandiri


# PROJECT STRUCTURE

sistem-pelaporan-mandiri/
│
├── app/
│   ├── controllers/        # Logic for handling user requests
│   ├── models/             # Database interaction (CRUD)
│   └── views/              # UI / frontend pages
│
├── config/
│   └── koneksi.php         # Database configuration
│
├── public/
│   ├── assets/
│   │   ├── css/            # Stylesheets
│   │   ├── js/             # JavaScript files
│   │   └── images/         # Images & icons
│   │
│   └── index.php           # Main entry point
│
├── database/
│   └── posyandu_db.sql     # Database schema & sample data
│
├── routes/
│   └── web.php             # Application routes (optional if using MVC)
│
├── .env                    # Environment configuration (optional)
├── .gitignore              # Ignored files in Git
└── README.md               # Project documentation

* You can simplify this structure if using **PHP Native**
* If using **Laravel**, structure will be automatically generated
* Keep sensitive data (like database config) inside `.env` if possible

# DEMONSTRATION
https://drive.google.com/file/d/13A6TUVvR9Ows21Gdpl6FZP_IiZxw1Z_W/view?usp=sharing
