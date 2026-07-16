# 🌐 MySocial - Social Network Web Application

<p align="center">

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap)
![MVC](https://img.shields.io/badge/Architecture-MVC-blue)
![License](https://img.shields.io/badge/License-Educational-green)

</p>

<p align="center">
A web-based social networking platform built with <b>PHP, MySQL, Bootstrap</b> following the <b>MVC Architecture</b>.
</p>

---

# 🎥 Demo

### ▶️ Demo Video

> **YouTube:**  
> https://youtu.be/-S2Ns-sulvs?si=XUdnbUxn4MjiQIoT


# 📖 Overview

MySocial is a web-based social networking application developed as a course project for **Web Application Development**.

The application allows users to connect with friends, share posts, exchange messages, and interact through likes, comments, and notifications.

This project was built to practice:

- MVC Architecture
- PHP Backend Development
- MySQL Database Design
- Responsive UI Design
- Object-Oriented Programming

---

# ✨ Features

## 🔐 Authentication

- User Registration
- User Login
- Logout
- Forgot Password

## 👤 User Profile

- Edit Profile
- Upload Avatar
- Personal Information
- User Statistics

## 📝 Post Management

- Create Post
- Edit Post
- Delete Post
- Save Posts
- Categories
- News Feed

## ❤️ Social Interaction

- Like / Dislike
- Comment
- Share Posts

## 👥 Friend Management

- Friend Requests
- Accept / Reject Requests
- Remove Friends
- Friend Suggestions

## 💬 Messaging

- Private Chat
- Chat History
- Send Messages

## 🔔 Notifications

- Receive Notifications
- Mark as Read

## 🔍 Search

- Search Users
- Search Posts
- Filter Categories

---

# 🛠 Technology Stack

| Category | Technologies |
|----------|--------------|
| 🎨 Frontend | HTML5, CSS3, JavaScript, Bootstrap 5 |
| ⚙️ Backend | PHP |
| 🗄 Database | MySQL |
| 🏗 Architecture | MVC |
| 🌐 Server | Apache (XAMPP) |

---

# 🏛 System Architecture

```text
Client
   │
   ▼
Controller
   │
   ▼
Model
   │
   ▼
MySQL Database
   ▲
   │
View
```

---

# 📂 Project Structure

```text
MySocial
│
├── app
│   ├── controllers
│   ├── models
│   ├── views
│   │   ├── layouts
│   │   ├── components
│   │   └── pages
│   ├── core
│   └── config
│
├── public
├── database
└── README.md
```

---

# 🗄 Database Design

Main entities:

- Account
- Profile
- Post
- PostCategory
- Image
- Comment
- PostLike
- SavedPost
- FriendRequest
- Friendship
- ChatBox
- Message
- Notification

### 📌 Entity Relationship Diagram

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/3260f139-c337-46d7-ba20-cb03395163c6">
</p>

---

# 📸 Screenshots

## 🏠 Home Page

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/2834e914-ea57-4a95-8565-25d2ec35e5de">
</p>

---

## 👥 Friends

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/e20ee2e5-6438-4aba-a2c5-9334c398d4db">
</p>

---

## 💬 Messages

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/892118a7-b8fd-4f35-b8ef-09c8f363b274">
</p>

---

## 👤 Profile

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/452510f9-fb23-47cd-954e-4971ab48db7c">
</p>

---

## 📱 Mobile Version

<p align="center">

<img width="220" src="https://github.com/user-attachments/assets/8f2778d1-d2c2-4d3c-aa84-6340add95ab1">

<img width="220" src="https://github.com/user-attachments/assets/b879a869-f40b-494c-86ac-79aad181b2e0">

<img width="220" src="https://github.com/user-attachments/assets/3439fbaa-5a24-4f53-8dfd-86a8e464bce2">

<img width="220" src="https://github.com/user-attachments/assets/b2f994e5-b460-48c6-920a-d16c1083dafb">

</p>

---

# 🚀 Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/binhv005/social-website.git
```

### 2️⃣ Move to XAMPP

Copy the project into:

```text
xampp/htdocs/
```

### 3️⃣ Start Services

- Apache
- MySQL

### 4️⃣ Import Database

Create a database named:

```text
SocialNetworkDB
```

Import the provided SQL file.

### 5️⃣ Configure Database

Update:

```text
app/config/config.php
```

```php
define("HOST","localhost");
define("DB","SocialNetworkDB");
define("USER","root");
define("PASSWORD","");
```

### 6️⃣ Run the Project

```bash
php -S localhost:8000 router.php
```

or open:

```text
http://localhost/Web_SN
```

---

# 🎯 Usage

- 👤 Register an account
- 🔐 Login
- 📝 Create and manage posts
- ❤️ Like & Comment
- 👥 Add friends
- 💬 Send messages
- 👤 Manage profile
- 🔔 Receive notifications

---

# 🚧 Future Improvements

- 💬 Real-time Chat (WebSocket)
- 🌙 Dark Mode
- 🔔 Push Notifications
- 📱 Responsive UI Improvements
- 🐳 Docker Deployment
- ⚡ RESTful API
- 🧪 Unit Testing
- ♾ Infinite Scrolling


⭐ **If you like this project, don't forget to give it a Star!** ⭐

</p>
