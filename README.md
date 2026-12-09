# Budget Tracker App

A comprehensive full-stack budget tracking application built with React, TypeScript, Node.js, and MongoDB.

## 🚀 Features

### Frontend (React + TypeScript)
- **Modern UI**: Built with React 19, TypeScript, and Tailwind CSS
- **Authentication**: Login/signup with JWT tokens
- **Expense Management**: Add, edit, delete, and categorize expenses
- **Budget Analysis**: Visual charts and analytics for spending patterns
- **In-app Notifications**: Instant feedback for user actions
- **Responsive Design**: Works seamlessly on desktop and mobile

### Backend (Node.js + Express + MongoDB)
- **RESTful API**: Complete CRUD operations for expenses and user management
- **Authentication**: JWT-based authentication with bcrypt password hashing
- **Database**: MongoDB with Mongoose ODM for data persistence
- **Security**: CORS configuration, input validation, and secure middleware
- **Notifications**: In-app notification system for user actions

## 🏗️ Project Structure

```
budget-app/
├── budget-app-frontend/          # React frontend application
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/              # Application pages
│   │   ├── context/            # React context providers
│   │   ├── services/           # API service layer
│   │   └── lib/                # Utility functions
│   └── package.json
├── budget-app-backend/           # Node.js backend API
│   ├── src/
│   │   ├── controllers/        # Request handlers
│   │   ├── models/             # MongoDB schemas
│   │   ├── routes/             # API routes
│   │   ├── middleware/         # Authentication & validation
│   │   └── config/             # Database & environment config
│   ├── api/                    # Vercel serverless functions
│   └── package.json
└── README.md
```

## 🛠️ Technology Stack

### Frontend
- **React 19** with TypeScript
- **Vite** for build tooling
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Axios** for API calls
- **Recharts** for data visualization

### Backend
- **Node.js** with Express.js
- **TypeScript** for type safety
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **bcrypt** for password hashing
- **Zod** for validation

## 🚀 Deployment

### Frontend (Vercel)
Vercel configuration is included; automatic deployment depends on the hosting project settings.

### Backend (Vercel Serverless)
The backend is configured as Vercel serverless functions with:
- MongoDB Atlas for database
- Environment variables for configuration
- Serverless hosting configuration

## 📱 API Endpoints

### Authentication
- `POST /api/signup` - User registration
- `POST /api/login` - User authentication

### Expenses (Protected)
- `GET /api/entries` - Get all user expenses
- `POST /api/entries` - Create new expense
- `PUT /api/entries/:id` - Update expense
- `DELETE /api/entries/:id` - Delete expense
- `GET /api/entries/analysis` - Budget analysis data

### Profile (Protected)
- `GET /api/profile` - Get user profile
- `PUT /api/profile` - Update user profile

### Notifications (Protected)
- `GET /api/notifications` - Get user notifications
- `PUT /api/notifications/:id/read` - Mark notification as read
- `PUT /api/notifications/mark-all-read` - Mark all as read

## 🔧 Development Setup

### Prerequisites
- Node.js compatible with Vite 7 (20.19+ or 22.12+) 
- MongoDB Atlas account
- Git

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/hassaan200416/budget-tracker-app.git
   cd budget-tracker-app
   ```

2. **Backend Setup**
   ```bash
   cd budget-app-backend
   npm install
   # Create .env using ENVIRONMENT.md
   # Configure your .env file with MongoDB URI and JWT secret
   npm start
   ```

3. **Frontend Setup**
   ```bash
   cd budget-app-frontend
   npm install
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## 📊 Features Overview

### User Management
- Registration and login
- Profile management with image upload
- Budget limit configuration
- Password reset functionality

### Expense Tracking
- Add expenses with categories
- Edit and delete existing expenses
- Date-based filtering and sorting
- Budget limit validation

### Analytics & Insights
- Monthly and yearly spending analysis
- Visual charts and graphs
- Budget vs actual spending comparison
- Spending trend analysis

### Notifications
- In-app notifications for actions
- Unread notification count
- Mark as read functionality

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- CORS configuration
- Input validation and sanitization
- Protected API routes
- Environment variable configuration

## 📈 Performance Optimizations

- Database indexing for fast queries
- Connection pooling for MongoDB
- Efficient React component structure
- Lazy loading and code splitting
- Optimized bundle sizes

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

The backend package declares ISC in its package manifest; no repository-wide license file is included.

## 👨‍💻 Author

**Hassaan Raheel**
- GitHub: [@hassaan200416](https://github.com/hassaan200416)
