# MERN Product Items 🚀

A full-stack MERN (MongoDB, Express, React, Node.js) application to manage product items.
This project demonstrates CRUD operations, API integration, and full-stack deployment readiness.

---

## 🔧 Tech Stack

* **Frontend:** React (Vite)
* **Backend:** Node.js, Express.js
* **Database:** MongoDB Atlas
* **Tools:** Git, GitHub, Postman, VS Code

---

## 📂 Project Structure

```
MERN/
│
├── backend/        # Node + Express API
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── frontend/       # React app (Vite)
│   ├── src/
│   └── index.html
│
├── package.json
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/huipan18/MERN_Product_items.git
cd MERN_Product_items
```

---

### 2. Setup Backend

```
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Run backend:

```
npx nodemon server.js
```

Server will run at:

```
http://localhost:5000
```

---

### 3. Setup Frontend

```
cd frontend
npm install
npm run dev
```

Frontend runs at:

```
http://localhost:5174
```

---

## 🌐 Features

* Create product items
* Read / fetch products
* Update products
* Delete products
* MongoDB Atlas integration
* REST API architecture

---

## 🚀 Deployment

You can deploy this project using:

* **Frontend:** Vercel / Netlify
* **Backend:** Render / Railway
* **Database:** MongoDB Atlas

---

## 🧠 Learnings

* Full-stack MERN architecture
* API design using Express
* MongoDB Atlas integration
* Environment variables handling
* Debugging backend connection issues

---

## ⚠️ Important

* `.env` file is not included (for security reasons)
* Add your own MongoDB URI before running

---

## 📌 Future Improvements

* Add authentication (JWT)
* Improve UI/UX
* Add search & filtering
* Deploy with custom domain

---

## 👤 Author

**Keerat**
GitHub: https://github.com/huipan18

---

## ⭐ If you like this project

Give it a star ⭐ and feel free to contribute!
