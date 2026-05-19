<div align="center">

# 🎓 Student Management System

### ☁️ 2-Tier Python Flask + MySQL Application on AWS

<br>

<img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-Framework-000000?style=for-the-badge&logo=flask"/>
<img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/Deployment-EC2-success?style=for-the-badge"/>
<img src="https://img.shields.io/badge/REST-API-blue?style=for-the-badge"/>

<br><br>

✨ Modern Cloud Native Student Application ✨

Built using Python Flask, MySQL and deployed on AWS EC2.

</div>

---

# 📖 Overview

This project is a modern **2-Tier Student Management System** deployed on AWS Cloud.

The application allows users to:

- ➕ Add Students
- 📋 View Student Records
- ✏️ Update Student Information
- ❌ Delete Student Records

The project demonstrates:

- Python Flask Backend Development
- MySQL Database Integration
- AWS EC2 Deployment
- REST API Implementation
- Cloud & DevOps Fundamentals

---

# 🏗️ Architecture

```text
                ┌───────────────────┐
                │     End Users     │
                └─────────┬─────────┘
                          │
                          ▼
              ┌──────────────────────┐
              │   Flask Application  │
              │      AWS EC2         │
              └─────────┬────────────┘
                        │
                        ▼
              ┌──────────────────────┐
              │    MySQL Database    │
              │    Database Server   │
              └──────────────────────┘
```

---

# 🌟 Features

| Feature | Description |
|---|---|
| ➕ Add Students | Create student records |
| 📋 View Students | Display all students |
| ✏️ Update Students | Edit student information |
| ❌ Delete Students | Remove student data |
| 🔗 REST APIs | API communication |
| ☁️ AWS Deployment | Hosted on EC2 |
| 🗄️ MySQL Support | Persistent storage |

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend Development |
| Flask | Web Framework |
| MySQL | Relational Database |
| HTML/CSS/JS | Frontend |
| AWS EC2 | Cloud Hosting |
| GitHub | Version Control |

---

# 📂 Project Structure

```bash
student-management-system/
│
├── app.py
├── requirements.txt
├── database.sql
│
├── templates/
│   ├── index.html
│   ├── students.html
│   └── add_student.html
│
├── static/
│   ├── style.css
│   └── script.js
│
└── README.md
```

---

# ☁️ AWS Deployment Steps

# 🚀 Step 1 — Launch EC2 Instance

- Create Ubuntu EC2 Instance
- Configure Security Groups

## 🔓 Open Required Ports

| Port | Usage |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 5000 | Flask App |
| 3306 | MySQL |

---

# 🔗 Step 2 — Connect to EC2

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

---

# 📦 Step 3 — Install Required Packages

```bash
sudo apt update

sudo apt install python3-pip mysql-server git -y
```

---

# 📥 Step 4 — Clone Repository

```bash
git clone https://github.com/your-username/student-management-system.git

cd student-management-system
```

---

# 🐍 Step 5 — Install Python Dependencies

```bash
pip3 install -r requirements.txt
```

---

# 🗄️ Step 6 — Configure MySQL Database

## Login to MySQL

```bash
sudo mysql
```

## Create Database

```sql
CREATE DATABASE studentdb;
```

## Create Database User

```sql
CREATE USER 'studentuser'@'localhost' IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON studentdb.* TO 'studentuser'@'localhost';

FLUSH PRIVILEGES;
```

---

# 📂 Step 7 — Import Database

```bash
mysql -u studentuser -p studentdb < database.sql
```

---

# ⚙️ Step 8 — Configure Flask Database Connection

Update database configuration inside `app.py`

```python
MYSQL_HOST='localhost'
MYSQL_USER='studentuser'
MYSQL_PASSWORD='password'
MYSQL_DB='studentdb'
```

---

# ▶️ Step 9 — Run Flask Application

```bash
python3 app.py
```

---

# 🌍 Access Application

```bash
http://YOUR_PUBLIC_IP:5000
```

---

# 🔥 REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/students` | Fetch students |
| POST | `/students` | Add new student |
| PUT | `/students/<id>` | Update student |
| DELETE | `/students/<id>` | Delete student |

---

# 🧪 API Testing

## 📋 Get Students

```bash
curl http://localhost:5000/students
```

## ➕ Add Student

```bash
curl -X POST http://localhost:5000/students \
-H "Content-Type: application/json" \
-d '{"name":"Sai","course":"Python","email":"sai@gmail.com"}'
```

---

# 🔐 Security Best Practices

- Use IAM Roles
- Restrict Security Groups
- Use HTTPS
- Store Secrets Securely
- Regularly Update Server
- Restrict Database Access

---

# 🚀 Future Enhancements

- 🐳 Docker Integration
- ⚙️ GitHub Actions CI/CD
- ☸️ Kubernetes Deployment
- 🌐 Nginx Reverse Proxy
- 🔒 SSL/HTTPS
- 📊 Monitoring & Logging

---

# 🤝 Contributing

```bash
Fork ➜ Clone ➜ Create Branch ➜ Commit ➜ Push ➜ Pull Request
```

---

# ⭐ Support

If you like this project:

- ⭐ Star the Repository
- 🍴 Fork the Project
- 🚀 Share with Others

---

<div align="center">

# 👨‍💻 Developed By

### Python • Flask • MySQL • AWS • DevOps

✨ Building Modern Cloud Applications ✨

</div>
