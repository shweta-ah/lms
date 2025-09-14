# Library Management System (LMS)

A full-stack Library Management System built with React, Node.js, Express, and MySQL.

## Features

- **User Authentication**: Register, login, and role-based access control
- **Book Management**: Add, edit, delete, and search books
- **Borrowing System**: Borrow and return books with due dates
- **Admin Panel**: Administrative functions for managing users and books
- **Responsive Design**: Modern UI built with React and Tailwind CSS

## Tech Stack

### Frontend

- React 19
- Vite
- Tailwind CSS
- React Router DOM
- Axios
- Lucide React (Icons)

### Backend

- Node.js
- Express.js
- MySQL
- JWT Authentication
- bcryptjs (Password hashing)
- CORS

## Project Structure

```
LMS/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── lib/           # Utility functions
│   │   └── assets/        # Static assets
│   └── package.json
├── server/                # Node.js backend
│   ├── src/
│   │   ├── config/        # Database configuration
│   │   ├── controllers/   # Route controllers
│   │   ├── middleware/    # Custom middleware
│   │   ├── models/        # Database models
│   │   ├── routes/        # API routes
│   │   └── server.js      # Main server file
│   └── package.json
├── DEPLOYMENT.md          # Deployment guide
└── README.md
```

## Quick Start

### Prerequisites

- Node.js (>=18.0.0)
- MySQL
- npm or yarn

### Local Development

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd LMS
   ```

2. **Install dependencies**

   ```bash
   # Install server dependencies
   cd server
   npm install

   # Install client dependencies
   cd ../client
   npm install
   ```

3. **Set up environment variables**

   ```bash
   # Copy the example environment file
   cp env.example .env

   # Edit .env with your database credentials
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_PORT=3306
   DB_NAME=library_management_system
   JWT_SECRET=your_super_secret_jwt_key
   JWT_EXPIRES_IN=7d
   NODE_ENV=development
   PORT=5000
   ```

4. **Start the development servers**

   ```bash
   # Terminal 1: Start the backend server
   cd server
   npm run dev

   # Terminal 2: Start the frontend development server
   cd client
   npm run dev
   ```

5. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## API Endpoints

### Authentication

- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login user

### Books

- `GET /book` - Get all books
- `POST /book` - Add a new book (Admin only)
- `PUT /book/:id` - Update a book (Admin only)
- `DELETE /book/:id` - Delete a book (Admin only)

### Borrowing

- `GET /borrow` - Get borrowing records
- `POST /borrow` - Borrow a book
- `PUT /borrow/:id/return` - Return a book

## User Roles

- **User**: Can view books and borrow/return books
- **Admin**: Full access to all features including user and book management

## Deployment

This project is configured for easy deployment on Railway.app. See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

### Quick Railway Deployment

1. Push your code to GitHub/GitLab/Bitbucket
2. Create a new project on [Railway.app](https://railway.app)
3. Connect your repository
4. Add a MySQL database service
5. Set environment variables:
   - `JWT_SECRET` (generate a strong random string)
   - `NODE_ENV=production`
6. Deploy!

## Environment Variables

### Required

- `JWT_SECRET` - Secret key for JWT tokens
- `DATABASE_URL` - Database connection string (auto-provided by Railway)

### Optional

- `JWT_EXPIRES_IN` - JWT token expiration (default: 7d)
- `NODE_ENV` - Environment mode (development/production)
- `PORT` - Server port (default: 5000)

### Local Development Only

- `DB_HOST` - Database host
- `DB_USER` - Database username
- `DB_PASSWORD` - Database password
- `DB_PORT` - Database port
- `DB_NAME` - Database name

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Support

If you encounter any issues or have questions, please create an issue in the repository.

---

**Happy Coding!** 📚✨
