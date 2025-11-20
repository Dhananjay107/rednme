# 🏥 Hospital-Pharmacy Ecosystem

A unified digital ecosystem connecting Hospitals, Doctors, Pharmacies, Distributors, and Patients through a centralized management platform with real-time communication capabilities.

---

## 📋 Table of Contents

- [System Overview](#system-overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Features](#features)
- [Business Workflows](#business-workflows)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)

---

## 🎯 System Overview

The Hospital-Pharmacy Ecosystem is a comprehensive platform that integrates multiple stakeholders in the healthcare and pharmaceutical supply chain:

- **Super Admin Portal** - Centralized control and management
- **Doctor Mobile App** - Appointment management, patient records, e-prescriptions
- **Hospital Pharmacy System** - Inventory, billing, prescription fulfillment
- **Distributor System** - Order processing, delivery tracking, stock management
- **Patient Mobile App** - Appointments, medical records, prescription purchase, delivery tracking

All components are interconnected through a **centralized backend API** with **real-time Socket.IO communication** and **microservice-ready architecture**.

---

## 🏗️ Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Super Admin Portal                        │
│                  (Next.js Web Application)                   │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        │ HTTP/WebSocket
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              Backend API Gateway (Express.js)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   User   │  │Appointment│  │Prescription│ │Inventory│   │
│  │ Service  │  │  Service  │  │  Service  │ │ Service  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Finance  │  │Distributor│  │  Order   │ │  Master  │   │
│  │ Service  │  │  Service  │  │ Service  │ │ Service  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                              │
│              Socket.IO Server (Real-time Events)             │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        │               │               │
┌───────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
│   MongoDB    │ │    Redis    │ │   Socket    │
│  Database    │ │   Cache     │ │   Clients   │
└──────────────┘ └─────────────┘ └─────────────┘
        │
        │
┌───────▼──────────────────────────────────────────┐
│         Mobile Applications (React Native)        │
│  ┌──────────────┐          ┌──────────────┐     │
│  │ Doctor App   │          │ Patient App  │     │
│  └──────────────┘          └──────────────┘     │
└──────────────────────────────────────────────────┘
```

### Data Flow Architecture

```
Doctor ↔ Hospital ↔ Pharmacy ↔ Distributor
   │        │          │            │
   └────────┴──────────┴────────────┘
              │
         Patient App
              │
         Super Admin
```

---

## 📁 Project Structure

```
Admin page/
├── admin/                    # Super Admin Portal (Next.js)
│   ├── pages/
│   │   ├── index.tsx         # Login page
│   │   ├── dashboard.tsx      # Main dashboard
│   │   ├── master.tsx         # Hospitals, Pharmacies, Distributors management
│   │   ├── pharmacy.tsx       # Pharmacy panel
│   │   ├── inventory.tsx      # Inventory & stock management
│   │   ├── distributors.tsx   # Distributor orders
│   │   ├── finance.tsx         # Finance dashboard
│   │   └── activities.tsx     # Live activities monitoring
│   ├── styles/
│   └── package.json
│
├── backend/                   # Backend API (Express.js + TypeScript)
│   └── src/
│       ├── index.ts           # Server entry point
│       ├── config.ts         # Configuration
│       ├── routes.ts         # Route registration
│       ├── user/             # User management
│       ├── appointment/      # Appointment management
│       ├── prescription/     # Prescription management
│       ├── inventory/        # Inventory management
│       ├── distributor/      # Distributor order management
│       ├── finance/          # Finance & reporting
│       ├── master/           # Master data (Hospitals, Pharmacies, Distributors)
│       ├── order/            # Patient orders
│       ├── patient/          # Patient records
│       ├── notifications/   # Notification system
│       ├── activity/        # Activity logging
│       ├── audit/           # Audit trail
│       └── shared/
│           └── middleware/   # Auth, error handling, audit
│
└── mobile/                   # Mobile Application (React Native + Expo)
    └── src/
        ├── screens/
        │   ├── AuthScreen.tsx
        │   ├── doctor/
        │   │   ├── DoctorTabs.tsx
        │   │   ├── DoctorDashboardScreen.tsx
        │   │   ├── AppointmentsScreen.tsx
        │   │   ├── PatientRecordsScreen.tsx
        │   │   └── PrescriptionScreen.tsx
        │   └── patient/
        │       ├── PatientTabs.tsx
        │       ├── PatientDashboardScreen.tsx
        │       ├── BookAppointmentScreen.tsx
        │       ├── PrescriptionsScreen.tsx
        │       └── OrderTrackingScreen.tsx
        └── utils/
            ├── socket.ts      # Socket.IO client
            └── storage.ts     # AsyncStorage utilities
```

---

## ✨ Features

### 🎛️ Super Admin Portal

| Feature Category | Key Features |
|-----------------|--------------|
| **User & Role Management** | Add/assign/remove doctors, pharmacies, hospitals, distributors with role-based access control |
| **Access Control** | Dynamic RBAC (Role-Based Access Control) engine with granular permissions |
| **Finance Dashboard** | Profit & Loss reports (hospital-wise, unit-wise, time-wise) |
| **Inventory Oversight** | Monitor stock levels across all pharmacies in real-time |
| **Service Pricing Control** | Manage consultation fees, delivery charges, discounts, subscription rules |
| **Analytics & Monitoring** | System KPIs, monthly trends, drug usage insights, live activity feed |
| **Master Data Management** | Centralized management of hospitals, pharmacies, and distributors |

### 👨‍⚕️ Doctor Mobile App

| Feature | Description |
|---------|-------------|
| **Online Appointments** | View, approve, reschedule, and cancel appointments with real-time notifications |
| **Patient Medical Records** | Access complete patient history including diagnosis, allergies, hospitalization records |
| **Voice Prescription Entry** | Speech-to-text recognition for auto-generated digital prescriptions |
| **Pharmacy Prescription Sync** | Instantly send prescriptions to assigned hospital pharmacy |
| **Video Consultation** | Optional telehealth sessions (infrastructure ready) |
| **Real-time Updates** | Socket.IO integration for instant appointment and prescription updates |

### 🏥 Hospital Pharmacy System

| Feature | Description |
|---------|-------------|
| **Inventory & Stock Management** | Manage item batches, expiry dates, suppliers with automated alerts |
| **Prescription Processing** | Fetch prescriptions → fulfill → billing workflow |
| **Out-of-Stock Alerts** | Auto-notify distributor and Super Admin when stock reaches threshold |
| **Delivery Tracking** | Logistics management for in/out hospital deliveries |
| **Analytics** | Sales reports, stock movement analysis, revenue tracking |
| **Real-time Stock Updates** | Live inventory synchronization across the system |

### 🚚 Distributor System

| Feature | Description |
|---------|-------------|
| **Order Management** | Receive orders from pharmacies → accept → dispatch → track |
| **Delivery Fleet Tracking** | Assign deliveries, live status updates, proof of delivery |
| **Inventory Module** | Manage distributor warehouse stock levels |
| **Auto Notifications** | Automatic alerts when pharmacy stock reaches reorder threshold |
| **Order History** | Complete order tracking and history management |

### 👤 Patient Mobile App

| Feature | Description |
|---------|-------------|
| **Book Appointments** | Select doctor → schedule time → receive SMS/WhatsApp reminders (1 hour before) |
| **Reschedule Appointments** | Easy appointment rescheduling with real-time availability |
| **E-Prescription & Records** | Download and view prescriptions and medical reports |
| **Track Order Delivery** | Real-time delivery status tracking of pharmacy orders |
| **Medical History** | Access complete medical history and previous prescriptions |
| **Notifications** | Push notifications for appointments, prescriptions, and order updates |

---

## 🔄 Business Workflows

### 1. Appointment → Consultation → Prescription Flow

```mermaid
sequenceDiagram
    participant P as Patient
    participant D as Doctor
    participant H as Hospital
    participant PH as Pharmacy
    participant S as System

    P->>S: Book Appointment
    S->>P: SMS/WhatsApp Reminder (1hr before)
    P->>H: Attend Appointment (Physical/Video)
    D->>S: Generate Prescription (Voice/Manual)
    S->>PH: Auto-sync Prescription
    P->>PH: Order Medicine (Walk-in/Delivery)
    PH->>P: Fulfill Order
    S->>P: Delivery Tracking Updates
```

**Step-by-Step Process:**

1. **Patient books consultation** via mobile app
2. **System sends notification** (SMS/WhatsApp) 1 hour before scheduled time
3. **Patient can reschedule** if needed
4. **Doctor accepts and completes visit** (physical or video consultation)
5. **Doctor generates digital prescription** using voice support or manual entry
6. **Prescription automatically syncs** to hospital pharmacy system
7. **Patient orders medicine** (walk-in or delivery)
8. **Pharmacy fulfills order** and updates delivery status
9. **Real-time tracking** available to patient

### 2. Out-of-Stock → Distributor Notification Flow

```mermaid
sequenceDiagram
    participant PH as Pharmacy
    participant S as System
    participant D as Distributor
    participant SA as Super Admin

    PH->>S: Stock Update / Low Stock Detected
    S->>D: Auto Alert (Threshold Reached)
    S->>SA: Notification to Super Admin
    D->>S: Accept Order
    D->>S: Dispatch Delivery
    S->>PH: Delivery Tracking
    PH->>S: Stock Updated
    S->>SA: Inventory Status Updated
```

**Step-by-Step Process:**

1. **Pharmacy updates stock** or system detects low stock automatically
2. **Auto alert sent** to Distributor system when threshold is reached
3. **Super Admin notified** for oversight
4. **Distributor accepts order** and dispatches delivery
5. **Tracking visible** to Pharmacy and Super Admin in real-time
6. **Stock updated** upon delivery confirmation

### 3. Unified Financial Flow

```mermaid
flowchart TD
    A[Revenue Sources] --> B[Consultation Fees]
    A --> C[Medicine Sales]
    A --> D[Delivery Charges]
    
    E[Cost Centers] --> F[Purchases]
    E --> G[Delivery Costs]
    E --> H[Expiry Losses]
    E --> I[Doctor Commission]
    E --> J[Discounts]
    
    B --> K[Financial Reports]
    C --> K
    D --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    
    K --> L[Hospital Wise Reports]
    K --> M[Business Unit Wise Reports]
    K --> N[Time Wise Reports]
    
    L --> O[Daily/Monthly/Yearly]
    M --> O
    N --> O
```

**Financial Tracking Includes:**

- **Revenue Sources:**
  - Consultation fees
  - Medicine sales
  - Delivery charges
  - Subscription fees

- **Cost Centers:**
  - Purchases from distributors
  - Delivery costs
  - Expiry losses
  - Doctor commissions
  - Discounts and promotions

- **Report Types:**
  - **Hospital Wise:** Individual hospital performance
  - **Business Unit Wise:** Doctors, Pharmacy, Distributors separately
  - **Time Wise:** Daily, Monthly, Yearly breakdowns

### 4. Real-time Communication Flow

```mermaid
graph LR
    A[Backend Socket.IO Server] --> B[Super Admin Portal]
    A --> C[Doctor App]
    A --> D[Patient App]
    A --> E[Pharmacy System]
    A --> F[Distributor System]
    
    B -.->|Live Activities| A
    C -.->|Appointment Updates| A
    D -.->|Order Status| A
    E -.->|Stock Alerts| A
    F -.->|Delivery Updates| A
```

**Real-time Events:**

- Appointment status changes
- Prescription generation
- Stock level alerts
- Order status updates
- Delivery tracking
- System activities

---

## 🛠️ Technology Stack

### Frontend

- **Super Admin Portal:**
  - Next.js 16.0.3 (Pages Router)
  - React 19.2.0
  - TypeScript 5
  - Tailwind CSS 4
  - Socket.IO Client 4.7.5
  - React Hot Toast 2.4.1

- **Mobile Applications:**
  - React Native 0.76.9
  - Expo ~52.0.0
  - React Navigation 7
  - Socket.IO Client 4.7.5
  - Expo Speech ~13.0.0 (Voice prescription)
  - React Native Toast Message 2.2.1

### Backend

- **Runtime:** Node.js
- **Framework:** Express.js 4.21.2
- **Language:** TypeScript 5.6.3
- **Database:** MongoDB 8.8.0 (Mongoose)
- **Cache:** Redis 4.7.0
- **Real-time:** Socket.IO 4.7.5
- **Authentication:** JWT (jsonwebtoken 9.0.2)
- **Security:** bcryptjs 2.4.3
- **Logging:** Morgan 1.10.0

### Infrastructure

- **Database:** MongoDB Atlas (Cloud) / Local MongoDB
- **API Gateway:** Express.js with modular routes
- **Real-time Communication:** Socket.IO WebSocket server
- **File Storage:** (To be configured based on requirements)

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- MongoDB (local or Atlas connection string)
- Redis (optional, for caching)
- Expo CLI (for mobile development)

### Installation

#### 1. Clone the Repository

```bash
git clone <repository-url>
cd "Admin page"
```

#### 2. Backend Setup

```bash
cd backend
npm install

# Create .env file
cat > .env << EOF
PORT=4000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
EOF

# Start development server
npm run dev
```

The backend will run on `http://localhost:4000`

#### 3. Admin Portal Setup

```bash
cd admin
npm install

# Create .env.local file (if needed)
# API_BASE=http://localhost:4000

# Start development server
npm run dev
```

The admin portal will run on `http://localhost:3000`

#### 4. Mobile App Setup

```bash
cd mobile
npm install

# Start Expo development server
npm start

# For iOS
npm run ios

# For Android
npm run android

# For Web
npm run web
```

### Initial Setup

1. **Create Super Admin User:**

   Use the signup page at `/signup` or create directly via API:

   ```bash
   curl -X POST http://localhost:4000/api/users/signup \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Super Admin",
       "email": "admin@hospital.com",
       "password": "admin123",
       "role": "SUPER_ADMIN"
     }'
   ```

2. **Login to Admin Portal:**

   - Navigate to `http://localhost:3000`
   - Use Super Admin credentials
   - Start managing hospitals, pharmacies, and users

3. **Configure Mobile App:**

   - Update API base URL in mobile app configuration
   - Test authentication flow
   - Verify Socket.IO connection

---

## 📡 API Documentation

### Base URL

```
http://localhost:4000/api
```

### Authentication

Most endpoints require JWT authentication. Include the token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

### API Endpoints

#### User Management

- `POST /api/users/signup` - Create new user
- `POST /api/users/login` - User authentication
- `GET /api/users` - Get all users (Admin only)
- `GET /api/users/:id` - Get user by ID
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

#### Appointments

- `GET /api/appointments` - Get all appointments (filtered by role)
- `GET /api/appointments/:id` - Get appointment by ID
- `POST /api/appointments` - Create new appointment
- `PUT /api/appointments/:id` - Update appointment
- `PUT /api/appointments/:id/status` - Update appointment status

#### Prescriptions

- `GET /api/prescriptions` - Get prescriptions
- `GET /api/prescriptions/:id` - Get prescription by ID
- `POST /api/prescriptions` - Create prescription
- `PUT /api/prescriptions/:id` - Update prescription

#### Inventory

- `GET /api/inventory` - Get inventory items
- `GET /api/inventory/:id` - Get inventory item by ID
- `POST /api/inventory` - Add inventory item
- `PUT /api/inventory/:id` - Update inventory
- `DELETE /api/inventory/:id` - Delete inventory item

#### Master Data

- `GET /api/master/hospitals` - Get all hospitals
- `POST /api/master/hospitals` - Create hospital
- `GET /api/master/pharmacies` - Get all pharmacies
- `POST /api/master/pharmacies` - Create pharmacy
- `GET /api/master/distributors` - Get all distributors
- `POST /api/master/distributors` - Create distributor

#### Finance

- `GET /api/finance/reports` - Get financial reports
- `GET /api/finance/reports/hospital/:id` - Hospital-wise reports
- `GET /api/finance/reports/unit/:type` - Unit-wise reports
- `GET /api/finance/reports/time` - Time-based reports

#### Orders

- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create order
- `PUT /api/orders/:id` - Update order status

#### Distributor Orders

- `GET /api/distributor-orders` - Get distributor orders
- `POST /api/distributor-orders` - Create distributor order
- `PUT /api/distributor-orders/:id` - Update order status

#### Notifications

- `GET /api/notifications` - Get notifications
- `POST /api/notifications` - Create notification
- `PUT /api/notifications/:id/read` - Mark as read

#### Activities

- `GET /api/activities` - Get system activities
- WebSocket events for real-time activity updates

### Socket.IO Events

**Client → Server:**

- `connect` - Establish connection
- `disconnect` - Disconnect from server

**Server → Client:**

- `appointment:update` - Appointment status changed
- `prescription:new` - New prescription created
- `inventory:alert` - Low stock alert
- `order:update` - Order status updated
- `activity:new` - New system activity

---

## 🔐 Environment Variables

### Backend (.env)

```env
# Server Configuration
PORT=4000

# Database
MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/dbname

# JWT Secret
JWT_SECRET=your_secret_key_here

# Redis (Optional)
REDIS_URL=redis://localhost:6379

# SMS/WhatsApp Gateway (Optional)
SMS_API_KEY=your_sms_api_key
SMS_API_URL=https://api.smsprovider.com

# Email Service (Optional)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

### Admin Portal (.env.local)

```env
# API Base URL
NEXT_PUBLIC_API_BASE=http://localhost:4000

# Socket.IO URL
NEXT_PUBLIC_SOCKET_URL=http://localhost:4000
```

### Mobile App

Update API configuration in `src/utils/socket.ts` and API calls:

```typescript
const API_BASE = 'http://localhost:4000';
const SOCKET_URL = 'http://localhost:4000';
```

For production, use environment variables or configuration files.

---

## 🚢 Deployment

### Backend Deployment

1. **Build the project:**

   ```bash
   cd backend
   npm run build
   ```

2. **Set environment variables** on your hosting platform

3. **Start the server:**

   ```bash
   npm start
   ```

**Recommended Platforms:**
- Heroku
- AWS EC2/Elastic Beanstalk
- DigitalOcean
- Railway
- Render

### Admin Portal Deployment

1. **Build the project:**

   ```bash
   cd admin
   npm run build
   ```

2. **Start production server:**

   ```bash
   npm start
   ```

**Recommended Platforms:**
- Vercel (Recommended for Next.js)
- Netlify
- AWS Amplify
- Railway

### Mobile App Deployment

1. **Build for production:**

   ```bash
   cd mobile
   
   # For Android
   expo build:android
   
   # For iOS
   expo build:ios
   ```

2. **Or use EAS Build:**

   ```bash
   eas build --platform android
   eas build --platform ios
   ```

3. **Submit to app stores:**
   - Google Play Store (Android)
   - Apple App Store (iOS)

---

## 🔒 Security Considerations

- **JWT Authentication:** All API endpoints protected with JWT tokens
- **Password Hashing:** bcryptjs for secure password storage
- **Role-Based Access Control:** Granular permissions per role
- **Audit Logging:** All critical operations logged
- **CORS Configuration:** Configured for secure cross-origin requests
- **Input Validation:** Server-side validation on all inputs
- **HTTPS:** Use HTTPS in production
- **Environment Variables:** Never commit secrets to version control

---

## 📊 Database Schema Overview

### Core Entities

- **Users:** Super Admin, Hospital Admin, Doctor, Pharmacy Staff, Distributor, Patient
- **Hospitals:** Hospital information and settings
- **Pharmacies:** Pharmacy details linked to hospitals
- **Distributors:** Distributor information
- **Appointments:** Patient-doctor appointments
- **Prescriptions:** Digital prescriptions with medicine details
- **Inventory:** Stock management with batches and expiry
- **Orders:** Patient orders for medicines
- **Distributor Orders:** Orders from pharmacies to distributors
- **Finance:** Financial transactions and reports
- **Patient Records:** Medical history and records
- **Notifications:** System notifications
- **Activities:** Audit trail and activity logs

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is proprietary software. All rights reserved.

---

## 📞 Support

For support and queries:
- Create an issue in the repository
- Contact the development team

---

## 🗺️ Roadmap

### Planned Features

- [ ] Video consultation integration
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Offline mode for mobile apps
- [ ] Advanced reporting and exports
- [ ] Integration with external pharmacy systems
- [ ] AI-powered prescription suggestions
- [ ] Automated inventory optimization

---

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [Expo Documentation](https://docs.expo.dev/)
- [Socket.IO Documentation](https://socket.io/docs/v4/)
- [MongoDB Documentation](https://docs.mongodb.com/)

---

**Built with ❤️ for Healthcare Management**

