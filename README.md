# 🎓 EduVerse — Learning Management System

> **A full-featured, production-grade LMS built with the MERN stack, featuring cinematic animations, premium glassmorphism UI, and a complete role-based learning ecosystem.**

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![Node](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?style=for-the-badge&logo=mongodb)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-38BDF8?style=for-the-badge&logo=tailwindcss)

</div>

---

## 📌 Table of Contents

1. [✨ Overview](#-overview)
2. [🎯 Features](#-features)
3. [👥 User Roles](#-user-roles)
4. [🏗️ Architecture](#-architecture)
5. [📁 Project Structure](#-project-structure)
6. [🛠️ Tech Stack](#-tech-stack)
7. [⚙️ Installation & Setup](#-installation--setup)
8. [🔑 Environment Variables](#-environment-variables)
9. [🚀 Running the Project](#-running-the-project)
10. [🗄️ Database Models](#-database-models)
11. [🔌 API Reference](#-api-reference)
12. [🎨 UI & Animation System](#-ui--animation-system)
13. [💳 Payment Integration](#-payment-integration)
14. [📧 Email System](#-email-system)
15. [☁️ File & Media Uploads](#-file--media-uploads)
16. [🏆 Gamification System](#-gamification-system)
17. [📜 Certificate System](#-certificate-system)
18. [🔔 Notification System](#-notification-system)
19. [📊 Analytics & Reporting](#-analytics--reporting)
20. [🔐 Security](#-security)
21. [📱 Progressive Web App](#-progressive-web-app)
22. [🧪 Testing](#-testing)
23. [📦 Deployment](#-deployment)
24. [🗺️ Implementation Roadmap](#-implementation-roadmap)
25. [🤝 Contributing](#-contributing)

---

## ✨ Overview

**EduVerse** is a comprehensive, production-ready Learning Management System that empowers educators to create and deliver world-class online courses while giving students an immersive, engaging learning experience.

Built on the **MERN stack** (MongoDB, Express, React, Node.js) with a premium, cinematic frontend powered by **Framer Motion**, **GSAP**, and **Tailwind CSS** — every interaction is smooth, every screen is beautiful, and every feature is built for real-world scale.

### 🌟 What makes this LMS special?

| 🎬 Cinematic Animations | 🪟 Glassmorphism UI | 🌊 Scroll-Triggered Effects |
|---|---|---|
| GSAP hero timelines, page transitions, element reveals | Frosted glass cards, backdrop blur, premium shadows | Elements fly in as you scroll, stagger animations |

| 🚀 Parallax Sections | 🌙 Dark Mode | 📱 Fully Responsive |
|---|---|---|
| Background layers move at different speeds | System-aware dark/light toggle | Pixel-perfect on mobile, tablet, desktop |

---

## 🎯 Features

### 🎓 For Students
- 📚 Browse and search thousands of courses with advanced filters
- 🛒 Purchase individual courses or subscribe to all-access plans
- 🎬 Watch high-quality video lessons in a custom player
- 📝 Take quizzes with real-time scoring and instant feedback
- 📤 Submit assignments with file uploads and receive graded feedback
- 📈 Track learning progress with animated progress rings and streaks
- 💬 Participate in course discussion forums
- 📡 Join live sessions scheduled by instructors
- 🏅 Earn badges and certificates on course completion
- 📜 Download and share verifiable PDF certificates
- 🔔 Receive real-time notifications for all activity

### 👨‍🏫 For Instructors
- 🏗️ Build courses with a drag-and-drop multi-step wizard
- 🎥 Upload videos and materials directly to Cloudinary
- 📝 Create quizzes with multiple choice questions and explanations
- 📋 Post assignments and grade student submissions with feedback
- 📊 View detailed course analytics — revenue, enrollments, completion rates
- 💬 Engage with students in course forums
- 📡 Schedule and host live sessions
- 💰 Track earnings with animated revenue dashboards

### 👑 For Admins
- 🗂️ Full platform oversight from a single dashboard
- 👥 Manage all users — view profiles, change roles, activate/deactivate
- ✅ Review and approve/reject instructor-submitted courses
- 📊 Platform-wide analytics — revenue, growth, popular courses
- 🏷️ Manage course categories and tags
- ⚙️ Configure platform settings — maintenance mode, email templates
- 🔔 Broadcast notifications to all users or specific roles

---

## 👥 User Roles

```
┌─────────────────────────────────────────────────────────────┐
│                        🌐 Platform                          │
├─────────────────┬───────────────────┬───────────────────────┤
│   👑 Admin       │  👨‍🏫 Instructor     │   🎓 Student           │
├─────────────────┼───────────────────┼───────────────────────┤
│ Full access     │ Create courses    │ Browse courses        │
│ User management │ Upload content    │ Purchase/enroll       │
│ Course approval │ Grade assignments │ Watch lessons         │
│ Platform config │ View analytics    │ Take quizzes          │
│ Analytics       │ Schedule sessions │ Earn certificates     │
│ Role management │ Forum moderation  │ Join live sessions    │
└─────────────────┴───────────────────┴───────────────────────┘
```

### 🔒 Role Hierarchy & Permissions

| Permission | 🎓 Student | 👨‍🏫 Instructor | 👑 Admin |
|---|:---:|:---:|:---:|
| Browse public courses | ✅ | ✅ | ✅ |
| Enroll in courses | ✅ | ✅ | ✅ |
| Create courses | ❌ | ✅ | ✅ |
| Approve courses | ❌ | ❌ | ✅ |
| Manage users | ❌ | ❌ | ✅ |
| View platform analytics | ❌ | ❌ | ✅ |
| Grade assignments | ❌ | ✅ | ✅ |
| Schedule live sessions | ❌ | ✅ | ✅ |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        🖥️  CLIENT (React + Vite)                     │
│                                                                      │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │
│  │   📄 Pages   │  │ 🧩 Components │  │  🎬 Animation Layer       │   │
│  │  (by role)  │  │  (shared UI) │  │  Framer Motion + GSAP    │   │
│  └──────┬──────┘  └──────┬───────┘  └──────────────────────────┘   │
│         │                │                                           │
│  ┌──────▼──────────────────▼───────┐  ┌────────────────────────┐   │
│  │       🔀 React Router v6         │  │  🗃️ State Management     │   │
│  │  (ProtectedRoute + role guards) │  │  Context + Zustand      │   │
│  └──────────────────┬──────────────┘  └────────────────────────┘   │
│                     │                                                │
│  ┌──────────────────▼──────────────┐                                │
│  │       📡 Services (Axios)        │                                │
│  │  Interceptors: auth + 401 guard │                                │
│  └──────────────────┬──────────────┘                                │
└─────────────────────┼────────────────────────────────────────────────┘
                       │  REST API  /api/*
                       │
┌─────────────────────▼────────────────────────────────────────────────┐
│                      ⚙️  SERVER (Node.js + Express)                   │
│                                                                       │
│  ┌────────────┐  ┌───────────────┐  ┌──────────┐  ┌─────────────┐  │
│  │ 🛣️ Routes   │→ │ 🎮 Controllers │→ │ 🧠 Service│→ │ 📊 Models   │  │
│  └────────────┘  └───────────────┘  └──────────┘  └──────┬──────┘  │
│                                                            │         │
│  ┌────────────────────────────────┐                        │         │
│  │      🛡️ Middleware              │                        │         │
│  │  protect() + authorize(roles) │                        │         │
│  └────────────────────────────────┘                        │         │
└────────────────────────────────────────────────────────────┼─────────┘
                                                             │
              ┌──────────────────────────────────────────────┼──────┐
              │               🗄️  Data & Services             │      │
              │  ┌─────────────┐  ┌───────────┐  ┌──────────▼───┐  │
              │  │ 🍃 MongoDB   │  │ ☁️Cloudinary│  │ 💳 Stripe    │  │
              │  │  (Mongoose) │  │ (media)   │  │ (payments)   │  │
              │  └─────────────┘  └───────────┘  └──────────────┘  │
              │  ┌─────────────┐                                     │
              │  │ 📧 Nodemailer│                                     │
              │  │ (email)     │                                     │
              │  └─────────────┘                                     │
              └─────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
📦 learning_management_system/
│
├── 📄 README.md
├── 📄 package.json              # Root — concurrently runs both servers
├── 📄 .gitignore
│
├── 🖥️ client/                   # React + Vite Frontend
│   ├── 📄 index.html
│   ├── 📄 vite.config.js
│   ├── 📄 tailwind.config.js
│   ├── 📄 postcss.config.js
│   ├── 📄 .env
│   ├── 📄 package.json
│   │
│   └── 📂 src/
│       ├── 📄 main.jsx
│       ├── 📄 App.jsx
│       ├── 📄 index.css
│       │
│       ├── 📂 assets/
│       │   ├── 📂 images/
│       │   ├── 📂 icons/
│       │   └── 📂 fonts/
│       │
│       ├── 📂 components/
│       │   ├── 📂 common/           # Button, Modal, Badge, Spinner, Tooltip
│       │   ├── 📂 layout/           # Navbar, Sidebar, Footer, PageWrapper
│       │   ├── 📂 animations/       # ScrollReveal, PageTransition, HeroAnimation
│       │   ├── 📂 cards/            # CourseCard, InstructorCard, StatCard
│       │   ├── 📂 forms/            # InputField, FileUpload, RichTextEditor
│       │   └── 📂 charts/           # RevenueChart, ProgressRing, ActivityGrid
│       │
│       ├── 📂 pages/
│       │   ├── 📂 public/           # Landing, Catalog, CourseDetail, About
│       │   ├── 📂 auth/             # Login, Register, ForgotPassword
│       │   ├── 📂 student/          # Dashboard, MyCourses, Player, Profile
│       │   ├── 📂 instructor/       # Dashboard, CourseBuilder, Analytics
│       │   └── 📂 admin/            # Overview, Users, Courses, Settings
│       │
│       ├── 📂 routes/
│       │   ├── 📄 ProtectedRoute.jsx
│       │   └── 📄 RoleRoute.jsx
│       │
│       ├── 📂 context/
│       │   ├── 📄 AuthContext.jsx
│       │   └── 📄 ThemeContext.jsx
│       │
│       ├── 📂 store/                # Zustand stores
│       │   ├── 📄 courseStore.js
│       │   └── 📄 notificationStore.js
│       │
│       ├── 📂 services/             # Axios API modules
│       │   ├── 📄 api.js            # Base Axios instance + interceptors
│       │   ├── 📄 authService.js
│       │   ├── 📄 courseService.js
│       │   ├── 📄 enrollmentService.js
│       │   ├── 📄 quizService.js
│       │   ├── 📄 paymentService.js
│       │   └── 📄 notificationService.js
│       │
│       ├── 📂 hooks/                # Custom React hooks
│       │   ├── 📄 useAuth.js
│       │   ├── 📄 useScrollAnimation.js
│       │   ├── 📄 useDebounce.js
│       │   └── 📄 useLocalStorage.js
│       │
│       └── 📂 utils/
│           ├── 📄 formatters.js     # Date, currency, duration formatters
│           ├── 📄 validators.js     # Zod schemas
│           └── 📄 constants.js      # Roles, categories, config
│
└── ⚙️ server/                   # Node.js + Express Backend
    ├── 📄 server.js             # Entry point — DB connect + listen
    ├── 📄 app.js                # Express app — middleware + routes
    ├── 📄 .env
    ├── 📄 package.json
    │
    ├── 📂 config/
    │   ├── 📄 db.js             # MongoDB connection
    │   ├── 📄 cloudinary.js     # Cloudinary SDK config
    │   └── 📄 stripe.js         # Stripe SDK config
    │
    ├── 📂 models/
    │   ├── 📄 User.js
    │   ├── 📄 Course.js
    │   ├── 📄 Enrollment.js
    │   ├── 📄 Quiz.js
    │   ├── 📄 QuizAttempt.js
    │   ├── 📄 Assignment.js
    │   ├── 📄 Submission.js
    │   ├── 📄 Order.js
    │   ├── 📄 Post.js           # Forum posts
    │   ├── 📄 LiveSession.js
    │   ├── 📄 Certificate.js
    │   ├── 📄 Badge.js
    │   └── 📄 Notification.js
    │
    ├── 📂 controllers/
    │   ├── 📄 authController.js
    │   ├── 📄 userController.js
    │   ├── 📄 courseController.js
    │   ├── 📄 enrollmentController.js
    │   ├── 📄 quizController.js
    │   ├── 📄 assignmentController.js
    │   ├── 📄 paymentController.js
    │   ├── 📄 forumController.js
    │   ├── 📄 liveSessionController.js
    │   ├── 📄 certificateController.js
    │   ├── 📄 badgeController.js
    │   ├── 📄 notificationController.js
    │   └── 📄 adminController.js
    │
    ├── 📂 routes/
    │   ├── 📄 authRoutes.js
    │   ├── 📄 userRoutes.js
    │   ├── 📄 courseRoutes.js
    │   ├── 📄 enrollmentRoutes.js
    │   ├── 📄 quizRoutes.js
    │   ├── 📄 assignmentRoutes.js
    │   ├── 📄 paymentRoutes.js
    │   ├── 📄 forumRoutes.js
    │   ├── 📄 liveSessionRoutes.js
    │   ├── 📄 certificateRoutes.js
    │   └── 📄 adminRoutes.js
    │
    ├── 📂 middleware/
    │   ├── 📄 auth.js            # protect() + authorize()
    │   ├── 📄 errorHandler.js    # Global error handler
    │   ├── 📄 upload.js          # Multer config
    │   └── 📄 rateLimiter.js     # express-rate-limit
    │
    ├── 📂 services/
    │   ├── 📄 emailService.js    # Nodemailer templates
    │   ├── 📄 certificateService.js  # PDF generation
    │   └── 📄 badgeService.js    # Badge award logic
    │
    ├── 📂 validations/
    │   ├── 📄 authValidation.js
    │   └── 📄 courseValidation.js
    │
    └── 📂 utils/
        ├── 📄 tokenHelper.js     # JWT sign/verify
        ├── 📄 apiResponse.js     # Consistent response wrapper
        └── 📄 catchAsync.js      # Async error wrapper
```

---

## 🛠️ Tech Stack

### 🖥️ Frontend

| Technology | Version | Purpose |
|---|---|---|
| ⚛️ React | 18.x | UI framework |
| ⚡ Vite | 5.x | Build tool & dev server |
| 🔀 React Router | v6 | Client-side routing |
| 🎨 Tailwind CSS | 3.x | Utility-first styling |
| 🎬 Framer Motion | 11.x | Component animations & page transitions |
| 🎥 GSAP + ScrollTrigger | 3.x | Cinematic scroll animations & timelines |
| 🗃️ Zustand | 4.x | Lightweight global state |
| 📡 Axios | 1.x | HTTP client with interceptors |
| 📋 React Hook Form | 7.x | Performant form state management |
| ✅ Zod | 3.x | Client-side schema validation |
| 📊 Recharts | 2.x | Animated charts & graphs |
| 🎞️ React Player | 2.x | Video lesson player |
| 🖱️ @dnd-kit | 6.x | Drag-and-drop curriculum builder |
| 💳 Stripe Elements | — | Embedded payment UI |
| 🎉 canvas-confetti | — | Certificate & quiz pass celebration |
| 🔔 react-hot-toast | — | Toast notifications |
| ✍️ TipTap | — | Rich text editor |

### ⚙️ Backend

| Technology | Version | Purpose |
|---|---|---|
| 🟢 Node.js | 18.x | Runtime |
| 🚂 Express.js | 4.x | Web framework |
| 🍃 MongoDB | 7.x | Primary database |
| 🦫 Mongoose | 8.x | ODM for MongoDB |
| 🔑 jsonwebtoken | 9.x | JWT auth tokens |
| 🔐 bcryptjs | 2.x | Password hashing |
| ☁️ Cloudinary | 2.x | Image & video storage |
| 📤 Multer | 1.x | File upload middleware |
| 💳 Stripe | 14.x | Payment processing |
| 📧 Nodemailer | 6.x | Transactional emails |
| 📄 Puppeteer | 21.x | PDF certificate generation |
| 🛡️ express-rate-limit | 7.x | API rate limiting |
| ✅ Joi | 17.x | Server-side validation |
| 🔄 concurrently | 8.x | Run both servers simultaneously |

---

## ⚙️ Installation & Setup

### 📋 Prerequisites

Before starting, make sure you have the following installed:

```
✅ Node.js  >= 18.0.0    →  https://nodejs.org
✅ npm      >= 9.0.0     →  comes with Node.js
✅ MongoDB  >= 7.0       →  https://www.mongodb.com/try/download/community
              OR use MongoDB Atlas (cloud) → https://cloud.mongodb.com
✅ Git                   →  https://git-scm.com
```

### 🚀 Step-by-Step Setup

**1️⃣ Clone the repository**

```bash
git clone https://github.com/your-username/learning_management_system.git
cd learning_management_system
```

**2️⃣ Install root dependencies**

```bash
npm install
```

**3️⃣ Install client dependencies**

```bash
cd client
npm install
cd ..
```

**4️⃣ Install server dependencies**

```bash
cd server
npm install
cd ..
```

**5️⃣ Configure environment variables**

Copy the example env files and fill in your values:

```bash
# Client
cp client/.env.example client/.env

# Server
cp server/.env.example server/.env
```

> 📖 See the **[Environment Variables](#-environment-variables)** section below for all required values.

**6️⃣ Seed the database (optional but recommended)**

```bash
cd server
npm run seed
```

This creates:
- 👑 1 Admin user
- 👨‍🏫 3 Instructor users
- 🎓 10 Student users
- 📚 15 Sample courses with sections and lessons

Default seed credentials:
```
Admin:      admin@eduverse.com     / Admin@123
Instructor: instructor@eduverse.com / Instructor@123
Student:    student@eduverse.com   / Student@123
```

---

## 🔑 Environment Variables

### 🖥️ `client/.env`

```env
# 🌐 API Base URL (Vite proxy handles /api in development)
VITE_API_URL=/api

# 💳 Stripe Publishable Key (safe to expose on client)
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# 🌍 App URL (used for certificate verification links)
VITE_APP_URL=http://localhost:5173
```

### ⚙️ `server/.env`

```env
# 🌐 Server
PORT=5000
NODE_ENV=development

# 🍃 MongoDB
MONGO_URI=mongodb://localhost:27017/eduverse
# OR MongoDB Atlas:
# MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/eduverse

# 🔑 JWT
JWT_SECRET=your_super_secret_jwt_key_min_32_chars
JWT_EXPIRES_IN=7d

# ☁️ Cloudinary — https://cloudinary.com/console
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# 💳 Stripe — https://dashboard.stripe.com/apikeys
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# 📧 Email (Mailtrap for dev) — https://mailtrap.io
EMAIL_HOST=smtp.mailtrap.io
EMAIL_PORT=2525
EMAIL_USER=your_mailtrap_user
EMAIL_PASS=your_mailtrap_password
EMAIL_FROM=noreply@eduverse.com

# 🌍 Client URL (for CORS and email links)
CLIENT_URL=http://localhost:5173
```

> ⚠️ **Never commit `.env` files to version control.** Both are listed in `.gitignore`.

---

## 🚀 Running the Project

### 🔥 Development Mode (both servers simultaneously)

From the **root directory**:

```bash
npm run dev
```

This starts:
- 🖥️ **Client** → `http://localhost:5173` (Vite dev server with HMR)
- ⚙️ **Server** → `http://localhost:5000` (Express with nodemon)

### 🖥️ Run Client Only

```bash
npm run client
```

### ⚙️ Run Server Only

```bash
npm run server
```

### 🏗️ Production Build

```bash
# Build the React app
cd client && npm run build

# Start the Express server (serves built client + API)
cd ../server && npm start
```

### 🏥 Health Check

Once both servers are running, verify everything is connected:

```bash
curl http://localhost:5000/api/health
# Expected: { "status": "ok", "db": "connected", "timestamp": "..." }
```

---

## 🗄️ Database Models

### 👤 User

```
User {
  name          String      required
  email         String      unique, required
  password      String      hashed, hidden from queries
  role          Enum        'student' | 'instructor' | 'admin'
  avatar        String      Cloudinary URL
  bio           String      instructor profile bio
  isActive      Boolean     default: true
  lastLogin     Date
  createdAt     Date        auto
  updatedAt     Date        auto
}
```

### 📚 Course

```
Course {
  title           String      required
  slug            String      unique, auto-generated
  description     String      rich text
  shortDesc       String      max 200 chars (for cards)
  instructor      Ref(User)   required
  category        String      from predefined list
  tags            [String]
  thumbnail       String      Cloudinary URL
  previewVideo    String      Cloudinary URL
  price           Number      0 = free
  discountPrice   Number
  level           Enum        'beginner' | 'intermediate' | 'advanced'
  language        String      default: 'English'
  sections [{
    title         String
    order         Number
    lessons [{
      title       String
      videoUrl    String      Cloudinary URL
      duration    Number      seconds
      isFree      Boolean     free preview
      resources   [String]    downloadable file URLs
    }]
  }]
  requirements    [String]    what students need before enrolling
  outcomes        [String]    what students will learn
  rating          Number      avg, computed
  reviewCount     Number
  enrollmentCount Number
  isPublished     Boolean     default: false (requires admin approval)
  isFeatured      Boolean     admin-set, appears on landing page
  createdAt       Date
  updatedAt       Date
}
```

### 📋 Enrollment

```
Enrollment {
  student           Ref(User)
  course            Ref(Course)
  progress [{
    lesson          Ref(lesson _id)
    completedAt     Date
  }]
  completionPercent Number      0–100, computed
  isCompleted       Boolean
  lastWatchedLesson Ref(lesson _id)
  enrolledAt        Date
  completedAt       Date
}
```

### 🧩 Quiz

```
Quiz {
  course        Ref(Course)
  lesson        Ref(lesson _id)   optional — lesson-level quiz
  title         String
  questions [{
    text        String
    options     [String]          4 options
    correctIndex Number           0–3
    explanation String            shown after answering
  }]
  passingScore  Number            percentage, e.g. 70
  timeLimit     Number            minutes, 0 = no limit
  attempts      Number            max attempts, 0 = unlimited
}
```

### 📤 Assignment

```
Assignment {
  course        Ref(Course)
  title         String
  description   String    rich text
  dueDate       Date
  maxScore      Number    default: 100
  attachments   [String]  reference files for students
}

Submission {
  student       Ref(User)
  assignment    Ref(Assignment)
  fileUrl       String    Cloudinary URL
  note          String    student's submission note
  grade         Number    null until graded
  feedback      String    instructor feedback
  submittedAt   Date
  gradedAt      Date
}
```

### 💳 Order

```
Order {
  student               Ref(User)
  course                Ref(Course)
  amount                Number      in cents
  currency              String      default: 'usd'
  stripePaymentIntentId String
  status                Enum        'pending' | 'paid' | 'failed' | 'refunded'
  couponCode            String
  discountAmount        Number
  createdAt             Date
}
```

### 💬 Forum Post

```
Post {
  course      Ref(Course)
  author      Ref(User)
  title       String
  body        String    rich text
  replies [{
    author    Ref(User)
    body      String
    upvotes   Number
    createdAt Date
  }]
  upvotes     Number
  isPinned    Boolean   instructor/admin only
  createdAt   Date
  updatedAt   Date
}
```

### 📡 LiveSession

```
LiveSession {
  course        Ref(Course)
  instructor    Ref(User)
  title         String
  description   String
  scheduledAt   Date
  duration      Number    minutes
  meetingLink   String    Zoom/Google Meet URL
  recordingUrl  String    added after session ends
  status        Enum      'upcoming' | 'live' | 'ended'
}
```

### 📜 Certificate

```
Certificate {
  student       Ref(User)
  course        Ref(Course)
  certificateId String    UUID, used for verification
  pdfUrl        String    Cloudinary URL
  issuedAt      Date
}
```

### 🏅 Badge

```
Badge {
  name        String    e.g. 'First Course Completed'
  description String
  icon        String    emoji or image URL
  criteria    String    e.g. 'complete_first_course'
}

UserBadge {
  user        Ref(User)
  badge       Ref(Badge)
  awardedAt   Date
}
```

### 🔔 Notification

```
Notification {
  user        Ref(User)
  type        Enum      'enrollment' | 'grade' | 'quiz' | 'forum' | 'session' | 'system'
  title       String
  message     String
  link        String    deep link to relevant page
  isRead      Boolean   default: false
  createdAt   Date
}
```

---

## 🔌 API Reference

### 🔐 Auth Endpoints

```
POST   /api/auth/register          Register new user (student or instructor)
POST   /api/auth/login             Login and receive JWT
GET    /api/auth/me                Get current authenticated user
PATCH  /api/auth/update-profile    Update name, bio, avatar
PATCH  /api/auth/change-password   Change password (requires current password)
POST   /api/auth/forgot-password   Send password reset email
POST   /api/auth/reset-password    Reset password with token
```

### 📚 Course Endpoints

```
GET    /api/courses                   Get all published courses (search, filter, paginate)
GET    /api/courses/:id               Get single course details
GET    /api/courses/:id/reviews       Get course reviews

# 🔒 Instructor + Admin only
POST   /api/courses                   Create new course
PUT    /api/courses/:id               Update course
DELETE /api/courses/:id               Delete course
POST   /api/courses/:id/publish       Submit course for approval
GET    /api/courses/my/courses        Get instructor's own courses

# 🔒 Admin only
PATCH  /api/courses/:id/approve       Approve course (make public)
PATCH  /api/courses/:id/reject        Reject course with reason
PATCH  /api/courses/:id/feature       Toggle featured status
```

### 📋 Enrollment Endpoints

```
# 🔒 Authenticated
POST   /api/enrollments               Enroll in a course (free) or redirect to payment
GET    /api/enrollments/my-courses    Get student's enrolled courses
GET    /api/enrollments/:id           Get enrollment detail + progress
PATCH  /api/enrollments/:id/progress  Mark a lesson as complete
```

### 🧩 Quiz Endpoints

```
GET    /api/quizzes/:id               Get quiz (without correct answers)
POST   /api/quizzes/:id/attempt       Submit quiz answers — returns score + explanations

# 🔒 Instructor + Admin
POST   /api/quizzes                   Create quiz
PUT    /api/quizzes/:id               Update quiz
DELETE /api/quizzes/:id               Delete quiz
```

### 📤 Assignment Endpoints

```
GET    /api/assignments/:id                 Get assignment details
POST   /api/assignments/:id/submit          Submit assignment (file upload)
GET    /api/assignments/:id/my-submission   Get student's own submission

# 🔒 Instructor + Admin
POST   /api/assignments                       Create assignment
PUT    /api/assignments/:id                   Update assignment
PATCH  /api/assignments/:id/submissions/:sid  Grade a submission
```

### 💳 Payment Endpoints

```
POST   /api/payments/create-intent    Create Stripe PaymentIntent
POST   /api/payments/webhook          Stripe webhook (auto-enroll on success)
GET    /api/payments/orders           Get student's order history
```

### 💬 Forum Endpoints

```
GET    /api/forum/:courseId            Get posts for a course
POST   /api/forum/:courseId            Create post
POST   /api/forum/posts/:id/reply      Reply to a post
PATCH  /api/forum/posts/:id/upvote     Upvote a post
DELETE /api/forum/posts/:id            Delete post (author or admin)
```

### 📡 Live Session Endpoints

```
GET    /api/sessions/:courseId         Get sessions for a course
POST   /api/sessions                   Schedule session (instructor)
PATCH  /api/sessions/:id               Update session
DELETE /api/sessions/:id               Cancel session
```

### 📜 Certificate Endpoints

```
GET    /api/certificates/my            Get student's certificates
GET    /api/certificates/verify/:id    Public certificate verification
```

### 🔔 Notification Endpoints

```
GET    /api/notifications              Get user's notifications (paginated)
PATCH  /api/notifications/:id/read     Mark one as read
PATCH  /api/notifications/read-all     Mark all as read
DELETE /api/notifications/:id          Delete notification
```

### 👑 Admin Endpoints

```
GET    /api/admin/stats                 Platform overview stats
GET    /api/admin/users                 All users (search + filter)
PATCH  /api/admin/users/:id/role        Change user role
PATCH  /api/admin/users/:id/status      Activate / deactivate user
GET    /api/admin/analytics             Revenue, enrollments, trends
POST   /api/admin/categories            Create course category
```

---

## 🎨 UI & Animation System

### 🎨 Color Palette

The design uses a **deep space premium palette** that feels modern, serious, and luxurious:

```
🌌 Background (Dark):   #0A0F1E  →  Deep navy
🪨 Surface:             #0F172A  →  Slate 900
🃏 Card:                #1E293B  →  Slate 800
🔵 Primary:             #3B82F6  →  Blue 500
🟣 Accent:              #8B5CF6  →  Violet 500
✨ Highlight:           #06B6D4  →  Cyan 500
📝 Text Primary:        #F1F5F9  →  Slate 100
📝 Text Secondary:      #94A3B8  →  Slate 400
✅ Success:             #10B981  →  Emerald 500
⚠️  Warning:             #F59E0B  →  Amber 500
❌ Error:               #EF4444  →  Red 500
```

### 🪟 Glassmorphism Utility

The `.glass-card` class is defined globally and used throughout:

```css
.glass-card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}
```

### 🎬 Animation Architecture

```
Animation Responsibility Split
│
├── 🎞️ Framer Motion
│   ├── Page transitions (AnimatePresence + exit animations)
│   ├── Component mount/unmount (cards, modals, drawers)
│   ├── Scroll reveals (useInView hook)
│   ├── Hover & tap interactions
│   └── Drag interactions (course player playlist)
│
└── 🎥 GSAP + ScrollTrigger
    ├── Hero section timelines (staggered word fly-in)
    ├── Parallax backgrounds (scrub animations)
    ├── Pinned sections (feature showcase)
    ├── SVG path drawing (decorative elements)
    ├── Complex staggered sequences (stats countup)
    └── Navbar background change on scroll
```

### 🌊 Scroll-Triggered Animations

Every content section uses the `<ScrollReveal>` wrapper:

```jsx
// Usage example
<ScrollReveal delay={0.1}>
  <FeatureCard title="Learn Anywhere" icon="🌍" />
</ScrollReveal>
```

Variants available:
- `fadeUp` — opacity 0 + translateY(40px) → normal *(default)*
- `fadeIn` — opacity 0 → 1 (no movement)
- `slideLeft` — slides in from the right
- `slideRight` — slides in from the left
- `scaleIn` — scale(0.8) + opacity 0 → normal
- `blur` — blur(10px) + opacity 0 → sharp

### 🚀 Parallax Hero

The landing page hero uses GSAP ScrollTrigger with `scrub: true` for a smooth parallax effect:

```
Scroll depth:   0%  → 100%
Background:     0px → -150px  (moves up slower)
Foreground:     0px → -50px   (moves up faster)
Title:          0px → -80px   (floats away)
CTA buttons:    0px → -40px   (subtle drift)
```

### ✨ Page Transitions

All route changes use `AnimatePresence` with a `mode="wait"` strategy:

```
Enter: opacity 0 + y(20px) → opacity 1 + y(0)   [400ms ease-out]
Exit:  opacity 1 + y(0)    → opacity 0 + y(-20px) [200ms ease-in]
```

---

## 💳 Payment Integration

EduVerse uses **Stripe** for all payments. The flow is:

```
Student clicks "Enroll" on a paid course
        │
        ▼
Client calls POST /api/payments/create-intent
        │
        ▼
Server creates Stripe PaymentIntent → returns clientSecret
        │
        ▼
Client renders Stripe Elements with clientSecret
Student enters card details and confirms
        │
        ▼
Stripe calls POST /api/payments/webhook (server-to-server)
        │
        ▼
Server verifies webhook signature
Server creates Order record (status: 'paid')
Server creates Enrollment record
Server sends enrollment confirmation email
Server creates enrollment notification
        │
        ▼
Client receives payment success → redirects to course player 🎉
```

### 🧪 Stripe Test Cards

| Scenario | Card Number |
|---|---|
| ✅ Successful payment | 4242 4242 4242 4242 |
| ❌ Card declined | 4000 0000 0000 0002 |
| 🔐 3D Secure required | 4000 0025 0000 3155 |

Use any future expiry date, any 3-digit CVC, any ZIP code.

---

## 📧 Email System

Nodemailer sends transactional emails for all key events:

| Trigger | 📧 Email Sent |
|---|---|
| 🆕 New registration | Welcome email with getting-started guide |
| 🎓 Course enrollment | Enrollment confirmation + course access link |
| 📝 Assignment graded | Grade notification with instructor feedback |
| ✅ Quiz passed | Congratulations + certificate link (if course complete) |
| 📜 Certificate issued | Certificate ready to download |
| 📡 Live session (1hr before) | Reminder with meeting link |
| 🔑 Forgot password | Secure reset link (expires in 1 hour) |

### 📬 Email Setup Options

| Environment | Service | Config |
|---|---|---|
| 🧪 Development | Mailtrap | Catches all emails — nothing sent to real addresses |
| 🚀 Production | SendGrid / Resend | Real delivery with analytics |

---

## ☁️ File & Media Uploads

All files are stored on **Cloudinary** for CDN delivery and automatic optimization.

```
Upload Flow:
Client selects file
     │
     ▼ multipart/form-data
Express (Multer)  →  receives file into memory buffer
     │
     ▼
Cloudinary SDK    →  streams to Cloudinary
     │
     ▼
Returns secure_url → stored in MongoDB document
```

### 📁 Cloudinary Folder Structure

```
eduverse/
├── avatars/          # User profile pictures
├── thumbnails/       # Course thumbnails
├── videos/           # Lesson videos (auto-transcoded)
├── assignments/      # Student submission files
├── certificates/     # Generated PDF certificates
└── resources/        # Downloadable lesson resources
```

### 🎥 Video Optimization

- Cloudinary auto-transcodes uploaded videos to multiple resolutions (360p, 720p, 1080p)
- React Player uses the highest resolution the user's connection supports
- Thumbnails auto-generated from video first frame if none provided

---

## 🏆 Gamification System

Keeping students motivated through achievements and recognition:

### 🏅 Badges

| Badge | 🏅 Icon | Trigger |
|---|---|---|
| First Step | 🌱 | Complete first lesson |
| Course Conqueror | 🏆 | Complete first course |
| Quiz Master | 🧠 | Score 100% on a quiz |
| Speed Learner | ⚡ | Complete a course in under 7 days |
| Dedicated Learner | 🔥 | 7-day learning streak |
| Century Club | 💯 | Complete 100 lessons total |
| Top Student | ⭐ | Rank in top 10 on leaderboard |
| Knowledge Sharer | 💬 | Post 10 forum replies |

### 🎊 Celebration Animations

- **Badge awarded:** Full-screen particle burst with badge reveal animation
- **Quiz passed:** Confetti explosion with animated score counter
- **Course completed:** Certificate unfurl animation with stamp effect
- **New streak:** Flame icon pulse with streak number increment

### 📊 Leaderboard

Students are ranked by:
1. 📚 Number of courses completed
2. ⏱️ Total hours watched
3. 🧩 Quiz average score

Updated daily, with animated rank position changes.

---

## 📜 Certificate System

### 🎨 Certificate Design

Each certificate includes:
- 🏫 Platform name and logo
- 🎓 Student's full name (large, prominent)
- 📚 Course title
- 👨‍🏫 Instructor's name
- 📅 Completion date
- 🔑 Unique certificate ID (for verification)
- 🔗 Verification URL: `https://eduverse.com/verify/<certificateId>`
- 📝 Platform signature

### 🔍 Verification

Anyone can verify a certificate at:
```
GET /verify/:certificateId
```
Returns a public page showing:
- ✅ Valid / ❌ Invalid status
- Student name, course, completion date (if valid)

### 📄 PDF Generation

Certificates are generated server-side using **Puppeteer** (renders HTML → PDF) and stored on Cloudinary.

---

## 🔔 Notification System

### 🔔 Notification Types & Triggers

| Type | Icon | Trigger |
|---|---|---|
| Enrollment | 📚 | Student enrolls in a course |
| Assignment graded | 📝 | Instructor grades a submission |
| Quiz result | 🧩 | Student completes a quiz |
| Forum reply | 💬 | Someone replies to your post |
| Live session | 📡 | Session starts in 1 hour |
| Certificate | 📜 | Certificate issued |
| Course approved | ✅ | Admin approves instructor's course |
| System | 🔔 | Platform announcements |

### 🔔 Notification Bell UI

- Animated badge counter on bell icon (bounces on new notification)
- Dropdown panel with unread notifications highlighted
- Click notification → navigates to relevant page and marks as read
- "Mark all read" with smooth fade-out animation
- Paginated notification history page

---

## 📊 Analytics & Reporting

### 👑 Admin Analytics

- 💰 **Revenue:** Monthly breakdown, MoM growth, top-earning courses
- 👥 **Users:** New registrations over time, role distribution, activity heatmap
- 📚 **Courses:** Enrollment trends, completion rates, category breakdown
- 🔍 **Search:** Most searched terms, zero-result searches

### 👨‍🏫 Instructor Analytics (per course)

- 📈 **Enrollments:** Daily/weekly/monthly chart
- 💰 **Revenue:** Earnings over time, total earned
- 📊 **Completion Rate:** % of enrolled students who finished
- 🧩 **Quiz Performance:** Average scores, most-missed questions
- 💬 **Engagement:** Forum activity, lesson rewatch rates

### 🎓 Student Analytics (personal dashboard)

- ⏱️ **Watch time:** Hours learned per week
- 📈 **Progress:** Completion % per course
- 🔥 **Streak:** Current and longest learning streak
- 🏅 **Badges:** Earned vs. available

---

## 🔐 Security

### 🛡️ Authentication & Authorization

- 🔑 **JWT tokens** — signed with HS256, 7-day expiry, stored in `localStorage`
- 🔐 **bcryptjs** — passwords hashed with salt rounds = 12
- 🚫 **Admin self-assignment blocked** — `admin` role cannot be claimed at registration
- 🛡️ **Role verified live** — `protect()` middleware fetches the user from DB on every request; a role change takes effect immediately
- 🔒 **Route guards on both sides** — React `ProtectedRoute` + Express `authorize()` middleware

### 🛡️ API Security

- 🚦 **Rate limiting** — `express-rate-limit` on all auth endpoints (5 attempts / 15 min)
- 🌐 **CORS** — configured to allow only `CLIENT_URL`
- 🔒 **Helmet.js** — sets secure HTTP headers
- 🧹 **Input validation** — Joi schemas on all POST/PATCH endpoints
- 💉 **Injection prevention** — Mongoose parameterized queries prevent NoSQL injection
- 🔏 **Stripe webhook verification** — signature verified with `stripe.webhooks.constructEvent()`

### 🔑 Secrets Management

- All secrets in `.env` files, never hardcoded
- `.env` files in `.gitignore` — never committed
- Client only receives `VITE_` prefixed variables (safe, non-secret values only)

---

## 📱 Progressive Web App

EduVerse is configured as a PWA for offline and mobile support:

- 📲 **Installable** — "Add to Home Screen" prompt on mobile
- 🔌 **Offline support** — cached lessons playable without internet
- 🔔 **Push notifications** — (optional, requires service worker + push API)
- ⚡ **Fast loading** — Vite code splitting + lazy loading per route
- 📱 **App-like experience** — no browser chrome when installed

---

## 🧪 Testing

### 🖥️ Frontend Tests (Vitest + React Testing Library)

```bash
cd client
npm run test          # Run all tests
npm run test:watch    # Watch mode
npm run coverage      # Coverage report
```

Key test areas:
- 🔀 `ProtectedRoute` — redirects unauthenticated users
- 🔐 `AuthContext` — login, logout, token persistence
- 📋 Form validation — React Hook Form + Zod schemas
- 🎨 Component rendering — key UI components

### ⚙️ Backend Tests (Jest + Supertest)

```bash
cd server
npm run test          # Run all tests
npm run test:watch    # Watch mode
npm run coverage      # Coverage report
```

Key test areas:
- 🔐 Auth routes — register, login, role guards
- 📚 Course CRUD — create, update, delete, approve
- 💳 Payment flow — intent creation, webhook handling
- 🛡️ Middleware — `protect()`, `authorize()`, rate limiting

---

## 📦 Deployment

### 🌐 Recommended Services

| Component | Service | Notes |
|---|---|---|
| 🖥️ Frontend | Vercel | Auto-deploy from GitHub, CDN edge network |
| ⚙️ Backend | Render / Railway | Free tier available, auto-deploy |
| 🍃 Database | MongoDB Atlas | Free M0 cluster (512MB) |
| ☁️ Media | Cloudinary | 25GB free storage |
| 💳 Payments | Stripe | Test mode free, production per-transaction fee |
| 📧 Email | Resend | 3,000 emails/month free |

### 🚀 Deployment Steps

**Frontend (Vercel):**

```bash
# 1. Push to GitHub
# 2. Import repo in Vercel dashboard
# 3. Set build command:  cd client && npm run build
# 4. Set output directory: client/dist
# 5. Add all VITE_ environment variables in Vercel dashboard
```

**Backend (Render):**

```bash
# 1. Create new Web Service in Render dashboard
# 2. Connect GitHub repo
# 3. Set build command:  cd server && npm install
# 4. Set start command:  cd server && npm start
# 5. Add all server environment variables in Render dashboard
# 6. Set MONGO_URI to your Atlas connection string
```

**Stripe Webhook (Production):**

```bash
# In Stripe dashboard → Developers → Webhooks
# Add endpoint: https://your-api.render.com/api/payments/webhook
# Select events: payment_intent.succeeded, payment_intent.payment_failed
# Copy the webhook signing secret → update STRIPE_WEBHOOK_SECRET in Render
```

---

## 🗺️ Implementation Roadmap

```
Phase 1 — Foundation 🏗️
├── Task 1:  Project Scaffolding & Base Configuration
└── Task 2:  Authentication Backend (Register, Login, JWT + RBAC)

Phase 2 — Core Frontend 🎨
├── Task 3:  Auth Context, Protected Routes & Animated Auth Pages
└── Task 4:  Landing Page with Premium Animations

Phase 3 — Course System 📚
├── Task 5:  Course Catalog & Course Detail Pages
└── Task 6:  Student Dashboard & Course Player

Phase 4 — Assessments 📝
└── Task 7:  Quizzes & Assignments

Phase 5 — Instructor Tools 👨‍🏫
└── Task 8:  Instructor Dashboard & Course Builder

Phase 6 — Monetization 💰
└── Task 9:  Payments & Subscription System

Phase 7 — Community 💬
└── Task 10: Discussion Forums & Live Sessions

Phase 8 — Engagement 🏆
└── Task 11: Certificates & Gamification

Phase 9 — Administration 👑
└── Task 12: Admin Dashboard & System Management

Phase 10 — Production Ready 🚀
└── Task 13: Notifications, Email & Polish
```

### 📊 Progress Tracker

| # | Task | Status |
|---|---|---|
| 1 | 🏗️ Project Scaffolding & Base Configuration | ⬜ Not Started |
| 2 | 🔐 Authentication Backend | ⬜ Not Started |
| 3 | 🎭 Auth Context & Animated Auth Pages | ⬜ Not Started |
| 4 | 🌟 Landing Page with Premium Animations | ⬜ Not Started |
| 5 | 📚 Course Catalog & Course Detail | ⬜ Not Started |
| 6 | 🎯 Student Dashboard & Course Player | ⬜ Not Started |
| 7 | 🧩 Quizzes & Assignments | ⬜ Not Started |
| 8 | 🏗️ Instructor Dashboard & Course Builder | ⬜ Not Started |
| 9 | 💳 Payments & Subscriptions | ⬜ Not Started |
| 10 | 💬 Discussion Forums & Live Sessions | ⬜ Not Started |
| 11 | 🏆 Certificates & Gamification | ⬜ Not Started |
| 12 | 👑 Admin Dashboard | ⬜ Not Started |
| 13 | 🔔 Notifications, Email & Polish | ⬜ Not Started |

---

## 🤝 Contributing

Contributions are welcome! Please follow the workflow below:

```
1. 🍴 Fork the repository
2. 🌿 Create a feature branch:  git checkout -b feature/your-feature-name
3. 💾 Commit your changes:      git commit -m "feat: add your feature"
4. 📤 Push to your fork:        git push origin feature/your-feature-name
5. 🔁 Open a Pull Request       against the main branch
```

### 📝 Commit Message Convention

This project follows **Conventional Commits**:

```
feat:     ✨ A new feature
fix:      🐛 A bug fix
style:    🎨 UI/styling changes
refactor: ♻️  Code refactoring
docs:     📝 Documentation updates
test:     🧪 Adding or updating tests
chore:    🔧 Build process or tooling changes
```

### 🧹 Code Style

- **ESLint** + **Prettier** configured for both client and server
- Run `npm run lint` before committing
- Run `npm run format` to auto-format with Prettier

---

<div align="center">

## 🎓 EduVerse

**Built with ❤️ using the MERN Stack**

⚛️ React &nbsp;•&nbsp; 🟢 Node.js &nbsp;•&nbsp; 🍃 MongoDB &nbsp;•&nbsp; 🚂 Express
🎬 Framer Motion &nbsp;•&nbsp; 🎥 GSAP &nbsp;•&nbsp; 🎨 Tailwind CSS

---

*"The beautiful thing about learning is that no one can take it away from you."*
— **B.B. King** 📖

</div>
