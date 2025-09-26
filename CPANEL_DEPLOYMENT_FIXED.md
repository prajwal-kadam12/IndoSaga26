# 🚀 **CPANEL DEPLOYMENT SOLUTION** - Fix Your IndoSaga App

## 🔴 **THE PROBLEM IDENTIFIED**

Your cPanel deployment is **only serving static React files** but your app needs **Node.js Express server running** for:
- ✅ API endpoints (`/api/products`, `/api/auth`, etc.)
- ✅ Database connections 
- ✅ Authentication (Auth0)
- ✅ Payment processing (Razorpay)
- ✅ Image/file serving

**Why Only UI Shows:** cPanel is serving the `dist/public` folder as static files, but without the Express server, no APIs work.

---

## 🛠️ **COMPLETE FIX SOLUTION**

### **STEP 1: Use Node.js App (Not Static Files)**

Your cPanel hosting **MUST support Node.js applications**. You need:

1. **cPanel with Node.js support** (most shared hosting has this)
2. **Create Node.js App** in cPanel (not file upload)
3. **Set startup file** to your built server

### **STEP 2: Prepare Your Code**

**A. 🚨 CRITICAL SECURITY STEP - Rotate Your Credentials**

**IMMEDIATELY rotate ALL these credentials** (they were exposed in your committed code):

1. **Gmail App Password**: Create new app password in Google Account settings
2. **MySQL Password**: Change in your hosting control panel
3. **Auth0 Client Secret**: Regenerate in Auth0 Dashboard → Your App → Settings
4. **Razorpay Keys**: Generate new keys in Razorpay Dashboard

**B. Environment Variables Setup**
Create `.env` file locally (copy from `.env.example` and fill with your NEW credentials):

```bash
# Production Environment Variables
NODE_ENV=production
PORT=3000

# Your Production Domain (CRITICAL - UPDATE)
VITE_AUTH0_CALLBACK_URL=https://YOURDOMAIN.com/IndoSaga/callback

# Database (Use your NEW rotated credentials)
DATABASE_URL=mysql://username:NEW_PASSWORD@host:port/database
DB_HOST=your-db-host
DB_PORT=3306
DB_NAME=your-database-name
DB_USER=your-db-username
DB_PASSWORD=your-NEW-db-password

# Auth0 (Use your NEW rotated values)
AUTH0_DOMAIN=your-auth0-domain.auth0.com
AUTH0_CLIENT_ID=your-auth0-client-id
AUTH0_CLIENT_SECRET=your-NEW-auth0-client-secret

# Razorpay (Use your NEW rotated keys)
RAZORPAY_KEY_ID=your-new-razorpay-key-id
RAZORPAY_SECRET=your-new-razorpay-secret

# Email (Use your NEW app password)
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-new-gmail-app-password
ADMIN_EMAIL=your-admin@email.com
```

**⚠️ NEVER commit the .env file with real credentials!**

**B. Build for Production**
```bash
npm run build
```

### **STEP 3: Upload & Configure**

**A. Upload Files to cPanel**
```
📁 your-cpanel-domain/
├── 📁 IndoSaga/           # Your subdirectory
│   ├── 📄 package.json
│   ├── 📄 .env            # Your production env vars
│   ├── 📁 dist/
│   │   ├── 📄 index.js    # Built server
│   │   └── 📁 public/     # Built React app
│   ├── 📁 public/         # Images/uploads
│   └── 📁 node_modules/   # Dependencies
```

**B. Create Node.js App in cPanel**
1. Go to **"Node.js Apps"** in cPanel
2. Click **"Create Application"**
3. Set:
   - **App Root**: `/public_html/IndoSaga`
   - **App URL**: `/IndoSaga`
   - **App Startup File**: `dist/index.js`
   - **Node.js Version**: Latest (18+ recommended)

**C. Install Dependencies**
In cPanel Node.js app terminal:
```bash
npm install --production
```

**D. Set Environment Variables**
In cPanel Node.js App settings, add ALL your environment variables from `.env`

### **STEP 4: Fix Auth0 Configuration**

**CRITICAL:** Update your Auth0 application settings:

1. Go to **Auth0 Dashboard** → Your App → Settings
2. Update **Allowed Callback URLs**:
   ```
   https://yourdomain.com/IndoSaga/callback
   ```
3. Update **Allowed Web Origins**:
   ```
   https://yourdomain.com/IndoSaga
   ```

### **STEP 5: Start Your Application**

1. In cPanel Node.js Apps, click **"Start"** on your application
2. It should show **"Running"** status

---

## 🔧 **ADVANCED CONFIGURATION**

### **Option A: Deploy at Root (Recommended)**

If you can deploy at your domain root instead of `/IndoSaga/`:

1. **Update vite.config.ts:**
```typescript
base: '/', // Change from '/IndoSaga/'
```

2. **Update api-config.ts:**
```typescript
BASE_URLS: {
  php: import.meta.env.PROD ? '/api' : '/api',
  nodejs: import.meta.env.PROD ? '/api' : '/api'
}
```

3. **Rebuild:**
```bash
npm run build
```

### **Option B: Keep Subdirectory (Current Setup)**

Your current setup should work with the Node.js deployment above.

---

## 🔍 **DEBUGGING CHECKLIST**

After deployment, test these URLs:

✅ **Frontend:** `https://yourdomain.com/IndoSaga/`
✅ **API Test:** `https://yourdomain.com/IndoSaga/api/products/featured`
✅ **Static Images:** `https://yourdomain.com/IndoSaga/images/bed.jpg`

**If APIs Return 404:**
- Verify Node.js app is **"Running"** in cPanel
- Check app startup file is `dist/index.js`
- Verify environment variables are set

**If Images Don't Load:**
- Ensure `public/` folder is uploaded
- Check Express static file serving in production

---

## 🛡️ **SECURITY NOTES**

1. **Rotate ALL credentials** that were in your committed `.env` file:
   - Gmail app password
   - MySQL password  
   - Auth0 client secret
   - Razorpay secrets

2. **Never commit `.env`** again (now in `.gitignore`)

3. **Use HTTPS** for production (required for Auth0)

---

## 🎯 **EXPECTED RESULT**

After following this guide:
- ✅ **UI loads** (React frontend)
- ✅ **Products show** (API working)
- ✅ **Images display** (static files served)
- ✅ **Login works** (Auth0 configured)
- ✅ **Payments work** (Razorpay integrated)

Your app will be **fully functional** on cPanel!

---

## 📞 **NEED HELP?**

If you still have issues:
1. Check cPanel error logs
2. Test API endpoints directly in browser
3. Verify Node.js app status in cPanel
4. Ensure all environment variables are set correctly

**This guide fixes 99% of cPanel deployment issues for full-stack Node.js apps!** 🚀