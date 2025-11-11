# Quick Start Guide - How to See the Webpage

## Option 1: Using Docker (Easiest - Recommended)

### Step 1: Start Everything with Docker Compose
```bash
docker-compose up -d
```

This will start:
- PostgreSQL database
- Backend API (Spring Boot)
- Frontend (React)

### Step 2: Wait for Services to Start
Wait about 30-60 seconds for all services to initialize.

### Step 3: Open Your Browser
Navigate to: **http://localhost:5173**

You should see the login page!

### Step 4: Create an Account
Click "Register" and create a new account, then login.

---

## Option 2: Manual Setup (If Docker doesn't work)

### Prerequisites Check
Make sure you have:
- ✅ Java 21 installed (`java -version`)
- ✅ Node.js 20+ installed (`node -v`)
- ✅ PostgreSQL 16+ installed and running

### Step 1: Set Up Database

1. Create PostgreSQL database:
```sql
CREATE DATABASE metalsdb;
CREATE USER metal_user WITH PASSWORD 'metal_pass';
GRANT ALL PRIVILEGES ON DATABASE metalsdb TO metal_user;
```

Or use psql:
```bash
psql -U postgres
CREATE DATABASE metalsdb;
CREATE USER metal_user WITH PASSWORD 'metal_pass';
GRANT ALL PRIVILEGES ON DATABASE metalsdb TO metal_user;
\q
```

### Step 2: Start Backend

Open a terminal/command prompt:

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

Wait for: `Started MetalsAppApplication` message

Backend will be at: **http://localhost:8080**

### Step 3: Start Frontend

Open a NEW terminal/command prompt:

```bash
cd frontend
npm install
npm run dev
```

Wait for: `Local: http://localhost:5173` message

### Step 4: Open Browser

Navigate to: **http://localhost:5173**

You should see the login page!

---

## Troubleshooting

### Backend won't start?
- Check if PostgreSQL is running
- Check if port 8080 is available
- Check database credentials in `backend/src/main/resources/application.yml`

### Frontend won't start?
- Make sure you ran `npm install` first
- Check if port 5173 is available
- Make sure backend is running on port 8080

### Can't connect to backend?
- Check backend is running: http://localhost:8080/actuator/health
- Check browser console for errors (F12)
- Make sure CORS is configured correctly

### Database connection errors?
- Verify PostgreSQL is running: `psql -U postgres -l`
- Check database exists: `psql -U postgres -c "\l" | grep metalsdb`
- Verify credentials match in application.yml

---

## First Time Login

1. Click "Register" button
2. Fill in your details:
   - Email
   - Phone number (with country code, e.g., +91)
   - Password
   - First Name
   - Last Name
3. Click "Register"
4. You'll be automatically logged in and redirected to the Marketplace

---

## What You'll See

- **Marketplace**: View all available metals with live prices
- **Portfolio**: See your holdings and returns (empty initially)
- **Buy/Sell**: Click Buy or Sell on any metal card
- **Language**: Switch between English (EN) and Tamil (TA) in the navbar

---

## API Documentation

Once backend is running, view API docs at:
**http://localhost:8080/swagger-ui.html**

