# SmartTruck App - Lovable.dev Generation Prompt

Copy and paste this entire prompt into Lovable.dev to generate your SmartTruck prototype.

---

## PROJECT OVERVIEW

Build a **SmartTruck Booking & Dispatch System** - a full-stack platform with mobile and admin web interfaces for managing commercial truck bookings, real-time driver tracking, and job dispatch.

**Core Purpose:** Connect customers who need truck services with available drivers in real-time, with automated/semi-automated job dispatch and comprehensive admin management.

---

## USER ROLES & FEATURES

### 1. CUSTOMER APPLICATION (Mobile)

**Authentication:**
- Google Sign-In integration
- Email/Password signup with Firebase Auth
- Role-based access (customer)

**Key Screens & Features:**

**Dashboard**
- Quick booking button (prominent CTA)
- Recent bookings summary
- Current active shipment tracking
- Saved addresses for quick selection
- Profile summary

**Booking Flow**
- Select truck type (Small, Medium, Large)
- Origin location (with map selector or address input)
- Destination location (with map selector or address input)
- Shipment details (description, weight estimate, special handling)
- Date & time selection
- Real-time fare calculation based on distance and truck type
- Payment method selection
- Confirmation & booking submission

**Tracking Screen**
- Real-time driver location on map (live GPS)
- Driver details (name, rating, phone number, truck info)
- Estimated delivery time
- Current trip status
- Direct messaging with driver
- Stop/cancel booking option

**My Bookings Screen**
- List of all customer bookings (active, completed, cancelled)
- Status badges (Pending, Assigned, In Transit, Completed, Cancelled)
- Filter by status
- Click to view full booking details
- Reorder from previous bookings

**Payment Screen**
- Multiple payment methods (Card, UPI, Wallet, Cash on Delivery)
- Secure payment processing
- Payment history
- Invoice generation

**Profile Screen**
- User information (name, email, phone)
- Saved addresses management (add, edit, delete)
- Payment methods management
- Booking history
- Ratings and reviews received
- Edit profile

---

### 2. DRIVER APPLICATION (Mobile)

**Authentication:**
- Google Sign-In integration
- Email/Password signup with Firebase Auth
- Role-based access (driver)

**Key Screens & Features:**

**Driver Dashboard**
- Online/Offline toggle (prominently displayed)
- Driver stats (Today's trips, Active jobs, Completed, Ratings)
- Quick actions panel
- Assigned jobs queue
- Available pool jobs list
- Driver rating and reviews

**Jobs Screen**
- Pool jobs (available for acceptance)
- Assigned jobs (from automated dispatch)
- Job details: Origin, Destination, Customer info, Estimated fare
- Accept/Reject buttons for pool jobs
- Real-time notifications for new assignments
- Filter by job type or status

**Map Screen**
- Live GPS tracking
- Route guidance (Google Maps integration)
- Current location beacon
- Destination marker
- Navigation to pickup/delivery points
- Offline map support

**Trip/Active Job Screen**
- Current trip details
- Navigation controls
- Customer contact
- Live location sharing with customer
- Photo capture for before/after delivery
- Confirm pickup and delivery
- Trip completion with notes

**Driver Profile**
- Driver information (name, phone, email)
- Truck information (type, capacity, registration)
- Documents (license, insurance, registration)
- Rating and reviews from customers
- Earning summary
- Edit profile and truck details

---

### 3. ADMIN WEB DASHBOARD

**Authentication:**
- Admin login (email/password)
- Role-based access control
- Session management with logout

**Key Screens & Features:**

**Dashboard/Analytics**
- Key metrics: Total Users, Active Drivers, Completed Bookings, Revenue
- Charts: Bookings over time, Driver utilization, Revenue trends
- Real-time system status
- Quick links to urgent actions

**Users Management**
- List all users (customers and drivers)
- User details view (profile info, booking history)
- Status: Active, Inactive, Suspended
- Search and filter by role, status, location
- Ban/Unban user functionality
- View user activity logs

**Driver Management**
- List all drivers with status (online/offline)
- Driver details: Documents, truck info, ratings, reviews
- Approve/Reject driver applications
- Verify documents
- View driver earnings
- Assign trucks to drivers
- Block/Unblock drivers
- View location history

**Bookings Management**
- All bookings list with filters (status, date, customer, driver)
- Booking details with full trip information
- Booking status management: Assign driver manually if needed
- View and edit booking details
- Generate invoice/receipt
- Handle cancellations and disputes
- Refund management

**Dispatch Management**
- Manual job assignment interface
- Pool jobs view
- Driver availability map
- Batch operations (assign multiple jobs)
- Dispatch history logs
- Algorithm configuration (for automated dispatch)

**Pricing Management**
- Truck type pricing configuration
- Base fare and per-km rates
- Surge pricing rules
- Promotional discounts
- View pricing history

**Payments & Finance**
- All transactions list
- Payment methods configured
- Revenue reports
- Driver earnings breakdown
- Refunds and disputes
- Invoice generation

**Support & Reports**
- Customer support tickets
- Driver complaints
- Disputes management
- Generate business reports (PDF export)
- System logs and audit trail

**Settings**
- General app settings
- Business information
- Email configuration
- SMS/Notification templates
- API keys management
- Backup and maintenance

---

## DATABASE SCHEMA (Firebase Firestore)

### Collections Structure:

**users** (Collection)
```
- uid (Document ID) - Firebase Auth UID
- email
- phone
- fullName / name
- userRole: "customer" | "driver" | "admin"
- profileImage
- createdAt
- status: "active" | "inactive" | "suspended"
- lastActive
- address (for customers)
- assignedTruck (for drivers)
- rating: float
- reviewCount
- earnings (for drivers): { totalEarned, thisMonth, today }
```

**bookings** (Collection)
```
- bookingId (Document ID)
- customerId
- driverId (null until assigned)
- pickupLocation: { latitude, longitude, address, name }
- dropoffLocation: { latitude, longitude, address, name }
- truckType: "Small" | "Medium" | "Large"
- status: "pending" | "assigned" | "accepted" | "in_transit" | "completed" | "cancelled"
- estimatedFare
- finalFare
- distance
- createdAt
- scheduledTime
- pickupTime
- dropoffTime
- shipmentDetails
- paymentMethod
- paymentStatus: "pending" | "completed" | "failed"
- customerNotes
- driverNotes
- rating
- review
```

**drivers** (Subcollection under users for drivers)
```
- licenseNumber
- licenseExpiry
- insuranceNumber
- insuranceExpiry
- truckRegistration
- documents: { licenseImage, insuranceImage, registrationImage }
- isApproved: boolean
- approvedAt
- isOnline: boolean
- currentLocation: { latitude, longitude }
- locationUpdatedAt
- totalTrips
- totalEarnings
```

**trucks** (Collection)
```
- truckId (Document ID)
- type: "Small" | "Medium" | "Large"
- registrationNumber
- capacity
- assignedDriverId (or null if unassigned)
- status: "active" | "maintenance" | "inactive"
- lastServiceDate
- insuranceExpiry
```

**pricing** (Collection)
```
- truckType (Document ID): "Small Truck" | "Medium Truck" | "Large Truck"
- base: number
- perKm: number
- surgePricing: boolean
- surgeMultiplier: float
- lastUpdated
```

**transactions** (Collection)
```
- transactionId (Document ID)
- bookingId
- userId
- amount
- paymentMethod
- status: "pending" | "completed" | "failed" | "refunded"
- timestamp
- description
```

**supportTickets** (Collection)
```
- ticketId (Document ID)
- userId
- subject
- description
- status: "open" | "in_progress" | "resolved" | "closed"
- priority
- createdAt
- resolvedAt
- assignedTo (admin)
```

---

## KEY FEATURES & REQUIREMENTS

### Real-Time Functionality:
- Live driver GPS tracking (Firebase Realtime Database or Firestore)
- Real-time job notifications using Firebase Cloud Messaging (FCM)
- Automatic booking status updates
- Live customer notifications for driver acceptance/arrival

### Booking & Dispatch:
- Dynamic fare calculation based on distance and truck type
- Semi-automated dispatch (pool jobs + direct assignment)
- Distance calculation using Haversine formula
- Real-time driver availability matching
- Optimal route suggestion using Google Maps API

### Location Services:
- GPS tracking for drivers
- Map integration (Google Maps)
- Location history tracking
- Geofencing for pickup/dropoff confirmation

### Payment Integration:
- Support for multiple payment methods
- Secure payment processing (integrate payment gateway)
- Invoice generation and storage
- Refund management

### Image Handling:
- Profile picture upload
- Document upload (driver verification)
- Before/after delivery photos
- Image compression and optimization

### Notifications:
- Push notifications for new bookings
- Status update notifications
- Driver arrival notifications
- Payment confirmations
- Admin alerts for critical issues

---

## TECHNICAL STACK & INTEGRATIONS

**Backend:**
- Firebase Auth (authentication)
- Firebase Firestore (database)
- Firebase Storage (image storage)
- Firebase Cloud Functions (backend logic, automated dispatch)
- Firebase Cloud Messaging (FCM for push notifications)

**Frontend - Mobile:**
- Flutter (cross-platform iOS/Android)
- Google Maps SDK
- Geolocator plugin for GPS
- Image picker
- Firebase packages (flutter_firebase, cloud_firestore, firebase_auth)
- State management (Provider/Riverpod)

**Frontend - Admin Web:**
- React / React + TypeScript OR Vue.js
- Material UI / Ant Design for components
- Google Maps integration
- Firebase SDK
- Charts library (Chart.js / Apache ECharts)
- Redux / Vuex for state management

**External APIs:**
- Google Maps API (maps, geocoding, directions)
- Payment Gateway API (Stripe / Razorpay / PayPal)
- SMS API (Twilio / AWS SNS) for OTP and notifications
- Email service (Firebase Email / SendGrid)

---

## DESIGN & UI/UX REQUIREMENTS

### Color Scheme:
- Primary: Dark Blue/Black (#000000, #1a1a1a)
- Accent: Bright Blue or Orange
- Backgrounds: Light Gray (#F5F6FA)
- Status Colors: Green (completed), Yellow (pending), Red (cancelled)

### Key Design Principles:
- Clean, minimal interface
- Fast, intuitive navigation
- Large touch targets for mobile
- Real-time visual feedback
- Accessible text sizes and contrasts
- Dark mode support (optional)

### Mobile UX:
- Bottom navigation for main screens
- Floating action buttons for quick actions
- Card-based layouts for information
- Swipe gestures for navigation
- Pull-to-refresh for lists

### Web Admin UX:
- Sidebar navigation menu
- Tabbed interfaces for related sections
- Data tables with sorting/filtering
- Modal dialogs for detailed views
- Responsive design for different screen sizes

---

## SPECIFIC IMPLEMENTATION NOTES

### Driver Online Status:
- Toggle switches on dashboard to go online/offline
- When online, driver appears in available pool
- Only online drivers receive automated job dispatch
- Last location updated every 10-30 seconds when online

### Fare Calculation:
- Formula: `Base Fare + (Distance in KM × Per KM Rate)`
- Example: Small Truck = 200 + (10 km × 15) = 350
- Show estimated fare before booking confirmation
- Final fare locked after driver accepts job

### Dispatch Logic:
1. **Pool/Semi-Automated**: Show job to nearby available drivers, first to accept gets it
2. **Assigned**: Admin can manually assign specific driver
3. **Notifications**: Drivers get 30 second alert to accept before job moves to next driver
4. **Fallback**: If no driver accepts, stays in pool or escalates to admin

### Tracking & Completion:
- Automatic route tracking from pickup to dropoff
- Driver confirms pickup with photo/timestamp
- Customer sees real-time location updates
- Driver confirms dropoff with photo/notes
- System auto-completes after confirmation

### Document Verification (for drivers):
- License, Insurance, Registration required for approval
- Admin manually verifies documents
- Automatic expiry alerts (30 days before expiry)
- Documents stored securely in Firebase Storage

---

## DEPLOYMENT & HOSTING

- **Mobile**: Deploy to Google Play Store and Apple App Store
- **Admin Web**: Deploy to Firebase Hosting or Vercel/Netlify
- **Backend**: Firebase (serverless)

---

## ADDITIONAL FEATURES (FUTURE/OPTIONAL)

- Subscription plans for bulk bookings
- Rating and review system
- Referral program
- Customer loyalty rewards
- Driver performance metrics
- Automated invoice generation and email
- SMS notifications for status updates
- Emergency support chat
- Route optimization using AI
- Time slots for booking

---

## SUCCESS CRITERIA

✅ Users can sign up, login, and set profile
✅ Customers can book trucks with real-time fare calculation
✅ Drivers can accept/reject jobs and track current trip
✅ Real-time GPS tracking visible to customers
✅ Admin can manage all users, bookings, and pricing
✅ Payment processing works end-to-end
✅ Push notifications sent for key events
✅ Responsive design works on mobile and web
✅ All data persists in Firebase Firestore
✅ Admin dashboard shows accurate analytics

---

## NOTES FOR LOVABLE.DEV

- Prioritize core booking and tracking flows first
- Use Firebase as backend (already configured)
- Ensure real-time updates work smoothly
- Mobile-first design approach
- Clean, scalable code architecture
- Ready for production deployment
