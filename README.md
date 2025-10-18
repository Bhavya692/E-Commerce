# Full E-Commerce Starter (Django + React)

This is a full starter project (backend + frontend) implementing:
- Django REST API (Products, Cart, Orders, Auth with JWT)
- React frontend (Products, Product detail, Cart, Checkout, Orders, Login/Register)

## Quick setup (Backend)
1. Create & activate a virtualenv:
   ```bash
   python -m venv venv
   # mac/linux
   source venv/bin/activate
   # windows (powershell)
   venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```bash
   pip install -r backend/requirements.txt
   ```
3. Run migrations & create superuser:
   ```bash
   cd backend
   python manage.py makemigrations
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```
4. Open admin at http://127.0.0.1:8000/admin and add products.

## Quick setup (Frontend)
1. In a new terminal:
   ```bash
   cd frontend
   npm install
   npm start
   ```
2. Open http://localhost:3000

## Push to GitHub
I cannot push the code to GitHub for you. To push to any GitHub account:
```bash
git init
git add .
git commit -m "Initial commit - full ecommerce starter"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
git push -u origin main
```
