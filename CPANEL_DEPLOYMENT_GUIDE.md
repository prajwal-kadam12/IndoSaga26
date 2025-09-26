# cPanel Deployment Guide for IndoSaga Furniture

## Prerequisites
- cPanel hosting account with Node.js support
- MySQL database access
- Domain name configured

## Step 1: Upload Files
1. Upload all project files to your cPanel public_html directory
2. If using a subdirectory, upload to `/public_html/IndoSaga/`

## Step 2: Environment Configuration
1. Copy `.env.cpanel.example` to `.env`
2. Fill in your actual values:

### Database Configuration
```env
DATABASE_URL="mysql://cpanel_user:password@localhost/database_name"
DB_HOST="localhost"
DB_USER="your_cpanel_db_user"
DB_PASSWORD="your_db_password"
DB_NAME="your_database_name"
```

### Auth0 Configuration
1. Go to Auth0 dashboard
2. Update settings based on your deployment:

**If deploying to domain root (public_html/):**
- Allowed Callback URLs: `https://yourdomain.com/callback`
- Allowed Logout URLs: `https://yourdomain.com`
- Allowed Web Origins: `https://yourdomain.com`

**If deploying to subdirectory (public_html/IndoSaga/):**
- Allowed Callback URLs: `https://yourdomain.com/IndoSaga/callback`
- Allowed Logout URLs: `https://yourdomain.com/IndoSaga`
- Allowed Web Origins: `https://yourdomain.com/IndoSaga`

```env
VITE_AUTH0_DOMAIN="your_domain.auth0.com"
VITE_AUTH0_CLIENT_ID="your_client_id"
AUTH0_BASE_URL="https://yourdomain.com"
```

### Payment Configuration
```env
# For Razorpay
VITE_RAZORPAY_KEY_ID="rzp_live_your_key_id"
RAZORPAY_KEY_SECRET="your_secret"

# For Stripe (optional)
VITE_STRIPE_PUBLISHABLE_KEY="pk_live_your_key"
STRIPE_SECRET_KEY="sk_live_your_secret"
```

## Step 3: Database Setup
1. Create MySQL database in cPanel
2. Run the database migration:
```bash
npm install
npm run db:push
```

## Step 4: Build and Deploy
1. Install dependencies:
```bash
npm install
```

2. Build the application:
```bash
npm run build
```

3. Start the application:
```bash
npm start
```

## Step 5: Configure Node.js App in cPanel
1. Go to cPanel → Node.js Apps
2. Create new application:
   - Node.js version: Latest LTS
   - Application mode: Production
   - Application root: `/public_html` or `/public_html/IndoSaga`
   - Application URL: Your domain
   - Application startup file: `dist/index.js`

## Common Issues and Solutions

### 1. 404 Errors for API Routes
- Ensure the Node.js app is running
- Check that the base URL is correctly configured
- Verify the application is running on the correct port

### 2. Image Loading Issues
- Ensure images are in the correct directory structure
- Check file permissions (755 for directories, 644 for files)
- Verify the base path configuration

### 3. Authentication Issues
- Double-check Auth0 callback URLs
- Ensure environment variables are correctly set
- Check that the domain matches exactly

### 4. Payment Integration Issues
- Verify API keys are correct
- Check environment variable names match exactly
- Ensure payment webhook URLs are configured

## File Structure for cPanel
```
public_html/
├── IndoSaga/               # If using subdirectory
│   ├── client/
│   ├── server/
│   ├── public/
│   ├── dist/               # Built application
│   ├── .env                # Environment variables
│   ├── package.json
│   └── node_modules/
└── .htaccess               # Apache configuration (if needed)
```

## Security Notes
- Never commit `.env` files to version control
- Use strong passwords for database connections
- Enable SSL/HTTPS for your domain
- Regularly update dependencies

## Support
If you encounter issues:
1. Check cPanel error logs
2. Verify all environment variables
3. Ensure Node.js app is running
4. Check database connectivity