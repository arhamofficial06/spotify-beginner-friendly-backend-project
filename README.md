# 🎵 Spotify Clone - Backend API

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-18.x-green.svg)
![Express](https://img.shields.io/badge/Express-5.x-blue.svg)
![MongoDB](https://img.shields.io/badge/MongoDB-9.x-brightgreen.svg)
![JWT](https://img.shields.io/badge/JWT-Auth-orange.svg)
![License](https://img.shields.io/badge/license-ISC-yellow)

**A beginner-friendly backend API for a music streaming platform like Spotify**

[Features](#features) •
[Tech Stack](#tech-stack) •
[Installation](#installation) •
[API Routes](#api-routes) •
[Project Structure](#project-structure) •
[Usage Examples](#usage-examples)

</div>

---

## ✨ Features

### 👤 User Features
- **User Registration** - Create new user accounts
- **User Login** - Secure authentication with JWT
- **Role-Based Access** - Two user roles: `user` and `artist`
- **Browse Music** - View all available music tracks
- **Browse Albums** - View all albums with details

### 🎨 Artist Features
- **Upload Music** - Artists can upload their music tracks
- **Create Albums** - Group multiple tracks into albums
- **Manage Content** - Artists can manage their uploaded content

### 🛠️ Technical Features
- **JWT Authentication** - Secure token-based authentication
- **ImageKit Integration** - Cloud storage for music files
- **MongoDB Database** - Flexible NoSQL database
- **RESTful API** - Clean and consistent API endpoints
- **Cookie-Based Auth** - Secure HTTP-only cookies

---

## 🚀 Tech Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | >=18.x | Runtime environment |
| Express.js | 5.2.1 | Web framework |
| MongoDB | - | Database |
| Mongoose | 9.3.0 | ODM for MongoDB |
| JWT | 9.0.3 | Authentication |
| bcryptjs | 3.0.3 | Password hashing |

### File Storage
| Technology | Purpose |
|------------|---------|
| ImageKit.io | Cloud storage for music files |
| Multer | File upload handling |

### Key Dependencies
```json
{
  "dependencies": {
    "@imagekit/nodejs": "^7.3.0",
    "bcryptjs": "^3.0.3",
    "cookie-parser": "^1.4.7",
    "dotenv": "^17.3.1",
    "express": "^5.2.1",
    "jsonwebtoken": "^9.0.3",
    "mongoose": "^9.3.0",
    "multer": "^2.1.1"
  }
}
```

---

## 📦 Installation

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- ImageKit account (for file storage)
- Git

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/spotify-clone-backend.git
   cd spotify-clone-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   
   Create a `.env` file in the root directory:
   ```env
   # Server Configuration
   PORT=3000

   # Database
   MONGO_URI=mongodb://127.0.0.1:27017/spotify_clone

   # JWT Secret
   JWT_SECRET=your_super_secret_jwt_key_here

   # ImageKit Configuration
   IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key_here
   ```

4. **Start MongoDB**
   
   Make sure MongoDB is running locally:
   ```bash
   mongod
   ```

5. **Run the application**
   
   Development mode:
   ```bash
   npm run dev
   ```
   
   Production mode:
   ```bash
   npm start
   ```

6. **Server is running!**
   ```
   http://localhost:3000
   ```

---

## 🌍 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 3000 |
| `MONGO_URI` | MongoDB connection string | mongodb://127.0.0.1:27017/spotify_clone |
| `JWT_SECRET` | Secret key for JWT tokens | (required) |
| `IMAGEKIT_PRIVATE_KEY` | ImageKit private key | (required) |

---

## 🛣️ API Routes

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/register` | Register new user | Public |
| POST | `/login` | Login user | Public |
| POST | `/logout` | Logout user | Public |

### Music Routes (`/api/music`)

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/upload` | Upload new music track | Artist only |
| POST | `/album` | Create new album | Artist only |
| GET | `/` | Get all music tracks | User only |
| GET | `/albums` | Get all albums | User only |
| GET | `/albums/:albumId` | Get album by ID | User only |

---

## 📁 Project Structure

```
spotify-clone-backend/
├── src/
│   ├── controllers/
│   │   ├── auth.controller.js    # Authentication logic
│   │   └── music.controller.js    # Music operations
│   ├── models/
│   │   ├── user.model.js          # User schema
│   │   ├── music.model.js         # Music schema
│   │   └── album.model.js         # Album schema
│   ├── routes/
│   │   ├── auth.routes.js         # Auth endpoints
│   │   └── music.routes.js        # Music endpoints
│   ├── middlewares/
│   │   └── auth.middleware.js     # JWT verification
│   ├── services/
│   │   └── storage.service.js     # ImageKit integration
│   ├── db/
│   │   └── db.js                   # Database connection
│   └── app.js                       # Express app setup
├── server.js                        # Entry point
├── .env                             # Environment variables
├── package.json                     # Dependencies
└── README.md                        # Documentation
```

---

## 📝 Usage Examples

### 1. Register a New User

**Request:**
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secure123",
  "role": "user"  // or "artist"
}
```

**Response:**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": "65f1a2b3c4d5e6f7a8b9c0d1",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### 2. Login User

**Request:**
```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secure123"
}
```

**Response:**
```json
{
  "message": "User logged in successfully",
  "user": {
    "id": "65f1a2b3c4d5e6f7a8b9c0d1",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### 3. Upload Music (Artist Only)

**Request:**
```bash
POST /api/music/upload
Content-Type: multipart/form-data
Cookie: token=your_jwt_token

--form 'title="My Song"'
--form 'music=@/path/to/song.mp3'
```

**Response:**
```json
{
  "message": "Music created successfully",
  "music": {
    "id": "65f1a2b3c4d5e6f7a8b9c0d2",
    "uri": "https://ik.imagekit.io/...",
    "title": "My Song",
    "artist": "65f1a2b3c4d5e6f7a8b9c0d1"
  }
}
```

### 4. Create Album (Artist Only)

**Request:**
```bash
POST /api/music/album
Content-Type: application/json
Cookie: token=your_jwt_token

{
  "title": "My Album",
  "musics": ["65f1a2b3c4d5e6f7a8b9c0d2", "65f1a2b3c4d5e6f7a8b9c0d3"]
}
```

**Response:**
```json
{
  "message": "Album created successfully",
  "album": {
    "id": "65f1a2b3c4d5e6f7a8b9c0d4",
    "title": "My Album",
    "artist": "65f1a2b3c4d5e6f7a8b9c0d1",
    "musics": ["65f1a2b3c4d5e6f7a8b9c0d2", "65f1a2b3c4d5e6f7a8b9c0d3"]
  }
}
```

### 5. Get All Music

**Request:**
```bash
GET /api/music
Cookie: token=your_jwt_token
```

**Response:**
```json
{
  "message": "Musics fetched successfully",
  "musics": [
    {
      "_id": "65f1a2b3c4d5e6f7a8b9c0d2",
      "uri": "https://ik.imagekit.io/...",
      "title": "My Song",
      "artist": {
        "_id": "65f1a2b3c4d5e6f7a8b9c0d1",
        "username": "john_doe"
      }
    }
  ]
}
```

---

## 🔐 Authentication Flow

### How It Works

1. **Registration/Login**
   - User provides credentials
   - Password is hashed with bcrypt
   - JWT token is generated and stored in HTTP-only cookie

2. **Protected Routes**
   - Client sends requests with cookie
   - Middleware verifies JWT token
   - Role-based access control (`user` vs `artist`)

3. **Logout**
   - Cookie is cleared
   - Token becomes invalid

### Middleware Example
```javascript
// Artist-only route protection
async function authArtist(req, res, next) {
  const token = req.cookies.token;
  
  if (!token) return res.status(401).json({ message: "Unauthorized" });
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    if (decoded.role !== "artist") {
      return res.status(403).json({ message: "You don't have access" });
    }
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ message: "Unauthorized" });
  }
}
```

---

## 💾 Database Models

### User Model
```javascript
{
  username: String (required, unique),
  email: String (required, unique),
  password: String (required),
  role: String (enum: ['artist', 'user'], default: 'user')
}
```

### Music Model
```javascript
{
  uri: String (required),
  title: String (required),
  artist: ObjectId (ref: 'user', required)
}
```

### Album Model
```javascript
{
  title: String (required),
  musics: [ObjectId (ref: 'music')],
  artist: ObjectId (ref: 'user', required)
}
```

---

## 🚦 Running the Application

### Development Mode
```bash
npm run dev
```
- Runs with nodemon for auto-restart
- Great for development

### Production Mode
```bash
npm start
```
- Runs with node
- Use in production environment

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open a Pull Request**

### Development Guidelines
- Follow existing code structure
- Add comments for complex logic
- Test your changes locally
- Update documentation as needed

---

## 📝 To-Do / Upcoming Features

- [ ] Add pagination for music listing
- [ ] Implement search functionality
- [ ] Add playlist feature
- [ ] Create frontend client
- [ ] Add music streaming endpoint
- [ ] Implement like/save functionality
- [ ] Add user profile management
- [ ] Create admin dashboard
- [ ] Add rate limiting
- [ ] Implement refresh tokens

---

## 📄 License

This project is licensed under the ISC License.

---

## 👨‍💻 Author

**Your Name**

- GitHub: [@yourusername](https://github.com/yourusername)

---

## 🙏 Acknowledgments

- Spotify for inspiration
- Express.js team
- MongoDB team
- ImageKit for file storage
- All contributors and users

---

<div align="center">

**⭐ Star this repository if you find it helpful! ⭐**

### Built with ❤️ for music lovers and developers

</div>