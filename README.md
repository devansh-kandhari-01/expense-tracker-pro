# 💰 Expense Tracker Pro

A full-stack **MERN Expense Tracker** that helps users manage their income, expenses, monthly budgets, and financial analytics through a clean and responsive web application.

## 🌐 Live Demo

**Live Website:**  
https://expense-tracker-pro-frontend-ea6p.vercel.app/login

**Backend API:**  
https://backend-gamma-ten-13.vercel.app/

**GitHub Repository:**  
https://github.com/devansh-kandhari-01/expense-tracker-pro

---

## ✨ Features

- 🔐 User registration and login
- 🔑 JWT-based authentication
- 🛡️ Protected routes
- 💸 Add, edit, and delete expenses
- 💰 Add, edit, and delete income
- 🎯 Create and manage monthly budgets
- 📊 Financial dashboard
- 📈 Spending analytics and charts
- 👤 User-specific financial data
- ⚙️ User settings
- ❓ Help and FAQ section
- 📱 Responsive user interface
- ✅ Form validation using Formik and Zod
- 📉 Category and payment-method spending analysis

---

## 🛠️ Tech Stack

### Frontend

- React
- Vite
- Tailwind CSS
- React Router
- Formik
- Zod
- Recharts
- React Icons

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs
- CORS

---

## 🏗️ Project Architecture

```text
                    Expense Tracker Pro
                            │
             ┌──────────────┴──────────────┐
             │                             │
        Frontend                       Backend
             │                             │
       React + Vite                  Node + Express
             │                             │
       React Router                  REST API
             │                             │
      Tailwind CSS                 JWT Middleware
             │                             │
       Formik + Zod                  Controllers
             │                             │
        Recharts                    Mongoose
             │                             │
             └──────────────┬──────────────┘
                            │
                         MongoDB
```

---

## 📁 Project Structure

```text
Expense Tracker Pro/
│
├── Backend/
│   ├── configuration/
│   │   └── mongodb_config.js
│   │
│   ├── controllers/
│   │   ├── auth_controller.js
│   │   ├── transaction_controller.js
│   │   └── budget_controller.js
│   │
│   ├── middleware/
│   │   └── auth_middleware.js
│   │
│   ├── models/
│   │   ├── user_model.js
│   │   ├── transaction_model.js
│   │   └── budget_model.js
│   │
│   ├── routes/
│   │   ├── auth_routes.js
│   │   ├── transaction_routes.js
│   │   └── budget_routes.js
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── Frontend/
│   └── expense-tracker-pro-frontend/
│       ├── src/
│       │   ├── components/
│       │   │   ├── NavBar.jsx
│       │   │   └── ProtectedRoute.jsx
│       │   │
│       │   ├── pages/
│       │   │   ├── Home.jsx
│       │   │   ├── Expenses.jsx
│       │   │   ├── Income.jsx
│       │   │   ├── Analytics.jsx
│       │   │   ├── Budgets.jsx
│       │   │   ├── Settings.jsx
│       │   │   ├── Help.jsx
│       │   │   ├── Logout.jsx
│       │   │   ├── Login.jsx
│       │   │   └── Register.jsx
│       │   │
│       │   ├── services/
│       │   │   └── transactionService.js
│       │   │
│       │   ├── App.jsx
│       │   └── App.css
│       │
│       ├── .env
│       ├── package.json
│       └── vite.config.js
│
└── README.md
```

---

# 📋 Main Pages

## 🏠 Dashboard

The Dashboard provides an overview of the user's financial activity.

It displays:

- Total income
- Total expenses
- Current balance
- Recent transactions
- Monthly financial trends
- Budget progress

The dashboard uses real transaction and budget data from the backend.

---

## 💸 Expenses

Users can:

- Add expenses
- View expenses
- Edit expenses
- Delete expenses

### Expense Categories

```text
Food
Transport
Shopping
Entertainment
Bills
Health
Education
Travel
Other
```

### Payment Methods

```text
Cash
UPI
Credit Card
Debit Card
Bank Transfer
Other
```

Expense records contain information such as:

```text
Amount
Category
Description
Date
Payment Method
Notes
```

---

## 💰 Income

Users can manage different income sources.

Examples include:

```text
Salary
Freelance
Investment
Other
```

Users can:

- Add income
- View income
- Edit income
- Delete income

Income and expenses use the same transaction system with different transaction types.

```text
type = income
type = expense
```

---

## 📊 Analytics

The Analytics page converts transaction data into useful financial insights.

It provides:

- Total income
- Total expenses
- Net savings
- Savings rate
- Daily average spending
- Income vs Expenses
- Expenses by Category
- Spending Trend
- Payment Method Breakdown
- Category Breakdown
- Financial Insights

Charts are built using **Recharts**.

---

## 🎯 Budgets

Users can create monthly budgets for different categories.

Example:

```text
Food           ₹5,000
Transport      ₹2,000
Shopping       ₹3,000
Bills          ₹4,000
Entertainment  ₹1,500
Health         ₹2,000
Rent           ₹15,000
```

Users can:

- Create budgets
- View budgets
- Edit budgets
- Delete budgets
- Monitor spending against budgets

---

## ⚙️ Settings

The Settings page provides options for:

- Profile information
- Currency
- Date format
- Language
- Theme
- Email notifications
- Budget alerts
- Weekly summary
- Unusual spending alerts

Current settings are stored locally in the browser.

---

## ❓ Help

The Help page provides:

- FAQ search
- FAQ categories
- Expandable answers
- Troubleshooting
- Quick links
- Support form

---

# 🔐 Authentication

Expense Tracker Pro uses **JWT authentication**.

## Registration

```http
POST /api/auth/register
```

A user provides:

```text
Name
Email
Password
```

The password is hashed using **bcryptjs** before being stored.

## Login

```http
POST /api/auth/login
```

After successful authentication, the backend returns a JWT token.

The frontend stores the authentication information in `localStorage`.

Protected requests include:

```http
Authorization: Bearer <token>
```

---

# 🛡️ Protected Routes

The frontend uses a `ProtectedRoute` component.

The application checks whether a JWT token exists in `localStorage`.

```text
User
  │
  ▼
Protected Route
  │
  ├── Token exists ──► Application
  │
  └── No token ──────► Login
```

The backend independently verifies the JWT before allowing access to protected API endpoints.

---

# 🔌 API Endpoints

## Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |

## Transactions

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/transactions` | Create transaction |
| GET | `/api/transactions` | Get user's transactions |
| GET | `/api/transactions/:id` | Get transaction by ID |
| PUT | `/api/transactions/:id` | Update transaction |
| DELETE | `/api/transactions/:id` | Delete transaction |

## Budgets

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/budgets` | Create budget |
| GET | `/api/budgets` | Get user's budgets |
| PUT | `/api/budgets/:id` | Update budget |
| DELETE | `/api/budgets/:id` | Delete budget |

Protected endpoints require a valid JWT token.

---

# 🗄️ Database Models

The application uses MongoDB with Mongoose.

## User

```text
name
email
password
createdAt
updatedAt
```

## Transaction

```text
user
type
amount
category
description
date
paymentMethod
notes
createdAt
updatedAt
```

Transaction types:

```text
income
expense
```

## Budget

```text
user
category
amount
month
createdAt
updatedAt
```

Each transaction and budget is associated with a specific user.

---

# 🔄 Data Flow

The application follows this flow:

```text
React Frontend
      │
      ▼
React Page
      │
      ▼
Service Function
      │
      ▼
REST API
      │
      ▼
Express Backend
      │
      ▼
JWT Authentication
      │
      ▼
Controller
      │
      ▼
Mongoose
      │
      ▼
MongoDB
      │
      ▼
API Response
      │
      ▼
React State
      │
      ▼
Updated UI
```

### Example: Adding an Expense

```text
User enters expense
        ↓
Formik
        ↓
Zod validation
        ↓
Expenses.jsx
        ↓
createTransaction()
        ↓
POST /api/transactions
        ↓
JWT verification
        ↓
Transaction Controller
        ↓
MongoDB
        ↓
Response
        ↓
React updates the page
```

---

# ✅ Form Validation

Expense forms use **Formik** and **Zod**.

Validation includes:

- Amount is required
- Amount must be greater than zero
- Category is required
- Description must be at least 3 characters
- Date is required
- Payment method is required
- Notes are optional

This helps prevent invalid data from being submitted.

---

# 🔒 Security

The application includes:

- JWT authentication
- Password hashing using bcryptjs
- Protected frontend routes
- Protected backend routes
- User-specific database queries
- Environment variables
- CORS configuration
- User-scoped transactions
- User-scoped budgets

Financial data is associated with the authenticated user's ID.

---

# 🧪 Testing

The application has been tested with scenarios including:

- User registration
- User login
- Invalid login credentials
- Adding expenses
- Editing expenses
- Deleting expenses
- Adding income
- Editing income
- Deleting income
- Creating budgets
- Editing budgets
- Deleting budgets
- Budget exceeded scenarios
- Multiple transactions in the same category
- Different transaction dates
- Empty forms
- Zero amount
- Negative amount
- Page refresh
- Logout/login
- User data isolation

---

# 💻 Local Installation

## 1. Clone the Repository

```bash
git clone https://github.com/devansh-kandhari-01/expense-tracker-pro.git
```

```bash
cd expense-tracker-pro
```

---

## 2. Backend Setup

Navigate to the backend:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

Start the backend:

```bash
npm run dev
```

Backend:

```text
http://localhost:5000
```

---

## 3. Frontend Setup

Open another terminal.

Navigate to:

```bash
cd Frontend/expense-tracker-pro-frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open the local Vite URL shown in the terminal.

---

# 🌐 Deployment

The application is deployed using **Vercel**.

## Frontend

```text
https://expense-tracker-pro-frontend-ea6p.vercel.app/login
```

## Backend

```text
https://backend-gamma-ten-13.vercel.app/
```

The deployed frontend communicates with the deployed backend using the `VITE_API_URL` environment variable.

---

# 🔗 Project Links

| Resource | Link |
|---|---|
| 🌐 Live Website | https://expense-tracker-pro-frontend-ea6p.vercel.app/login |
| ⚙️ Backend API | https://backend-gamma-ten-13.vercel.app/ |
| 💻 GitHub Repository | https://github.com/devansh-kandhari-01/expense-tracker-pro |

---

# 🔮 Future Improvements

Possible future improvements include:

- Persistent settings using MongoDB
- Change password functionality
- Forgot/reset password
- Email verification
- Advanced transaction filtering
- Transaction search
- CSV/PDF export
- Recurring transactions
- Recurring budgets
- More advanced financial reports
- Automated testing
- Improved backend validation
- Mobile application

---

# 📌 Project Status

**Active Development**

The core functionality of Expense Tracker Pro has been implemented, including:

- Authentication
- Expense management
- Income management
- Budget management
- Dashboard
- Analytics
- Settings
- Help
- JWT-protected APIs
- MongoDB data storage
- Production deployment

---

# 👨‍💻 Author

## Devansh Kandhari

GitHub:  
https://github.com/devansh-kandhari-01
