# Multi-Currency Expense Splitter 💸

A full-stack MERN application for managing shared expenses across multiple currencies. Perfect for roommates, travel groups, or any scenario where people need to split costs and settle up fairly.

## 🎯 Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Group Management**: Create and manage expense groups
- **Multi-Currency Support**: Track expenses in different currencies with real-time conversion
- **Expense Tracking**: Add, edit, and delete expenses with detailed information
- **Smart Settlements**: Calculate who owes whom and settle debts efficiently
- **Balance History**: Keep track of all balance changes over time
- **Real-time Notifications**: Get notified about expense updates and settlements
- **Dashboard Analytics**: View spending trends and group statistics
- **Responsive UI**: Built with React and Tailwind CSS for all devices

## 🛠️ Tech Stack

### Backend
- **Node.js** with Express.js - RESTful API server
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication and authorization
- **bcryptjs** - Password hashing
- **Axios** - HTTP client for currency conversion
- **CORS** - Cross-Origin Resource Sharing

### Frontend
- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Hot Toast** - Toast notifications
- **React Icons** - Icon library

## 📋 Project Structure

```
multi_currency_expense_splitter_final/
├── backend/                    # Node.js/Express API server
│   ├── src/
│   │   ├── config/            # Database configuration
│   │   ├── controllers/        # Route handlers
│   │   │   ├── authController.js
│   │   │   ├── dashboardController.js
│   │   │   ├── expenseController.js
│   │   │   ├── groupController.js
│   │   │   ├── notificationController.js
│   │   │   └── settlementController.js
│   │   ├── middleware/         # Custom middleware
│   │   ├── models/             # MongoDB schemas
│   │   │   ├── User.js
│   │   │   ├── Group.js
│   │   │   ├── Expense.js
│   │   │   ├── Balance.js
│   │   │   ├── Settlement.js
│   │   │   ├── Notification.js
│   │   │   └── BalanceHistory.js
│   │   ├── routes/             # API endpoints
│   │   └── services/           # Business logic
│   │       ├── balanceService.js
│   │       └── currencyService.js
│   ├── seed/                   # Sample data for development
│   ├── server.js               # Entry point
│   └── package.json
├── frontend/                   # React Vite application
│   ├── src/
│   │   ├── components/         # Reusable React components
│   │   ├── pages/              # Page components
│   │   │   ├── AuthPage.tsx
│   │   │   ├── DashboardPage.tsx
│   │   │   ├── GroupPage.tsx
│   │   │   ├── AddExpensePage.tsx
│   │   │   ├── BalancePage.tsx
│   │   │   ├── NotificationsPage.tsx
│   │   │   └── ProfilePage.tsx
│   │   ├── context/            # React Context (Auth)
│   │   ├── services/           # API client
│   │   ├── styles/             # Global styles
│   │   ├── App.tsx             # Root component
│   │   └── main.tsx            # Entry point
│   ├── public/                 # Static assets
│   ├── vite.config.ts          # Vite configuration
│   ├── tailwind.config.js      # Tailwind configuration
│   ├── tsconfig.json           # TypeScript configuration
│   └── package.json
└── package.json                # Root package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd multi_currency_expense_splitter_final
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Setup Backend Environment**
   ```bash
   cp .env.example .env
   ```
   
   Update `.env` with your values:
   ```env
   MONGODB_URI=mongodb://localhost:27017/expense_splitter
   JWT_SECRET=your_jwt_secret_key
   PORT=5000
   EXCHANGE_RATE_API=https://api.exchangerate-api.com/v4/latest/
   ```

4. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

5. **Setup Frontend Environment (if needed)**
   Create `.env.local` in the frontend folder:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

### Running the Application

#### Development Mode (separate terminals)

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
Backend will run on `http://localhost:5000`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
Frontend will run on `http://localhost:5173`

#### Production Build

**Backend:**
```bash
cd backend
npm start
```

**Frontend:**
```bash
cd frontend
npm run build
npm run preview
```

### Seed Sample Data

To populate the database with sample data for testing:
```bash
cd backend
npm run seed
```

## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get current user profile

### Groups
- `GET /api/groups` - Get all user groups
- `POST /api/groups` - Create a new group
- `GET /api/groups/:id` - Get group details
- `PUT /api/groups/:id` - Update group
- `DELETE /api/groups/:id` - Delete group

### Expenses
- `GET /api/expenses/group/:groupId` - Get expenses for a group
- `POST /api/expenses` - Add new expense
- `PUT /api/expenses/:id` - Update expense
- `DELETE /api/expenses/:id` - Delete expense

### Balances
- `GET /api/dashboard/balances` - Get user balances
- `GET /api/dashboard/summary` - Get spending summary

### Settlements
- `GET /api/settlements/group/:groupId` - Get settlements for a group
- `POST /api/settlements` - Create settlement
- `PUT /api/settlements/:id` - Mark settlement as complete

### Notifications
- `GET /api/notifications` - Get user notifications
- `PUT /api/notifications/:id` - Mark notification as read

## 🗄️ Database Models

### User
- Stores user information (name, email, password hash, avatar)

### Group
- Represents an expense group with members

### Expense
- Individual expense records with amount, currency, and participants

### Balance
- Current balances between users

### Settlement
- Settlement agreements and payment records

### Notification
- User notifications for important events

### BalanceHistory
- Historical record of balance changes

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for authentication:
1. User registers or logs in
2. Backend returns JWT token
3. Token is stored in localStorage (frontend)
4. All subsequent API requests include the token in the Authorization header
5. Backend validates token with middleware

## 💱 Multi-Currency Support

The app supports real-time currency conversion using an external exchange rate API. Expenses can be logged in any currency and are automatically converted for settlement calculations.

## 🛣️ Development Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Backend changes in `/backend/src`
   - Frontend changes in `/frontend/src`

3. **Test Locally**
   ```bash
   cd backend && npm run dev
   cd frontend && npm run dev
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Push to Repository**
   ```bash
   git push origin feature/your-feature-name
   ```

## 📦 Build & Deployment

### Backend
```bash
cd backend
npm install --production
npm start
```

### Frontend
```bash
cd frontend
npm run build
# Serve the dist/ folder with your hosting service
```

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests if needed
5. Submit a pull request

## 📝 License

This project is licensed under the ISC License.

## 🐛 Troubleshooting

### Backend won't connect to MongoDB
- Ensure MongoDB is running: `mongod`
- Check `MONGODB_URI` in `.env` is correct
- Verify network connectivity to MongoDB server

### CORS Errors
- Ensure backend CORS middleware is configured correctly
- Check frontend API URL matches backend URL
- Backend runs on port 5000, frontend on 5173 by default

### Port Already in Use
```bash
# Kill process on port 5000 (backend)
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Kill process on port 5173 (frontend)
netstat -ano | findstr :5173
taskkill /PID <PID> /F
```

### Cannot find module errors
- Run `npm install` in both backend and frontend directories
- Clear node_modules and reinstall:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

## 📞 Support

For issues, questions, or suggestions, please open an issue in the repository.

---

**Happy Expense Splitting! 🎉**
