# 🐾 Together App Server (Digital Animal Backend)

Welcome to the backend server of **Together App** (Digital Animal), a premium social, dating, and community platform. Built using **TypeScript**, **Node.js**, **Express**, and **Prisma ORM** with **MongoDB**, this server handles authentication, real-time chats, notifications, subscriptions, and financial transactions seamlessly.

---

## 🚀 Tech Stack

- **Runtime Environment:** [Node.js](https://nodejs.org/) (v18+)
- **Programming Language:** [TypeScript](https://www.typescriptlang.org/)
- **Web Framework:** [Express.js](https://expressjs.com/)
- **Database ORM:** [Prisma ORM](https://www.prisma.io/)
- **Database:** [MongoDB](https://www.mongodb.com/)
- **Real-Time Communication:** [Socket.io (WebSockets)](https://socket.io/)
- **Notification Engine:** [Firebase Admin SDK (FCM)](https://firebase.google.com/)
- **Payment Processing:** [Stripe API](https://stripe.com/)
- **Object Storage:** [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces/) & [Cloudinary](https://cloudinary.com/)
- **Process Manager:** [PM2](https://pm2.keymetrics.io/)

---

## ✨ Key Features

- **🔒 Advanced Auth System:** Register, Login, Change/Reset Password (via Nodemailer OTP links), Roles & Permissions, and Social Auth helpers.
- **💬 Real-Time Chat & WebSockets:** Direct messaging with persistent chat channels and real-time state synchronizations.
- **📸 Social Interactions:** Memories creation, Events management, Likes, Comments, Followers/Following, and Interest-based matching/discovery.
- **💰 Coins & Gifts Economy:** Purchase virtual coins, send dating gifts to matches, and redeem/manage gift cards.
- **💳 Subscriptions & Payments:** Integrated Stripe payments supporting checkout webhooks and recurring subscriptions.
- **🔔 Push Notifications:** Target user devices with push notifications using the Firebase Admin Cloud Messaging (FCM) engine.
- **🛡️ Content & Safety moderation:** Block/unblock users, report abusive content, and dedicated admin dashboard panels for managers.

---

## 📂 Project Directory Structure

```text
├── prisma/
│   └── schema.prisma         # Database models and configuration
├── src/
│   ├── app/
│   │   ├── db/               # DB seed and initialization scripts
│   │   ├── middlewares/      # Global error handlers, auth & validation gates
│   │   ├── modules/          # Business logic segregated by feature components
│   │   │   ├── admin/        # Admin, managers, coins, subscription modules
│   │   │   ├── Auth/         # Authentication and tokens logic
│   │   │   ├── chatFile/     # Chat controllers and routers
│   │   │   ├── follow/       # Follower relationship managers
│   │   │   ├── notification/ # Push notifications and Firebase setup
│   │   │   └── ...           # Profiles, Likes, Comments, Events, Payments
│   │   └── routes/           # Centralized API routes router
│   ├── config/               # Loaded environment variables index
│   ├── cron/                 # Scheduled background maintenance tasks
│   ├── errors/               # Custom ApiError patterns
│   ├── helpars/              # WebSockets, email templates & formatting helpers
│   ├── shared/               # Shared database client, Prisma instances
│   ├── app.ts                # Express application configurations
│   └── server.ts             # Application entrypoint & startup listener
├── ecosystem.config.js       # Production PM2 cluster configurations
├── tsconfig.json             # TypeScript compiler settings
└── vercel.json               # Serverless host configurations
```

---

## 🛠️ Getting Started

### 1. Prerequisites

Make sure you have node (v18+) and npm installed on your machine.

### 2. Installation

Clone the repository and install all required dependencies:

```bash
git clone https://github.com/kobirul5/together_app_server.git
cd digital-animal
npm install
```

### 3. Environment Variables Configuration

Copy the sample environment file to create your local `.env`:

```bash
cp .env.example .env
```

Open `.env` and fill in the values:
- **`DATABASE_URL`**: Your MongoDB connection URI.
- **`STRIPE_SECRET_KEY` & `STRIPE_WEBHOOK_SECRET`**: API keys for payments.
- **`DO_SPACE_ACCESS_KEY` & `DO_SPACE_SECRET_KEY`**: DigitalOcean Spaces bucket secrets.
- **`CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET`**: Media uploads API credentials.
- **`FIREBASE_*`**: Credentials extracted from your Firebase Admin SDK service account key JSON.

### 4. Prisma Setup

Synchronize your Prisma schema models with your MongoDB database:

```bash
npx prisma generate
```

### 5. Running the Server

#### Development Mode (with hot reloading)
```bash
npm run dev
```

#### Production Mode
Build the TypeScript files:
```bash
npm run build
```
Run the compiled server:
```bash
npm start
```

Or deploy to PM2 in clustering mode:
```bash
pm2 start ecosystem.config.js
```

---

## 🔗 Main API Endpoints Table

| Feature Area | Base URL Route | Details |
| :--- | :--- | :--- |
| **Authentication** | `/api/v1/auth` | User login, logout, password resets & credentials verification |
| **User Profiles** | `/api/v1/users` | User CRUD operations & profile managers |
| **Social Feeds** | `/api/v1/memories` | User posts, memories, image galleries, and updates |
| **Community Events** | `/api/v1/events` | Create, read, update, and delete local animal events |
| **Social Actions** | `/api/v1/likes` , `/api/v1/comment` | Like & Comment handlers |
| **User Connections** | `/api/v1/follow` , `/api/v1/block` | Follow/unfollow status, block/unblock lists |
| **Realtime Chat** | `/api/v1/chat` | Retrieve thread messages, start chats & history |
| **Match Discovery** | `/api/v1/find-by-interest` | Fetch other profiles matching common interest keys |
| **Virtual Store** | `/api/v1/gift` , `/api/v1/coins` | Send virtual gifts & manage coin wallet balances |
| **Payments** | `/api/v1/payment` | Stripe subscriptions checkout sessions & webhooks |
| **Notifications** | `/api/v1/notification` | Fetch user FCM notification push histories |
| **Admin Panel** | `/api/v1/admin` , `/api/v1/managers` | Superadmin controls, site management, coin price tags |

---

## 🛡️ License

This project is licensed under the **ISC License**. All rights reserved.
