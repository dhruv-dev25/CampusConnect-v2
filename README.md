# 🎓 CampusConnect+

> **An AI-powered campus navigation & study assistant for MMMUT (Madan Mohan Malaviya University of Technology).**

[![Node.js](https://img.shields.io/badge/Node.js-v18+-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-v4.17-lightgrey.svg)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248.svg)](https://www.mongodb.com/)
[![Gemini API](https://img.shields.io/badge/AI-Gemini_Pro-blue.svg)](https://deepmind.google/technologies/gemini/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📖 Overview

**CampusConnect+** is a lightweight, all-in-one platform designed to help MMMUT students navigate campus life effortlessly. It solves three major problems: finding departments, accessing study resources, and getting instant answers to campus-related queries.

Powered by **Google Gemini AI** and **gTTS (Google Text-to-Speech)**, the app supports **voice interaction in both English and Hindi**, making it accessible and intuitive.

---

## 🚀 Key Features

| Feature | Description |
| :--- | :--- |
| **🗺️ Campus Navigation** | Map links & 360° panoramic views for every department. |
| **📚 StudyHub** | Centralized repository to upload & access notes, papers, and resources. |
| **🤖 AI Assistant** | Context-aware AI that answers queries about the campus natural language. |
| **🎙️ Voice AI** | **Spoken answers** in English & Hindi! Auto-detects language. |
| **🇮🇳 Hindi Support** | Full support for Hindi queries (e.g., "सीएसई कहाँ है?"). |
| **🔍 Smart Search** | Instantly find departments, labs, or study materials. |
| **🔐 Secure Auth** | Optional JWT-based login/registration for personalized experiences. |
| **⚙️ RESTful API** | Modular, documented, and production-ready error handling. |

---

## 🧠 Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Node.js + Express** | High-performance backend server |
| **MongoDB Atlas** | Scalable cloud database |
| **Mongoose** | ODM for structured data modeling |
| **Google Gemini API** | Generative AI for reasoning and answering |
| **gTTS (Google TTS)** | Free text-to-speech conversion |
| **OpenStreetMap** | Open-source map integration |
| **JWT + bcryptjs** | Secure user authentication |
| **Cloudinary** *(Optional)* | Media storage for 360° views & files |

---

## ⚙️ Local Setup Guide

Follow these steps to run the project locally.

### 1. Clone the Repository
```bash
git clone https://github.com/dhruv-gupta-dev/CampusConnect
cd CampusConnect

```

### 2. Install Dependencies

```bash
npm install

```

### 3. Environment Configuration

Create a `.env` file in the root directory and add your credentials:

```bash
PORT=5000
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_google_gemini_api_key
JWT_SECRET=your_super_secret_key_123

```

### 4. Seed Database (Optional)

Populate the database with initial department data:

```bash
node seedData.js

```

### 5. Start the Server

```bash
# Production mode
npm start

# Development mode (with nodemon)
npm run dev

```

Server runs at: `http://localhost:5000`

---

## 📡 API Endpoints

### 🏫 Departments (`/api/departments`)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | List all departments |
| `GET` | `/search?name=cse` | Search department by name |
| `GET` | `/:id` | Get details by ID |
| `POST` | `/` | Add new department (Admin) |
| `PUT` | `/:id` | Update department details |

### 📚 StudyHub (`/api/studyhub`)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | List all resources |
| `GET` | `/:department` | Get resources by dept (e.g., `/CSE`) |
| `GET` | `/search?keyword=ai` | Search by title or tags |
| `POST` | `/` | Upload a new resource |

### 🤖 AI Assistant & Voice (`/api/ai`)

| Method | Endpoint | Body | Description |
| --- | --- | --- | --- |
| `POST` | `/query` | `{ "query": "..." }` | Text response from AI |
| `POST` | `/query/voice` | `{ "query": "..." }` | **Returns MP3 Audio** |

---

## 🗣️ Voice AI Examples

The system uses **gTTS** to generate audio responses. It automatically detects if the query is in Hindi or English.

#### 🇬🇧 English Query

**Input:**

```json
POST /api/ai/query/voice
{ "query": "Where is the library?" }

```

**Output:** MP3 Audio 🔊

> *"The Central Library is located near the administrative block at coordinates..."*

#### 🇮🇳 Hindi Query

**Input:**

```json
POST /api/ai/query/voice
{ "query": "सीएसई विभाग कहाँ है?" }

```

**Output:** MP3 Audio 🔊

> *"कंप्यूटर साइंस विभाग २६.७५६९ निर्देशांक पर स्थित है..."*

---

## 🚀 Deployment (Render.com)

This project is optimized for free deployment on Render.

1. **Push to GitHub.**
2. Go to **[Render.com](https://render.com)** -> New Web Service.
3. Connect your repository.
4. **Settings:**
* **Build Command:** `npm install`
* **Start Command:** `node index.js`


5. **Environment Variables:** Add `MONGO_URI`, `GEMINI_API_KEY`, etc.
6. **Deploy!** 🚀

---

## 🔮 Future Roadmap

* [ ] 📱 **Mobile App** (React Native)
* [ ] 💬 **Real-time Chat** interface for AI
* [ ] 📂 **File Uploads** via Cloudinary
* [ ] ⭐ **Favorites System** for students to save resources
* [ ] 📅 **Campus Events Feed** integration

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

<div align="center">

**Hackathon Ready 2025** 🏆





Made with ❤️ for **MMMUT Students**





*Search. Navigate. Learn. Speak.*

</div>

```

```