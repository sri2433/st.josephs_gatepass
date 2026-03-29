# Gate Pass System Walkthrough

I have successfully developed the Gate Pass System for your college project. The system is built with a **Node.js/Express/Mongoose** backend and a **Next.js** frontend, maintaining the premium design from your original HTML samples.

## Key Features Implemented

### 1. Unified Authentication
- **Regular Users**: `http://localhost:3000`
- **Admin**: `http://localhost:3000/admin` (User: `admin`, Pass: `admin123`)

Please ensure the backend is running on **Port 5001** (configured in [.env](file:///c:/Amal/nextjs%20projects/permition/backend/.env)).
- **Student/Staff**: OTP-based login via email.

### 2. Role-Based Dashboards
- **Student/Staff**: Apply for gate passes, view current status, and manage (edit/delete) pending requests.
- **HOD & Principal**: Dedicated approval queues with the ability to approve or reject passes.
- **Gate Security**: Verification portal to search for approved passes and mark them as used.
- **Super Admin**: Full control over HOD/Principal/Security profiles, user management, and SMTP configuration.

### 3. Management & Stats
- **Admin Panel**: Visual statistics for total, used, pending, and rejected passes.
- **Dynamic SMTP**: Configure your own email provider (Gmail, etc.) directly from the Admin Panel.

## Project Structure

```text
/backend
  /models       - Mongoose schemas (User, GatePass, SMTPConfig)
  /controllers  - Business logic for Auth, GatePass, and Admin
  /routes       - API endpoints for all roles
  index.js      - Entry point
  seed.js       - Script to create initial admin and test users

/frontend
  /src/app      - Next.js pages and layouts
  /src/components - Reusable dashboard components
  /src/utils    - API utility for backend communication
  globals.css   - Custom CSS matching your design
```

## How to Run

### Backend
1. Navigate to `/backend`.
2. Run `npm install`.
3. Ensure MongoDB is running on `mongodb://localhost:27017/gatepass`.
4. Run `node seed.js` to create the initial admin (`admin` / `admin123`).
5. Run `npm run dev` to start the backend with auto-reload, or `npm start` for normal start.

### Frontend
1. Navigate to `/frontend`.
2. Run `npm install`.
3. Run `npm run dev`.
4. Open `http://localhost:3000` in your browser.

## Credentials for Testing (Created by seed.js)
- **Admin**: `admin` / `admin123`
- **HOD**: `hod1` / `password123`
- **Principal**: `principal1` / `password123`
- **Security**: `security1` / `password123`
- **Students/Staff**: Register via the login page to receive a mock OTP (logged in the backend terminal).

---
> [!TIP]
> This project uses simple, student-level code that is easy to explain for your college viva. Each component is modular and well-commented.
