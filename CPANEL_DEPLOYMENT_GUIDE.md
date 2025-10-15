# 🚀 cPanel Deployment Guide - License Management System

## 📋 Complete Step-by-Step Deployment Instructions

---

## ✅ **Prerequisites Checklist**

Before starting, ensure you have:

- [ ] cPanel hosting account with **Node.js Selector/Setup Node.js App** feature
- [ ] MySQL database support in cPanel
- [ ] FTP/SFTP access or File Manager access
- [ ] SSH access (optional but recommended)
- [ ] Your MySQL credentials from cPanel
- [ ] Domain or subdomain configured

---

## 📦 **PART 1: Prepare Your Project for Deployment**

### Step 1: Build the React Frontend

```bash
# On your local machine or in Replit Shell
npm run build
```

This creates an optimized `dist` folder with your production-ready React app.

### Step 2: Prepare Backend Files

Create a deployment package:

1. **DO NOT include `node_modules/`** folder (too large)
2. **Include all these files/folders:**
   - `server/` folder (your backend code)
   - `package.json`
   - `package-lock.json`
   - `.env.example` (rename to `.env` after upload)

3. **Create a .zip file** containing:
   ```
   ├── server/
   ├── package.json
   ├── package-lock.json
   └── .env.example
   ```

---

## 🗄️ **PART 2: Set Up MySQL Database**

### Step 1: Create Database in cPanel

1. Log into **cPanel**
2. Go to **"MySQL® Databases"**
3. Under **"Create New Database"**:
   - Database Name: `lms_production` (or any name)
   - Click **"Create Database"**

### Step 2: Create Database User

1. Scroll to **"MySQL Users"** section
2. **Create New User:**
   - Username: `lms_user`
   - Password: Create a strong password
   - Click **"Create User"**

### Step 3: Add User to Database

1. Scroll to **"Add User To Database"**
2. Select:
   - User: `lms_user`
   - Database: `lms_production`
3. Click **"Add"**
4. On privileges page, select **"ALL PRIVILEGES"**
5. Click **"Make Changes"**

### Step 4: Import Database Tables

1. Go to **"phpMyAdmin"** in cPanel
2. Select your database (`lms_production`)
3. Click **"Import"** tab
4. Upload your `.sql` file OR create tables manually using the schema below

**Required Tables Schema:**
```sql
-- You'll need to create these tables based on your current database structure
-- Export from your development MySQL database and import here
```

### Step 5: Note Your Database Credentials

Write down these details (you'll need them later):

```
DB_HOST: localhost
DB_USER: yourusername_lms_user
DB_PASSWORD: [the password you created]
DB_NAME: yourusername_lms_production
DB_PORT: 3306
```

---

## 🌐 **PART 3: Deploy React Frontend**

### Step 1: Upload Frontend Build Files

1. Go to cPanel **"File Manager"**
2. Navigate to `public_html/` (or your domain folder)
3. Upload the contents of the `dist` folder:
   - Upload **ALL files from inside `dist/`** directly to `public_html/`
   - NOT the `dist` folder itself, just its contents

Your structure should look like:
```
public_html/
├── index.html
├── assets/
│   ├── index-[hash].js
│   └── index-[hash].css
└── .htaccess (create next)
```

### Step 2: Create .htaccess for React Router

1. In `public_html/`, create a new file named `.htaccess`
2. Add this content:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /lms/
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_URI} !^/api/
  RewriteRule . /lms/index.html [L]
</IfModule>

# Security Headers
<IfModule mod_headers.c>
  Header set X-Content-Type-Options "nosniff"
  Header set X-Frame-Options "SAMEORIGIN"
  Header set X-XSS-Protection "1; mode=block"
</IfModule>

# Caching for static assets
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access 1 year"
  ExpiresByType image/jpeg "access 1 year"
  ExpiresByType image/gif "access 1 year"
  ExpiresByType image/png "access 1 year"
  ExpiresByType text/css "access 1 month"
  ExpiresByType application/javascript "access 1 month"
  ExpiresByType text/javascript "access 1 month"
</IfModule>
```

---

## 🔧 **PART 4: Deploy Node.js Backend**

### Step 1: Create Backend Directory

1. In cPanel **File Manager**
2. Go to **home directory** (`/home/yourusername/`)
3. Create a new folder: `lms_backend`
4. Upload your backend .zip file here
5. Extract the .zip file

Your structure should be:
```
/home/yourusername/lms_backend/
├── server/
│   └── index.ts
├── package.json
├── package-lock.json
└── .env
```

### Step 2: Configure Environment Variables

1. Open `.env` file in `lms_backend/`
2. Update with your cPanel database credentials:

```env
# Database Configuration
MYSQL_HOST=localhost
MYSQL_USER=yourusername_lms_user
MYSQL_PASSWORD=your_strong_password_here
MYSQL_DATABASE=yourusername_lms_production

# Server Configuration
PORT=49152
NODE_ENV=production
FRONTEND_ORIGIN=https://yourdomain.com

# Optional: Email Configuration
ADMIN_EMAIL=your@email.com
```

**Important Notes:**
- Replace `yourusername_` with your actual cPanel username
- Use port between 49152-65535 (cPanel requirement)
- Update `FRONTEND_ORIGIN` with your actual domain

### Step 3: Set Up Node.js Application in cPanel

1. Go to **"Setup Node.js App"** in cPanel (under Software section)
2. Click **"Create Application"**
3. Configure:

| Field | Value |
|-------|-------|
| **Node.js version** | Select `18.x` or `20.x` |
| **Application mode** | `Production` |
| **Application root** | `lms_backend` |
| **Application URL** | Your domain (e.g., `yourdomain.com`) |
| **Application startup file** | `server/index.ts` |
| **Passenger log file** | Leave default |

4. Click **"Create"**

### Step 4: Install Dependencies

1. In the Node.js App configuration page
2. Click **"Run NPM Install"** button
3. Wait for completion (may take 2-5 minutes)
4. You should see "Success" message

**If NPM Install fails:**
- Use SSH method (see Troubleshooting section)

### Step 5: Add Environment Variables (Alternative Method)

If you prefer using cPanel interface instead of .env:

1. In Node.js App config, find **"Environment variables"** section
2. Add each variable:
   - Name: `MYSQL_HOST`, Value: `localhost`
   - Name: `MYSQL_USER`, Value: `yourusername_lms_user`
   - Name: `MYSQL_PASSWORD`, Value: `your_password`
   - Name: `MYSQL_DATABASE`, Value: `yourusername_lms_production`
   - Name: `PORT`, Value: `49152`
   - Name: `NODE_ENV`, Value: `production`

### Step 6: Start the Application

1. Click **"Start Application"** or **"Restart"** button
2. Application should show status: **"Running"**
3. Check for any errors in the logs

---

## 🔗 **PART 5: Connect Frontend to Backend**

### Update API Configuration

Your app uses environment-based API URLs. Update these files before building:

1. **Check `src/utils/api.ts`** - It should detect production automatically
2. The backend URL will be: `https://yourdomain.com:49152/api`

OR use proxy in `.htaccess` to avoid port in URL:

**Add to public_html/.htaccess:**
```apache
# Proxy API requests to Node.js backend
RewriteRule ^api/(.*)$ http://localhost:49152/api/$1 [P,L]
```

Now your frontend can call `/api/licenses` and it will route to Node.js!

---

## 🧪 **PART 6: Testing Your Deployment**

### Step 1: Test Frontend

1. Open browser: `https://yourdomain.com/lms`
2. You should see the login page
3. Check browser console (F12) for errors

### Step 2: Test Backend API

1. Open: `https://yourdomain.com:49152/api` or `https://yourdomain.com/api`
2. Should return: `{"status":"OK","message":"API is running"}`

### Step 3: Test Database Connection

1. Try logging in with existing credentials
2. Check if data loads on dashboard
3. Try creating a new license

---

## 🛠️ **Troubleshooting Common Issues**

### Issue 1: "Cannot GET /" Error
**Solution:**
- Check Application Startup File is correct: `server/index.ts`
- Verify Node.js app is running in cPanel
- Check application logs for errors

### Issue 2: Database Connection Failed
**Solution:**
- Verify database credentials in `.env`
- Check database user has ALL PRIVILEGES
- Confirm database exists in phpMyAdmin
- Try `localhost` or `127.0.0.1` for DB_HOST

### Issue 3: npm install Fails
**Solution via SSH:**
```bash
# SSH into your server
ssh yourusername@yourdomain.com -p 7822

# Navigate to app directory
cd lms_backend

# Activate Node.js environment (copy command from cPanel Node.js app page)
source /home/yourusername/nodevenv/lms_backend/18/bin/activate

# Install packages
npm install --production

# Exit
deactivate
```

### Issue 4: Frontend Shows Blank Page
**Solution:**
- Check browser console for errors
- Verify `.htaccess` file exists and is correct
- Clear browser cache (Ctrl + Shift + R)
- Check if `index.html` exists in `public_html/`

### Issue 5: CORS Errors
**Solution:**
The backend already has CORS configured, but ensure:
- `FRONTEND_ORIGIN` in `.env` matches your domain
- Or set to `true` for development (not recommended for production)

### Issue 6: Port Already in Use
**Solution:**
- Try different port (49152-65535)
- Update PORT in `.env`
- Restart Node.js app in cPanel

---

## 📝 **Quick Deployment Checklist**

### Pre-Deployment
- [ ] Run `npm run build` locally
- [ ] Export database schema (.sql file)
- [ ] Create deployment .zip with backend files
- [ ] Note all MySQL credentials

### Database Setup
- [ ] Create MySQL database in cPanel
- [ ] Create MySQL user
- [ ] Add user to database with ALL PRIVILEGES
- [ ] Import database schema

### Frontend Deployment
- [ ] Upload `dist/` contents to `public_html/`
- [ ] Create `.htaccess` for React Router
- [ ] Test frontend loads

### Backend Deployment
- [ ] Create `lms_backend` folder
- [ ] Upload and extract backend files
- [ ] Update `.env` with database credentials
- [ ] Create Node.js app in cPanel
- [ ] Run npm install
- [ ] Add environment variables
- [ ] Start application

### Testing
- [ ] Frontend loads without errors
- [ ] API endpoint responds
- [ ] Database connection works
- [ ] Login functionality works
- [ ] CRUD operations work

### Post-Deployment
- [ ] Enable SSL certificate (Let's Encrypt in cPanel)
- [ ] Set up automatic backups
- [ ] Monitor error logs
- [ ] Document any custom configurations

---

## 🔐 **Security Best Practices**

1. **Enable SSL Certificate:**
   - cPanel → SSL/TLS Status
   - Enable "AutoSSL" for free Let's Encrypt certificate

2. **Secure Environment Variables:**
   - Never commit `.env` to Git
   - Use strong database passwords
   - Rotate secrets regularly

3. **Database Security:**
   - Use limited privileges for production user
   - Regular backups via cPanel

4. **Update Packages:**
   ```bash
   npm audit fix
   ```

---

## 📞 **Getting Help**

### Check Logs
1. **Node.js App Logs:**
   - cPanel → Setup Node.js App → View logs
   - Or check `/home/yourusername/lms_backend/logs/`

2. **Error Logs:**
   - cPanel → Errors (shows last 300 errors)

3. **Browser Console:**
   - Press F12 → Console tab

### Common Commands (via SSH)
```bash
# Check Node.js version
node -v

# Check if app is running
ps aux | grep node

# Restart app manually
npm start

# View environment
env | grep MYSQL
```

---

## 🎉 **Deployment Complete!**

Your License Management System should now be live at:
- **Frontend:** `https://yourdomain.com/lms`
- **Backend API:** `https://yourdomain.com/api`

Access the application, log in, and verify all functionality works correctly.

---

## 📂 **Files You Created/Modified**

1. `/home/yourusername/public_html/.htaccess`
2. `/home/yourusername/public_html/index.html` (and assets)
3. `/home/yourusername/lms_backend/.env`
4. `/home/yourusername/lms_backend/server/index.ts`
5. MySQL database: `yourusername_lms_production`

---

**Need additional help?** Check your hosting provider's documentation or contact their support team with this deployment guide.
