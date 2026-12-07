# 🎵 Moody Player — AI-Based Mood Detection Music App

**Moody Player** is a web application designed to explore the connection between facial expressions and music experiences. It uses facial-expression analysis to identify a user's predicted mood and provides a foundation for mood-based music recommendations.

Built with React, Node.js, Express, MongoDB, and face-api.js, the project combines frontend development, backend APIs, database integration, and browser-based AI models.

## ✨ Project Overview

The idea behind Moody Player is simple:

**Your mood, your music.**

Users can create an account, log in, and access an interface designed around mood detection and music discovery. The facial-expression detection component uses a webcam and face-api.js models to estimate facial expressions.

## 🚀 Features

### 🤖 Facial Expression Detection
- Webcam access for facial-expression analysis
- Face detection using `face-api.js`
- Facial-expression recognition
- Predicted expression and confidence score
- Expression probability data

### 🔐 User Authentication
- User registration
- User login
- Password hashing with bcrypt
- JWT-based login token generation
- MongoDB user storage

### 🎧 User Interface
- Modern dark-themed interface
- Responsive layouts
- Home dashboard
- Mood scanning interface
- Library and profile screens
- Navigation components

### 📊 Mood Data Management
- Save detected mood information
- Store confidence scores
- Store happy, neutral, and surprised expression values
- Backend APIs for creating, reading, updating, and deleting mood records

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development server and build tool |
| Tailwind CSS | UI styling |
| JavaScript (ES6+) | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modelling |
| face-api.js | Facial-expression analysis |
| Axios | API communication |
| JWT | Authentication tokens |
| bcryptjs | Password hashing |
| Lucide React | Icons |

## 🧠 How Mood Detection Works

The application uses a browser-based facial-expression detection workflow.

1. The user opens the mood scanning interface.
2. The browser requests webcam permission.
3. The application loads the required face-api.js models.
4. The camera captures the user's face.
5. The face detection model identifies a face.
6. The expression model estimates facial-expression probabilities.
7. The application selects the expression with the highest probability.
8. The predicted mood, confidence score, and expression values are sent to the backend.
9. The backend stores the mood data in MongoDB.

**Note:** Facial-expression analysis estimates visible expressions. It cannot reliably determine a person's actual emotional state.

## 🏗️ Project Architecture

```text
MOODY-PLAYER/
│
├── FrontEnd/
│   ├── public/
│   │   └── models/
│   │       └── Face API model files
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── BottomNav.jsx
│   │   │   └── FacialExpression.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Scan.jsx
│   │   │   ├── Library.jsx
│   │   │   └── Profile.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── auth.controller.js
│   │   │   └── song.controller.js
│   │   │
│   │   ├── db/
│   │   │   └── db.js
│   │   │
│   │   ├── models/
│   │   │   ├── user.model.js
│   │   │   └── song.model.js
│   │   │
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   └── song.routes.js
│   │   │
│   │   └── app.js
│   │
│   ├── server.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- Node.js and npm
- MongoDB database
- Git
- A modern web browser with webcam support

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd moody-player-main
```

Replace the repository URL with your actual GitHub repository URL.

### 2. Setup the Backend

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend:

```bash
npm run dev
```

The backend runs on:

```text
http://localhost:5000
```

### 3. Setup the Frontend

Open another terminal:

```bash
cd FrontEnd
npm install
npm run dev
```

Vite will display the local development URL in your terminal, usually:

```text
http://localhost:5173
```

Open that URL in your browser.

### 4. Webcam Permission

Allow camera access when prompted by the browser.

The application requires webcam permission for facial-expression detection. Camera access generally requires localhost or a secure HTTPS connection.

## 🔗 Backend API Endpoints

The backend currently defines the following API endpoints.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in an existing user |

### Mood Data

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/songs` | Save mood data |
| GET | `/api/songs` | Retrieve all mood records |
| GET | `/api/songs/:id` | Retrieve a mood record |
| PUT | `/api/songs/:id` | Update a mood record |
| DELETE | `/api/songs/:id` | Delete a mood record |

## 🗄️ Database Models

The project currently includes two Mongoose models.

**User Model**
- Username
- Email
- Password
- Created and updated timestamps

**Song Model (currently used for mood records)**
- Mood
- Confidence
- Happy expression score
- Neutral expression score
- Surprised expression score
- Created and updated timestamps

## 🔒 Privacy and Security

- Webcam access requires browser permission.
- Passwords are hashed before being stored.
- Login generates a JWT token.
- Database credentials and secret keys should be stored in environment variables.
- Do not upload `.env` files or expose private credentials on GitHub.

## 📌 Current Development Status

Moody Player is a work in progress.

The project currently includes frontend screens, authentication APIs, MongoDB models, and facial-expression detection integration.

Some screens, including parts of the Library and Profile, currently use demonstration content. A complete music recommendation and playback system is not yet implemented.

## 🔮 Future Enhancements

- Mood-based song recommendation engine
- Music streaming and playback functionality
- Personalized playlists
- Real mood history from MongoDB
- Improved user profile management
- Protected routes and authentication middleware
- Improved mobile experience
- More facial-expression analysis options

## 🎯 Learning Outcomes

Building this project has provided practical experience with:

- React component development
- REST API development
- Frontend and backend integration
- MongoDB and Mongoose
- User authentication
- JWT and password hashing
- Webcam integration
- AI model integration using face-api.js
- Managing application data

## 👨‍💻 Developer

**MR-ALENN**

GitHub: [@MR-ALENN](https://github.com/MR-ALENN)

---

*Built with creativity, curiosity, and a passion for learning through development.*

