🪩 README.md
# 🌸 EventNest

EventNest is a modern event-booking and management platform built with **Next.js (frontend)** and **Django REST Framework (backend)**.  
It allows users to register, create profiles, upload profile pictures, browse or book events, and manage their reservations — all in a clean, responsive, and secure interface.

---

## 🚀 Features

### 🧑‍💻 User Features
- Secure **JWT authentication** (Sign up, Login, Logout)
- **Editable profile** (full name, phone, location, bio)
- **Profile picture upload** with live preview
- **Responsive dashboard UI** for managing user data
- **Real-time notifications** and updates (Socket.io ready)
- **Cross-platform CORS support** for Next.js frontend

### 🛠️ Admin Features (Future Upgrade)
- Admin dashboard for managing users and events
- Ban/Unban users
- Send notifications to users
- View platform statistics and bookings in real-time

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | Next.js 14, React, Tailwind CSS, Lucide Icons |
| Backend | Django 5, Django REST Framework, Simple JWT |
| Database | SQLite (default) → PostgreSQL (optional) |
| Auth | JWT (access + refresh tokens) |
| Styling | Tailwind CSS + Shadcn/UI components |
| Others | CORS Headers, Axios / Fetch API |

---

## ⚙️ Local Setup Guide

Follow these steps to run the project locally on your machine:

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Daveside9/EventNest.git
cd EventNest

2️⃣ Backend Setup (Django)
cd eventnest_backend
python -m venv venv
venv\Scripts\activate       # on Windows
# or: source venv/bin/activate  # on macOS/Linux

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver


Your Django API will start at http://127.0.0.1:8000/

✅ Endpoints:

/api/auth/register/

/api/auth/login/

/api/profile/

/api/upload-profile-picture/

3️⃣ Frontend Setup (Next.js)
cd ../eventnest_frontend
npm install
npm run dev


Your Next.js app will run at http://localhost:3000

🔑 Environment Variables
🐍 Django .env (optional)
SECRET_KEY=your_django_secret_key
DEBUG=True
ALLOWED_HOSTS=*

⚛️ Next.js .env.local
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000

🧠 Folder Structure
EventNest/
│
├── eventnest_backend/
│   ├── users/                  # Authentication (login, register, JWT)
│   ├── profiles/               # User profiles and uploads
│   ├── eventnest_backend/      # Django project settings
│   ├── db.sqlite3              # Default local database
│   └── manage.py
│
├── eventnest_frontend/
│   ├── app/                    # Next.js 14 routes
│   ├── components/             # Reusable UI components
│   ├── pages/                  # Legacy route files (if any)
│   ├── public/                 # Static assets
│   └── package.json
│
└── README.md

🖼️ Screenshots (optional)
Login Page	Profile Dashboard

	

Add your screenshots in /screenshots and update the image URLs above.

🧪 API Endpoints Summary
Method	Endpoint	Description	Auth
POST	/api/auth/register/	Register new user	❌
POST	/api/auth/login/	Login user (returns JWT)	❌
GET	/api/profile/	Get logged-in user's profile	✅
PUT	/api/profile/	Update user profile	✅
POST	/api/upload-profile-picture/	Upload profile image	✅
💡 Troubleshooting

❌ CORS errors
→ Make sure django-cors-headers is installed and added to MIDDLEWARE before CommonMiddleware.

❌ Invalid credentials
→ Confirm the user exists and that passwords are hashed correctly using Django’s auth system.

❌ Image not uploading
→ Ensure MEDIA_URL and MEDIA_ROOT are configured in settings.py:

MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'


and in urls.py:

from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)

🤝 Contributing

Pull requests are welcome!

Fork the repository

Create your feature branch (git checkout -b feature-name)

Commit changes (git commit -m "Add new feature")

Push to your branch (git push origin feature-name)

Open a Pull Request

🧾 License

This project is licensed under the MIT License.
You’re free to use, modify, and distribute it as long as proper credit is given.

💬 Author

👤 David Joel (Daveside9)
📧 daveside00468@gmail.com

🌐 GitHub Profile

“EventNest — where organization meets elegance.”