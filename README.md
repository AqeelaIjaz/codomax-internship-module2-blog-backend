# Blog App Backend — Codomax Internship Module 2

Node.js + Express + MongoDB backend for the Blog App. Handles user registration, login, and blog creation, and connects to the Module 1 frontend.

## 🧩 What's inside

```
backend/
├── config/db.js              # connects to MongoDB
├── models/User.js            # User schema
├── models/Blog.js            # Blog schema
├── controllers/authController.js   # register/login logic
├── controllers/blogController.js   # create/get blog logic
├── middleware/authMiddleware.js    # checks login token
├── routes/authRoutes.js
├── routes/blogRoutes.js
├── server.js                 # main entry point
├── .env.example               # template for secrets
├── frontend-integration-examples.js  # copy into your frontend JS
└── package.json
```

## ▶️ How to run it — step by step

### 1. Install Node.js
If not already installed, download from https://nodejs.org (LTS version).

### 2. Get a free MongoDB database
1. Go to https://www.mongodb.com/cloud/atlas/register and make a free account
2. Create a free "Shared Cluster"
3. Under **Database Access**, create a username/password
4. Under **Network Access**, click "Allow access from anywhere"
5. Click **Connect → Drivers**, copy the connection string — it looks like:
   `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/blogapp`

### 3. Install dependencies
Open a terminal in the `backend` folder and run:
```bash
npm install
```

### 4. Set up your environment variables
1. Rename `.env.example` to `.env`
2. Paste your MongoDB connection string into `MONGO_URI`
3. Put any random long string into `JWT_SECRET` (e.g. `mySuperSecretKey123!`)

Your `.env` should look like:
```
PORT=5000
MONGO_URI=mongodb+srv://youruser:yourpass@cluster0.xxxxx.mongodb.net/blogapp
JWT_SECRET=mySuperSecretKey123!
```

### 5. Run the server
```bash
npm run dev
```
If everything works, you'll see:
```
✅ MongoDB connected successfully
🚀 Server running on http://localhost:5000
```

### 6. Test it (before connecting frontend)
Use **Postman** or **Thunder Client** (VS Code extension) to test:

| Method | URL | Body (JSON) |
|--------|-----|--------------|
| POST | `http://localhost:5000/api/auth/register` | `{ "name": "Aqeela", "email": "a@a.com", "password": "123456" }` |
| POST | `http://localhost:5000/api/auth/login` | `{ "email": "a@a.com", "password": "123456" }` |
| POST | `http://localhost:5000/api/blogs` (needs `Authorization: Bearer <token>` header) | `{ "title": "My First Blog", "content": "Hello world" }` |
| GET | `http://localhost:5000/api/blogs` | — |

### 7. Connect your frontend
Open `frontend-integration-examples.js` — it has ready-made code for:
- Register form submit
- Login form submit
- Create Blog form submit
- Displaying all blogs on Home/Dashboard

Copy the relevant sections into your `js/script.js` file, and make sure your HTML form/input `id`s and `name`s match (explained in comments inside the file).

### 8. Run frontend + backend together
- Keep the backend running (`npm run dev`) in one terminal
- Open your frontend `index.html` with Live Server (or `python -m http.server`) in another
- Try registering a user, logging in, and creating a blog — it should all flow through to MongoDB

## 🚀 Deploying later (optional, for full-stack live demo)
- Backend: deploy free on **Render** (render.com) — connect your GitHub repo, set the same environment variables there
- Update `API_BASE` in your frontend JS to your deployed backend URL instead of `localhost:5000`

## 🔐 Security notes
- Passwords are hashed with bcrypt before saving — never stored as plain text
- Login returns a JWT token, which the frontend must send back for protected actions (like creating a blog)
- Never commit your real `.env` file — it's already excluded via `.gitignore`
