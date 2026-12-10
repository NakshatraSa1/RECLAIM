# RECLAIM
# 🔍 FindFlow – Lost & Found Detector

### Find What's Lost. Reunite What's Found.

FindFlow is a web-based Lost and Found platform designed to help people report missing belongings, discover found items, and reconnect lost possessions with their rightful owners.

Our goal is to make finding lost belongings easier, faster, and more accessible through a centralized digital platform.

---

## 🚀 Features

- 📦 **Report Lost Items** – Submit details about belongings you've lost.
- 🔎 **Report Found Items** – Help others recover their missing possessions.
- 📅 **Date-Based Reporting** – Include the date an item was lost or found.
- 🖼️ **Item Details** – Provide descriptions and relevant information.
- 🔍 **Browse & Search** – Explore reported lost and found items.
- 🤝 **Reconnect Owners** – Help bridge the gap between lost items and their owners.
- 🌐 **Easy Access** – Use the platform directly through a web browser without mandatory account registration.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Backend | Node.js |
| Server Framework | Express.js |
| Database | MongoDB |
| AI Integration | Google Gemini API |

---

## 📁 Project Structure

```text
FindFlow/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   └── package.json
│
├── .env.example
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- MongoDB connection
- Google Gemini API key (if AI features are enabled)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd FindFlow
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure Environment Variables

Create the required `.env` files using `.env.example` as a reference.

Configure the required values:

- MongoDB connection string
- Gemini API key, if required
- Backend port
- Frontend API URL

**Important:** Never upload actual API keys, passwords, or `.env` files to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local URL printed in your frontend terminal.

---

## 🎯 Problem We Solve

Lost belongings can be difficult to recover because information is scattered across different locations, people, and communication channels.

FindFlow provides a centralized platform where users can report lost and found belongings, making it easier to discover potential matches and reconnect items with their owners.

---

## 💡 Our Vision

To create a smarter and more accessible lost-and-found ecosystem where technology helps reduce the frustration of losing valuable belongings.

---

## 👥 Team

**Project:** FindFlow – Lost & Found Detector

**Developed for:** Hackathon Project

---

## 📄 License

Developed for educational and hackathon purposes.

