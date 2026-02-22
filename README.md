# E-Commerce Laravel + React Project

A full-stack **E-Commerce Web Application** built with **Laravel (PHP)** backend and **React** frontend.

## Download & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Diphiya/E_Commerce_Laravel_react-_Project.git
cd E_Commerce_Laravel_react-_Project
```

---

## Backend — Laravel

### Requirements
- PHP >= 8.0
- Composer
- MySQL or any SQL database

### 1. Install Dependencies
```bash
cd backend
composer install
```

### 2. Create .env File
```bash
cp .env.example .env
```
Update the database & mail credentials in `.env`.

### 3. Generate App Key
```bash
php artisan key:generate
```

### 4. Run Migrations & Seed
```bash
php artisan migrate --seed
```

### 5. Start Server
```bash
php artisan serve
```
You should see:
```
Laravel development server started: http://127.0.0.1:8000
```

---

## Frontend — React

### Requirements
- Node.js
- npm / yarn

### 1. Install Dependencies
```bash
cd frontend
npm install
```

### 2. Start Frontend
```bash
npm start
```
The app will open in your browser at:
```
http://localhost:3000
```

---

## Features

✔ User Registration & Login  
✔ Product Listing & Detail Page  
✔ Cart Functionality  
✔ Admin Dashboard  
✔ Order Management  
✔ API Authentication (Sanctum / JWT)

---

## API Endpoints

**Base URL:**
```
http://127.0.0.1:8000/api
```

Examples:
| Endpoint | Description |
|----------|-------------|
| `/products` | Get all products |
| `/auth/login` | User login |
| `/cart` | Get user cart |

*(Add full list when done)*

---

## Testing

### Laravel
```bash
php artisan test
```

### React
```bash
npm test
```

---

## Environment Variables

### Laravel `.env`
```
APP_NAME=ECommerce
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_db
DB_USERNAME=your_user
DB_PASSWORD=your_pass
```

### React `.env`
```
REACT_APP_API_URL=http://127.0.0.1:8000/api
```

---

## Deployment

### Backend
Deploy Laravel to:
✔ DigitalOcean  
✔ AWS EC2  
✔ Shared Hosting with Apache / Nginx

### Frontend
Deploy React to:
✔ Vercel  
✔ Netlify  
✔ GitHub Pages  

---

