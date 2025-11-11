# 🚀 How to See the Webpage - Step by Step

## ⚡ Quick Start (Easiest Method)

### Method 1: Using Docker (Recommended)

1. **Open PowerShell or Command Prompt in the project root**

2. **Start all services:**
   ```powershell
   docker-compose up -d
   ```

3. **Wait 30-60 seconds** for services to start

4. **Open your browser and go to:**
   ```
   http://localhost:5173
   ```

5. **You should see the login page!** Click "Register" to create an account.

---

## 📋 Manual Setup (If Docker doesn't work)

### Step 1: Check Prerequisites

Open PowerShell and check:

```powershell
# Check Java
java -version

# Check Node.js
node -v

# Check if PostgreSQL is installed (optional if using Docker)
psql --version
```

### Step 2: Set Up Database

**Option A: Using Docker for just the database**
```powershell
docker run -d --name metals-postgres -e POSTGRES_DB=metalsdb -e POSTGRES_USER=metal_user -e POSTGRES_PASSWORD=metal_pass -p 5432:5432 postgres:16-alpine
```

**Option B: Using local PostgreSQL**
1. Open pgAdmin or psql
2. Create database:
   ```sql
   CREATE DATABASE metalsdb;
   CREATE USER metal_user WITH PASSWORD 'metal_pass';
   GRANT ALL PRIVILEGES ON DATABASE metalsdb TO metal_user;
   ```

### Step 3: Start Backend

**Open PowerShell Terminal 1:**

```powershell
cd backend
mvn clean install
mvn spring-boot:run
```

**Wait for this message:** `Started MetalsAppApplication`

✅ Backend is running at: http://localhost:8080

### Step 4: Start Frontend

**Open PowerShell Terminal 2 (NEW WINDOW):**

```powershell
cd frontend
npm install
npm run dev
```

**Wait for this message:** `Local: http://localhost:5173`

### Step 5: Open Browser

Go to: **http://localhost:5173**

🎉 You should see the login page!

---

## 🔐 First Time Setup

1. **Click "Register"** on the login page
2. **Fill in your details:**
   - Email: your@email.com
   - Phone: +91XXXXXXXXXX (include country code)
   - Password: (choose a password)
   - First Name: Your Name
   - Last Name: Your Last Name
3. **Click "Register"**
4. You'll be automatically logged in!

---

## 🎨 What You Can Do

- **Marketplace**: Browse all metals with live prices
- **Portfolio**: View your holdings (empty initially)
- **Buy/Sell**: Click Buy or Sell buttons on metal cards
- **Language**: Switch between English (EN) and Tamil (TA)

---

## 🐛 Troubleshooting

### "Cannot connect to backend"
- Make sure backend is running (check Terminal 1)
- Visit http://localhost:8080/actuator/health - should show `{"status":"UP"}`

### "Database connection failed"
- Check PostgreSQL is running
- Verify database `metalsdb` exists
- Check credentials in `backend/src/main/resources/application.yml`

### "npm install fails"
- Make sure Node.js 20+ is installed
- Try: `npm cache clean --force` then `npm install` again

### "Port already in use"
- Backend (8080): Close other Java applications
- Frontend (5173): Close other Node.js applications
- Or change ports in config files

### "Frontend shows blank page"
- Open browser console (F12)
- Check for errors
- Make sure backend is running first

---

## 📱 Access Points

- **Frontend (Web App)**: http://localhost:5173
- **Backend API**: http://localhost:8080
- **API Documentation**: http://localhost:8080/swagger-ui.html
- **Health Check**: http://localhost:8080/actuator/health

---

## ✅ Success Checklist

- [ ] Backend is running (Terminal 1 shows "Started")
- [ ] Frontend is running (Terminal 2 shows "Local: http://localhost:5173")
- [ ] Browser opens http://localhost:5173
- [ ] Login page appears
- [ ] Can register a new account
- [ ] Can see marketplace after login

---

**Need help?** Check the browser console (F12) for error messages!

