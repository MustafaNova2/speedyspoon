# 🍽️ speedyspoon

This project is a full-featured web application designed to deliver a seamless experience for both users and administrators. It combines modern authentication, secure transactions, and efficient management tools into a clean and user-friendly interface.

---

## 🚀 Features

### 👤 User Panel

* User registration and login system
* Secure authentication with JWT
* Logout functionality
* Add products to cart
* Place orders
* Filter and browse food products

---

### 🛠️ Admin Panel

* Manage products efficiently
* Oversee and process orders
* Role-based access control for secure administration

---

### 🔐 Authentication & Security

* JWT-based authentication system
* Password hashing using Bcrypt
* Role-based identification
* Fully authenticated API endpoints

---

### 💳 Payments

* Integrated Stripe payment system
* Secure and reliable transaction handling

---

### 📡 API & Backend

* RESTful API architecture
* Structured and scalable backend
* Secure data handling and communication

---

## ✨ Highlights

* Clean and modern user experience
* Scalable architecture for future enhancements
* Secure by design with industry-standard practices

---

## 📌 Notes

This project is built with a focus on performance, security, and usability, making it a strong foundation for production-ready applications.

---


## Run Locally

Clone the project

```bash
    git clone https://github.com/MustafaNova2/speedyspoon
```
Go to the project directory

```bash
    cd Food-Delivery
```
Install dependencies (frontend)

```bash
    cd frontend
    npm install
```
Install dependencies (admin)

```bash
    cd admin
    npm install
```
Install dependencies (backend)

```bash
    cd backend
    npm install
```
Setup Environment Vaiables

```Make .env file in "backend" folder and store environment Variables
  JWT_SECRET=YOUR_SECRET_TEXT
  SALT=YOUR_SALT_VALUE
  MONGO_URL=YOUR_DATABASE_URL
  STRIPE_SECRET_KEY=YOUR_KEY
 ```

Setup the Frontend and Backend URL
   - App.jsx in Admin folder
      const url = YOUR_BACKEND_URL
     
  - StoreContext.js in Frontend folder
      const url = YOUR_BACKEND_URL

  - orderController in Backend folder
      const frontend_url = YOUR_FRONTEND_URL 

Start the Backend server

```bash
    nodemon server.js
```

Start the Frontend server

```bash
    npm start
```

Start the Backend server

```bash
    npm start
```
## Tech Stack
* [React](https://reactjs.org/)
* [Node.js](https://nodejs.org/en)
* [Express.js](https://expressjs.com/)
* [Mongodb](https://www.mongodb.com/)
* [Stripe](https://stripe.com/)
* [JWT-Authentication](https://jwt.io/introduction)
* [Multer](https://www.npmjs.com/package/multer)


Thats it! Have Fun!