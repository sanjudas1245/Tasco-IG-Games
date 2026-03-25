# 🎮 Tasco Games API Gateway (Node.js)

A scalable and secure API gateway built with Node.js for launching real-time games through a unified backend system.

## 🚀 Supported Games

* Mines
* Aviator
* Plinko
* Tower Rush
* Chicken Road
* Ludo Tournament

## ⚙️ Tech Stack

* Node.js (Backend API)
* MySQL (Database)
* REST APIs
* JWT Authentication

## 🔥 Core Features

* 🔐 Secure JWT-based authentication
* 👤 User validation & database integration
* 💰 Real-time balance management
* 🎮 Dynamic game routing system
* 🌐 External game provider integration
* 🔑 Session token handling
* 🛡️ HMAC-signed secure launch URLs
* ⚡ High-performance async processing

## 🧠 How It Works

1. Client sends request with gameCode
2. Backend validates JWT token
3. Fetches user & balance from MySQL
4. Maps gameCode → game_id
5. Calls external provider API
6. Generates secure launch URL
7. Returns playable game session

## 📡 Architecture

* Node.js API Layer
* MySQL Database
* External Gaming Gateway
* Real-time session management

## 🔐 Security

* Token-based authentication
* Signed URL with expiry
* Secure API communication

## 📌 Status

Actively developed and used in private deployments.

## 🚀 Future Plans

* Public API documentation
* Developer SDK
* Multi-game scaling system
* Open-source modules

## 👨‍💻 Developer

Independent backend developer focused on gaming APIs and real-time systems.
 For Contact (https://ombaku.com/#contact)
