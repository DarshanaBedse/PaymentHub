# 💳 PaymentHub – P2P Payment Application

A full-stack Peer-to-Peer (P2P) payment application built using React.js, Node.js, Express.js and MongoDB, with a focus on secure authentication, server-side validation and reliable backend operations.

## 📌 Overview

PaymentHub is a full-stack application designed to demonstrate peer-to-peer payment workflows and secure backend development.

The application follows a zero-trust approach by validating user input on the server rather than relying only on frontend validation.

It demonstrates how frontend and backend technologies work together to build secure, maintainable web applications.

## ✨ Key Features

- **User Authentication:** JWT-based authentication for protected application functionality.
- **Input Validation:** Zod-based schema validation for incoming requests.
- **Server-Side Security:** Backend validation to prevent reliance on untrusted client-side input.
- **Database Integration:** MongoDB and Mongoose for data persistence.
- **RESTful APIs:** Backend API development using Node.js and Express.js.
- **Responsive UI:** React.js and Tailwind CSS for the user interface.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT) |
| Validation | Zod |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```text
           User
             |
             v
      React.js Frontend
             |
             v
       REST API Requests
             |
             v
      Node.js + Express
             |
       +-----+------+
       |            |
       v            v
   JWT Auth    Zod Validation
       |            |
       +-----+------+
             |
             v
       Mongoose ODM
             |
             v
          MongoDB
```

## 🔐 Security Approach

Security is an important part of PaymentHub.

- JWT-based authentication for protected routes.
- Server-side validation using Zod.
- Validation of incoming API requests.
- Database operations through Mongoose.
- Zero-trust approach: frontend input is never considered automatically trustworthy.

## 📂 Project Structure

Update this structure to match your actual repository:

```text
PaymentHub/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   └── package.json
│
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/DarshanaBedse/payment.git
```

### 2. Navigate to the project directory

```bash
cd payment
```

### 3. Install dependencies

Install frontend and backend dependencies in their respective directories:

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

### 4. Configure environment variables

Create a `.env` file in the backend directory.

Add the environment variables required by your application, such as:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Use the exact variable names expected by your backend code. Never commit actual secrets or credentials.

### 5. Run the application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Refer to the respective `package.json` files for the actual scripts and folder names.

## 📸 Screenshots

Add screenshots of your actual application here.

| Application | Screenshot |
|---|---|
| Home Page | Add home page screenshot |
| Login / Signup | Add authentication screenshot |
| Dashboard | Add dashboard screenshot |
| Payment Interface | Add payment interface screenshot |

## 🎯 Learning Outcomes

Through this project, I explored:

- Full-stack application development.
- REST API design and integration.
- JWT-based authentication.
- Backend request validation using Zod.
- MongoDB database integration.
- Secure handling of client-server communication.

## 🔮 Future Improvements

- Transaction history and filtering.
- Enhanced transaction security.
- Improved error handling and logging.
- Automated backend testing.
- Deployment and production monitoring.

## 👩‍💻 Author

**Darshana Bedse**

- GitHub: [@DarshanaBedse](https://github.com/DarshanaBedse)
- LinkedIn: [Add your LinkedIn profile]

---

⭐ If you find this project interesting, feel free to explore the repository!
