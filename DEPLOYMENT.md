# LMS Deployment Guide - Railway

This guide will help you deploy your Library Management System to Railway.app.

## Prerequisites

- GitHub/GitLab/Bitbucket account
- Railway.app account
- Your LMS project ready for deployment

## Step 1: Push Code to Git Repository

### 1.1 Initialize Git Repository (if not already done)

```bash
cd LMS
git init
git add .
git commit -m "Initial commit: LMS project ready for deployment"
```

### 1.2 Create Repository on GitHub/GitLab/Bitbucket

1. Go to your preferred Git hosting service
2. Create a new repository (e.g., `lms-library-management`)
3. **Do NOT** initialize with README, .gitignore, or license (since we already have these)

### 1.3 Push Your Code

```bash
git remote add origin https://github.com/yourusername/lms-library-management.git
git branch -M main
git push -u origin main
```

## Step 2: Deploy to Railway

### 2.1 Create Railway Account

1. Go to [Railway.app](https://railway.app)
2. Sign up using your GitHub/GitLab/Bitbucket account
3. Authorize Railway to access your repositories

### 2.2 Create New Project

1. Click "New Project"
2. Select "Deploy from GitHub repo"
3. Choose your LMS repository
4. Railway will automatically detect it's a Node.js project

### 2.3 Add MySQL Database

1. In your Railway project dashboard, click "New"
2. Select "Database" → "MySQL"
3. Railway will automatically create a MySQL database
4. The `DATABASE_URL` environment variable will be automatically set

### 2.4 Configure Environment Variables

In your Railway project settings, add these environment variables:

| Variable         | Value                            | Description                                                 |
| ---------------- | -------------------------------- | ----------------------------------------------------------- |
| `NODE_ENV`       | `production`                     | Environment mode                                            |
| `JWT_SECRET`     | `your-super-secret-jwt-key-here` | Secret key for JWT tokens (generate a strong random string) |
| `JWT_EXPIRES_IN` | `7d`                             | JWT token expiration time                                   |

**Important:** Generate a strong JWT_SECRET:

```bash
# Option 1: Using Node.js
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Option 2: Using OpenSSL
openssl rand -hex 64

# Option 3: Online generator
# Visit: https://generate-secret.vercel.app/64
```

### 2.5 Deploy

1. Railway will automatically start building and deploying your project
2. Monitor the build logs in the Railway dashboard
3. Once deployed, you'll get a public URL (e.g., `https://your-app-name.railway.app`)

## Step 3: Verify Deployment

### 3.1 Check Health Endpoint

Visit: `https://your-app-name.railway.app/`

You should see:

```json
{
  "message": "Library Management System API is running!",
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "environment": "production"
}
```

### 3.2 Test API Endpoints

Test your API endpoints:

- `POST https://your-app-name.railway.app/auth/register`
- `POST https://your-app-name.railway.app/auth/login`
- `GET https://your-app-name.railway.app/book`

## Step 4: Update Frontend Configuration

### 4.1 Update API Base URL

In your client code, update the API base URL to point to your Railway deployment:

```javascript
// In your client code, update the API base URL
const API_BASE_URL =
  process.env.NODE_ENV === "production"
    ? "https://your-app-name.railway.app"
    : "http://localhost:5000";
```

### 4.2 Deploy Frontend (Optional)

You can deploy your React frontend separately to:

- Vercel
- Netlify
- Railway (as a separate service)

## Environment Variables Reference

### Required for Production

- `DATABASE_URL` - Automatically provided by Railway MySQL service
- `JWT_SECRET` - Your secret key for JWT tokens
- `NODE_ENV` - Set to `production`

### Optional

- `JWT_EXPIRES_IN` - JWT token expiration (default: 7d)
- `PORT` - Server port (Railway sets this automatically)

### Local Development Only

- `DB_HOST` - Database host (localhost)
- `DB_USER` - Database username
- `DB_PASSWORD` - Database password
- `DB_PORT` - Database port (3306)
- `DB_NAME` - Database name

## Troubleshooting

### Common Issues

1. **Build Fails**

   - Check that all dependencies are in `package.json`
   - Ensure Node.js version is compatible (>=18.0.0)

2. **Database Connection Issues**

   - Verify `DATABASE_URL` is set correctly
   - Check Railway MySQL service is running

3. **JWT Errors**

   - Ensure `JWT_SECRET` is set
   - Verify JWT_SECRET is the same across deployments

4. **CORS Issues**
   - Update CORS settings in `server.js` if needed
   - Add your frontend domain to allowed origins

### Logs and Monitoring

- View logs in Railway dashboard
- Use Railway's built-in monitoring
- Set up alerts for errors

## Security Considerations

1. **Environment Variables**

   - Never commit `.env` files
   - Use strong, unique JWT secrets
   - Rotate secrets regularly

2. **Database Security**

   - Railway provides secure database connections
   - Use SSL connections in production

3. **API Security**
   - Implement rate limiting
   - Validate all inputs
   - Use HTTPS in production

## Scaling and Performance

1. **Database Optimization**

   - Add indexes for frequently queried fields
   - Monitor query performance

2. **Caching**

   - Implement Redis for session storage
   - Cache frequently accessed data

3. **Load Balancing**
   - Railway handles this automatically
   - Monitor resource usage

## Backup and Recovery

1. **Database Backups**

   - Railway provides automatic backups
   - Export data regularly for additional safety

2. **Code Backups**
   - Keep your Git repository updated
   - Tag releases for easy rollback

## Support

- Railway Documentation: https://docs.railway.app
- Railway Community: https://discord.gg/railway
- Project Issues: Create issues in your Git repository

---

**Congratulations!** Your LMS is now deployed and running on Railway! 🚀
