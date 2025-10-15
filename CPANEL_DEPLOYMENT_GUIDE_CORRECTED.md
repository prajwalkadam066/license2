# 🚀 cPanel Deployment Guide - License Management System (Corrected)

## 📋 **IMPORTANT: Read This First**

This guide provides a **simplified, working deployment** for cPanel hosting. The backend uses TypeScript with `tsx` which is **already included as a production dependency**.

---

## ✅ **Prerequisites**

- cPanel hosting with **Node.js 18+ support**
- MySQL database capability  
- FTP/File Manager access
- Your cPanel MySQL credentials

---

## 📦 **STEP 1: Build the Frontend**

### On Your Local Machine or Replit:

```bash
npm run build
```

This creates a `dist` folder with your production-ready React app.

---

## 🗄️ **STEP 2: Set Up MySQL Database in cPanel**

### 2.1 Create Database

1. cPanel → **MySQL® Databases**
2. Create database: `yourusername_lms_db`
3. Create user: `yourusername_lms_user` with strong password
4. Add user to database with **ALL PRIVILEGES**

### 2.2 Note Your Credentials

```
MYSQL_HOST=localhost
MYSQL_USER=yourusername_lms_user  
MYSQL_PASSWORD=your_password_here
MYSQL_DATABASE=yourusername_lms_db
```

### 2.3 Import Database Schema

1. cPanel → **phpMyAdmin**
2. Select your database
3. **Import** → Upload your `.sql` export file
   - Export from development: `mysqldump -u user -p database > export.sql`
   - Or manually create tables based on your schema

---

## 🌐 **STEP 3: Deploy Frontend to cPanel**

### 3.1 Upload React Build

1. cPanel → **File Manager**
2. Navigate to `public_html/`
3. Upload **ALL FILES** from inside your `dist/` folder
   - Upload `index.html`, `assets/` folder, etc. directly to `public_html/`
   - **NOT the dist folder itself**

Result:
```
public_html/
├── index.html
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── ...
└── .htaccess (create next)
```

### 3.2 Create .htaccess for React Router

Create file: `public_html/.htaccess`

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>

# Security Headers
<IfModule mod_headers.c>
  Header set X-Content-Type-Options "nosniff"
  Header set X-Frame-Options "SAMEORIGIN"
  Header set X-XSS-Protection "1; mode=block"
</IfModule>

# Enable Compression
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json
</IfModule>

# Browser Caching
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType text/css "access 1 month"
  ExpiresByType application/javascript "access 1 month"
  ExpiresByType image/* "access 1 year"
</IfModule>
```

---

## 🔧 **STEP 4: Deploy Backend to cPanel**

### 4.1 Prepare Backend Files

Create a deployment package with:
- `server/` folder (your TypeScript backend code)
- `app.js` (cPanel entry point - included in project)
- `package.json`
- `package-lock.json`  
- **DO NOT include** `node_modules/`

### 4.2 Upload Backend

1. cPanel → **File Manager**
2. Go to home directory: `/home/yourusername/`
3. Create folder: `lms_backend`
4. Upload your backend files there
5. Extract if zipped

Structure:
```
/home/yourusername/lms_backend/
├── server/
│   └── index.ts
├── app.js              ← cPanel entry point
├── package.json
├── package-lock.json
└── .env (create next)
```

### 4.3 Create .env File

In `/home/yourusername/lms_backend/`, create `.env`:

```env
# Database
MYSQL_HOST=localhost
MYSQL_USER=yourusername_lms_user
MYSQL_PASSWORD=your_actual_password_here
MYSQL_DATABASE=yourusername_lms_db

# Server
NODE_ENV=production
PORT=3000
FRONTEND_ORIGIN=https://yourdomain.com

# Optional
ADMIN_EMAIL=your@email.com
```

**Important:** 
- Replace `yourusername_` with YOUR actual cPanel username
- Use your actual database password
- Update FRONTEND_ORIGIN with your domain

---

## 🚀 **STEP 5: Configure Node.js App in cPanel**

### 5.1 Create Node.js Application

1. cPanel → **Setup Node.js App** (under Software)
2. Click **"Create Application"**
3. Fill in:

| Setting | Value |
|---------|-------|
| **Node.js version** | `18.x` or `20.x` (highest available) |
| **Application mode** | `Production` |
| **Application root** | `lms_backend` |
| **Application URL** | `yourdomain.com` (your actual domain) |
| **Application startup file** | `app.js` |
| **Passenger log file** | (leave default) |

**Note:** The `app.js` file is a JavaScript entry point that cPanel can run. It internally uses `tsx` to execute the TypeScript server (`server/index.ts`).

4. Click **"Create"**

### 5.2 Install Dependencies

1. In the Node.js app page, click **"Run NPM Install"**
2. Wait 2-5 minutes for completion
3. Should show **"Success"**

**If npm install fails (memory limit):**
```bash
# Use SSH
ssh yourusername@yourdomain.com -p 7822

# Go to app directory  
cd lms_backend

# Enter Node environment (copy command from cPanel Node.js page)
source /home/yourusername/nodevenv/lms_backend/18/bin/activate

# Install with production flag
npm install --production

# Exit
deactivate
```

### 5.3 Start Application

1. Click **"Start Application"** button
2. Status should show **"Running"** (green)
3. If errors, check logs in the app page

---

## 🔗 **STEP 6: Connect Frontend to Backend**

### Update API Base URL

cPanel's Passenger automatically exposes your Node app on your domain. The API will be accessible at:

```
https://yourdomain.com/api
```

Your app's `src/utils/api.ts` should already handle this automatically based on environment. Verify it looks like:

```javascript
export function getApiBaseUrl() {
  // In production, API is on same domain
  if (import.meta.env.PROD) {
    return '/api';
  }
  // Development
  return 'http://localhost:8000/api';
}
```

**No port number needed** - cPanel's Passenger handles routing automatically!

---

## 🧪 **STEP 7: Test Your Deployment**

### 7.1 Test Frontend
```
https://yourdomain.com
```
- Should show login page
- No errors in browser console (F12)

### 7.2 Test Backend API
```
https://yourdomain.com/api
```
- Should return: `{"status":"OK","message":"API is running",...}`

### 7.3 Test Full App
1. Log in with credentials
2. Check dashboard loads
3. Try creating a license
4. Verify vendor column shows

---

## 🛠️ **Troubleshooting**

### Issue: Blank Page or 404
**Fix:**
- Verify `.htaccess` exists in `public_html/`
- Check browser console (F12) for errors
- Clear browser cache (Ctrl + Shift + R)

### Issue: API Not Responding
**Fix:**
- cPanel → Setup Node.js App
- Check app status is "Running"
- Click "Restart" button
- View logs for errors

### Issue: Database Connection Error
**Fix:**
- Verify credentials in `.env`
- Check user has ALL PRIVILEGES in cPanel MySQL
- Try `127.0.0.1` instead of `localhost` for MYSQL_HOST

### Issue: npm install Fails
**Fix:**
- Use SSH method (see Step 5.2)
- Or contact hosting support to increase memory limits

### Issue: TypeScript Errors / App Won't Start
**Fix:**
The app uses `tsx` (installed as dependency) to run TypeScript directly via `npm start`.

cPanel needs to run `npm start` not just the file directly. Verify in cPanel:
- Application uses `npm start` command
- Not trying to run `server/index.ts` directly

**Via SSH (if needed):**
```bash
cd ~/lms_backend
source ~/nodevenv/lms_backend/18/bin/activate
npm start
```

This runs `tsx server/index.ts` which handles TypeScript automatically.

---

## 📝 **Deployment Checklist**

- [ ] Frontend built (`npm run build`)
- [ ] MySQL database created
- [ ] Database user created with ALL PRIVILEGES  
- [ ] Database schema imported
- [ ] Frontend files uploaded to `public_html/`
- [ ] `.htaccess` created for React Router
- [ ] Backend files uploaded to `lms_backend/`
- [ ] `.env` file created with correct credentials
- [ ] Node.js app created in cPanel
- [ ] npm packages installed
- [ ] App started successfully
- [ ] Frontend loads without errors
- [ ] API responds correctly
- [ ] Login works
- [ ] Database operations work

---

## 🔐 **Post-Deployment Security**

1. **Enable SSL:**
   - cPanel → SSL/TLS Status
   - Enable AutoSSL (free Let's Encrypt)

2. **Set Up Backups:**
   - cPanel → Backup Wizard
   - Schedule automatic MySQL backups

3. **Monitor Logs:**
   - Check error logs regularly
   - cPanel → Errors section

---

## 📂 **Important Files Reference**

### Frontend Files (in public_html/)
```
public_html/
├── .htaccess        ← React Router config
├── index.html       ← Main HTML file
└── assets/          ← Built JS/CSS files
```

### Backend Files (in lms_backend/)
```
lms_backend/
├── server/          ← TypeScript source
│   └── index.ts
├── package.json     ← Dependencies
├── .env             ← Environment variables (IMPORTANT!)
└── node_modules/    ← Installed packages
```

### Database
- Name: `yourusername_lms_db`
- Access: phpMyAdmin in cPanel

---

## 🎉 **Success!**

Your License Management System is now deployed:

- **Website:** `https://yourdomain.com`
- **API:** `https://yourdomain.com/api`
- **Database:** Managed in cPanel MySQL

Access your site and verify all functionality works correctly.

---

## ❓ **Need Help?**

**Check Logs:**
- Node.js App page → View logs
- cPanel → Errors section
- Browser Console (F12)

**Common Commands (SSH):**
```bash
# Check if app is running
ps aux | grep node

# View environment
cd ~/lms_backend
cat .env

# Restart manually
cd ~/lms_backend
source ~/nodevenv/lms_backend/18/bin/activate
npm start
```

**Contact Support:**
Provide this deployment guide and error logs to your hosting support for faster resolution.

---

**Deployment Complete!** 🚀
