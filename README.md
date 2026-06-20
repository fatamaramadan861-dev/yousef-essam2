# IWLMS — AI-Powered Learning Management System

> Interactive Web Workshops — **Session 1: Building the Foundation with AI**
> Dr. Ashraf Abd Elaziz | Eng. Ahmed Sultan

This is the foundation project for the workshop: a Laravel + Inertia.js + Vue
application, styled with Tailwind CSS and Flowbite, with role-based access
(Admin / Instructor / Student) powered by `spatie/laravel-permission`, and
Google login wired up through `laravel/socialite`.

## Stack

- Laravel 11
- Inertia.js + Vue 3
- Tailwind CSS + Flowbite
- spatie/laravel-permission (roles: `admin`, `instructor`, `student`)
- laravel/socialite (Google OAuth, ready to enable)
- SQLite by default (easiest to run locally — switch to MySQL in `.env` if you prefer)

## What's included

- Auth: register / login / logout (+ "Continue with Google" via Socialite)
- Roles & permissions seeded out of the box
- `Course`, `Lesson`, `Enrollment` models + migrations
- Dashboard that shows courses you teach (instructor/admin) and courses you're enrolled in (student)
- Course listing & course detail pages
- Demo seed data: an admin, an instructor, a student, and one sample course

## Getting started

```bash
composer install
npm install

cp .env.example .env
php artisan key:generate

# SQLite is the default — just create the file:
touch database/database.sqlite

php artisan migrate --seed
npm run build   # or `npm run dev` for hot-reload while developing
php artisan serve
```

Then visit `http://localhost:8000`. Demo accounts (password is `password`):

| Role       | Email                  |
|------------|-------------------------|
| Admin      | admin@iwlms.test        |
| Instructor | instructor@iwlms.test   |
| Student    | student@iwlms.test      |

### Enabling Google login (optional)

Add your Google OAuth credentials to `.env`:

```
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GOOGLE_REDIRECT_URI="${APP_URL}/auth/google/callback"
```

## Pushing this to your own GitHub repo

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## Project structure

```
app/Http/Controllers     Controllers (Auth, Courses, Dashboard, Profile)
app/Models               User, Course, Lesson, Enrollment
database/migrations      Users, courses, lessons, enrollments, permission tables
database/seeders         Demo roles + users + course
resources/js/Pages       Inertia/Vue pages (Welcome, Auth, Dashboard, Courses, Profile)
resources/js/Layouts     AuthenticatedLayout, GuestLayout
routes/web.php           App routes
routes/auth.php          Auth + Socialite routes
```

This covers the "foundation" milestone of the workshop — environment setup,
authentication, roles, and the basic LMS data model — ready for you to build
the AI-powered features on top of in the next sessions.
