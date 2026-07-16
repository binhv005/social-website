# MySocial - Social Network Web Application

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap)
![MVC](https://img.shields.io/badge/Architecture-MVC-blue)
![License](https://img.shields.io/badge/License-Educational-green)

A web-based social networking platform developed as a course project for **Web Application Development**. The system enables users to connect, share posts, interact with others, send messages, and manage personal profiles through a responsive web interface.

---

# Overview

MySocial is a web-based social networking application built using the MVC architecture. The project focuses on implementing the core functionalities commonly found in modern social media platforms, including:

- User authentication
- Social interactions
- Friend management
- Messaging
- Notifications
- Profile management
- Post management

The project was developed to practice full-stack web development concepts, database design, and software architecture.

---

# Features

## Authentication

- User Registration
- User Login
- Logout
- Forgot Password

---

## User Profile

- View personal profile
- Edit profile information
- Upload avatar
- View personal statistics

---

## Post Management

- Create post
- Edit post
- Delete post
- View news feed
- View post details
- Save posts
- Categorize posts

---

## Social Interaction

- Like posts
- Dislike posts
- Comment on posts
- Share posts

---

## Friend Management

- Send friend requests
- Accept requests
- Reject requests
- Remove friends
- Friend suggestions

---

## Messaging

- Private conversations
- Chat history
- Send messages

---

## Notifications

- Receive notifications
- Mark notifications as read

---

## Search

- Search users
- Search posts
- Filter posts by category

---

# Technology Stack

## Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap 5

## Backend

- PHP

## Database

- MySQL

## Architecture

- MVC (Model - View - Controller)

## Server

- Apache (XAMPP)

---

# System Architecture

The application follows the MVC design pattern.

```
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
    │
    ▲
View
```

### Model

Responsible for interacting with the database and handling business logic.

### View

Responsible for displaying user interfaces.

### Controller

Processes user requests and coordinates communication between Models and Views.

---

# Project Structure

```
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
│
├── database
│
└── README.md
```

---

# Database Design

The system is designed with a relational database consisting of multiple entities.

Main tables include:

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

The database supports:

- User authentication
- Social relationships
- Post interactions
- Messaging
- Notifications

> **ERD**

```
<img width="898" height="481" alt="image" src="https://github.com/user-attachments/assets/3260f139-c337-46d7-ba20-cb03395163c6" />

```

---

# Screenshots

## Home Page

```
<img width="942" height="411" alt="image" src="https://github.com/user-attachments/assets/2834e914-ea57-4a95-8565-25d2ec35e5de" />

```

---

## Friends Page

```
<img width="901" height="396" alt="image" src="https://github.com/user-attachments/assets/e20ee2e5-6438-4aba-a2c5-9334c398d4db" />

```

---

## Messages

```
<img width="871" height="335" alt="image" src="https://github.com/user-attachments/assets/892118a7-b8fd-4f35-b8ef-09c8f363b274" />

```

---

## Profile

```
<img width="803" height="358" alt="image" src="https://github.com/user-attachments/assets/452510f9-fb23-47cd-954e-4971ab48db7c" />

```

---

## Mobile Version

```
<img width="236" height="520" alt="image" src="https://github.com/user-attachments/assets/8f2778d1-d2c2-4d3c-aa84-6340add95ab1" />

<img width="238" height="530" alt="image" src="https://github.com/user-attachments/assets/b879a869-f40b-494c-86ac-79aad181b2e0" />

<img width="240" height="516" alt="image" src="https://github.com/user-attachments/assets/3439fbaa-5a24-4f53-8dfd-86a8e464bce2" />

<img width="264" height="566" alt="image" src="https://github.com/user-attachments/assets/b2f994e5-b460-48c6-920a-d16c1083dafb" />

```

---

# Installation Guide

## 1. Clone the repository

```bash
git clone https://github.com/binhv005/social-website
```

---

## 2. Move project to XAMPP

Copy the project into

```
xampp/htdocs/
```

---

## 3. Start Apache & MySQL

Open XAMPP Control Panel and start

- Apache
- MySQL

---

## 4. Import Database

Open

```
http://localhost/phpmyadmin
```

Create a database

```
SocialNetworkDB
```

Import the provided SQL file.

---

## 5. Configure Database

Update

```
app/config/config.php
```

```php
define("HOST", "localhost");
define("DB", "SocialNetworkDB");
define("USER", "root");
define("PASSWORD", "");
```

---

## 6. Run Project

Using PHP built-in server

```bash
php -S localhost:8000 router.php
```

or access

```
http://localhost/Web_SN
```

---

# Usage

### Register

Create a new account.

### Login

Authenticate using your credentials.

### Create Posts

Share text or images.

### Interact

Like, comment, and save posts.

### Add Friends

Connect with other users.

### Chat

Send private messages.

### Manage Profile

Update personal information and avatar.

---

# Future Improvements

Some planned improvements include:

- Real-time chat using WebSocket
- Image upload optimization
- Infinite scrolling
- Push notifications
- Dark Mode
- Responsive UI improvements
- Admin Dashboard
- RESTful API version
- Docker deployment
- Unit Testing
