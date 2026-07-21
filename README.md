# 💰 FinSight

A full-stack personal finance management application built using the **MERN stack** that enables users to securely manage income, expenses, and budgets through an intuitive dashboard and interactive financial analytics.

The application provides secure authentication, real-time financial insights, category-wise expense tracking, and budget monitoring to help users make informed financial decisions.

---

## ✨ Features

### 🔐 Authentication
- Secure user registration and login
- JWT-based authentication
- Password hashing using BcryptJS
- Protected routes for authenticated users

### 💵 Income & Expense Management
- Add and delete transactions
- Categorize income and expenses
- Sort and filter transactions by:
  - Date
  - Category
  - Amount
- Persistent transaction history

### 📊 Financial Dashboard
- Overview of total income, expenses, and balance
- Top spending categories
- Income vs Expense comparison
- Monthly financial trends

### 📈 Data Visualization
- Interactive Pie Charts
- Monthly Trend Graphs
- Category-wise expense analytics
- Built using Recharts

### 🎯 Budget Management
- Create budgets for selected periods
- Track spending against budget
- Receive alerts for:
  - Overspending
  - Staying within budget
  - Remaining budget

---

## 🛠 Tech Stack

| Layer | Technologies |
|--------|--------------|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, BcryptJS |
| Charts | Recharts |
| Package Manager | npm |

---

## 📁 Project Structure

```
Finance-Tracker/
│
├── Frontend/
├── controllers/
├── middlewares/
├── models/
├── routes/
├── config.js
├── index.js
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/amritesh-ak/Finance-Tracker.git
cd Finance-Tracker
```

---

### 2. Install Backend Dependencies

```bash
npm install
```

---

### 3. Install Frontend Dependencies

```bash
cd Frontend
npm install
```

---

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=8005
```

> **Note:** Never commit your `.env` file or credentials to GitHub.

---

### 5. Start the Backend

```bash
npm start
```

---

### 6. Start the Frontend

Open another terminal.

```bash
cd Frontend
npm start
```

The frontend will run on:

```
http://localhost:3000
```

Backend:

```
http://localhost:8005
```

---

## 📊 Application Workflow

```
React Frontend
        │
        │ REST API
        ▼
Express.js Server
        │
        ▼
MongoDB Database
```

---

## 📌 Key Functionalities

- User Authentication
- Expense Tracking
- Income Management
- Budget Planning
- Financial Analytics
- Category-wise Reports
- Responsive Dashboard

---

## 🚀 Future Improvements

- Group expense management
- Recurring transactions
- Export reports (CSV/PDF)
- Dark mode
- Email notifications
- Multi-currency support
- Savings goal tracker
- AI-powered spending insights

---

## 📚 Learning Outcomes

This project helped strengthen my understanding of:

- Full-stack MERN development
- RESTful API design
- JWT Authentication
- MongoDB schema design
- Secure password management
- React component architecture
- State management
- Financial data visualization
- Building scalable CRUD applications

---

## 👨‍💻 Author

**Amritesh Kumar**

- GitHub: https://github.com/amritesh-ak

---

## 📄 License

This project is intended for educational, learning, and portfolio purposes.
