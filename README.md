# HotelApp

A mobile restaurant management application built with React Native and Expo. HotelApp gives restaurant owners a single interface to manage their menu, track orders in real time, and monitor customer reviews -- all from their phone.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the App](#running-the-app)
- [Scripts](#scripts)
- [Database Schema](#database-schema)
- [License](#license)

## Features

### Authentication
- Email and password signup with a three-step wizard (account, restaurant info, operating hours)
- Persistent login sessions via AsyncStorage

### Dashboard
- Real-time statistics: total orders, completed, pending, and revenue
- Today's orders at a glance
- Restaurant open/closed status based on configured operating hours

### Menu Management
- Add, edit, and delete menu items with name, price, category, and veg/non-veg classification
- Toggle item availability
- Upload item images to Firebase Storage
- AI-powered menu extraction: photograph a physical menu and let Google Gemini parse items automatically

### Order Management
- Live order feed using Firestore real-time listeners
- Audio alerts and haptic feedback for incoming orders
- Order status progression: pending, confirmed, preparing, ready, completed, cancelled
- Payment status tracking: pending, paid, failed
- Daily revenue and order count statistics

### Reviews and Ratings
- View customer reviews with star ratings
- Filter by rating
- Review analytics: average rating, total count, and rating distribution

### Settings
- Update restaurant name, description, phone, address, and cuisines
- Change the restaurant hero image
- Configure operating hours for each day of the week

## Tech Stack

| Layer          | Technology                                      |
| -------------- | ----------------------------------------------- |
| Framework      | React Native 0.81 with Expo 54                  |
| Language       | TypeScript                                      |
| Navigation     | Expo Router                                     |
| Database       | Cloud Firestore                                 |
| Authentication | Firebase Authentication                         |
| File Storage   | Firebase Storage                                |
| AI Integration | Google Gemini 2.5 Flash (menu extraction)       |
| Fonts          | Inter (via @expo-google-fonts)                  |

## Project Structure

```
hotelapp/
├── app/                        # Screens (Expo Router file-based routing)
│   ├── (tabs)/                 # Main tab screens
│   │   ├── index.tsx           # Dashboard
│   │   ├── menu.tsx            # Menu management
│   │   ├── orders.tsx          # Orders list (real-time)
│   │   ├── reviews.tsx         # Reviews and ratings
│   │   └── _layout.tsx         # Tab navigation layout
│   ├── login.tsx               # Login screen
│   ├── signup.tsx              # Multi-step signup
│   ├── settings.tsx            # Restaurant settings
│   ├── add-item.tsx            # Add a menu item
│   ├── smart-menu.tsx          # AI menu extraction
│   ├── edit-item/[id].tsx      # Edit a menu item
│   ├── order/[id].tsx          # Order detail
│   └── _layout.tsx             # Root layout with auth provider
├── components/                 # Reusable UI components
│   ├── ui/                     # Base components (Button, Input, TimePicker, Skeleton)
│   ├── menu/                   # Menu-specific components
│   └── orders/                 # Order-specific components
├── services/                   # Backend integration
│   ├── firebase.ts             # Firebase initialization
│   ├── firestore.ts            # Firestore CRUD operations
│   ├── orders.ts               # Order queries and real-time subscriptions
│   ├── reviews.ts              # Review retrieval and analytics
│   ├── menuExtractor.ts        # Gemini AI menu extraction
│   └── storage.ts              # Firebase Storage uploads
├── contexts/                   # React context providers
│   └── AuthContext.tsx          # Authentication state
├── constants/                  # Design tokens
│   ├── colors.ts               # Color palette
│   └── typography.ts           # Font styles
├── tests/                      # Test and seed scripts
├── assets/                     # App icons and splash images
├── app.json                    # Expo configuration
├── tsconfig.json               # TypeScript configuration
└── package.json                # Dependencies and scripts
```

## Prerequisites

- Node.js (v18 or later recommended)
- npm or Yarn
- Expo CLI (`npx expo` or install globally with `npm install -g expo-cli`)
- A Firebase project with Firestore, Authentication, and Storage enabled
- A Google Gemini API key (for the smart menu feature)

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/pranav-dp/hotelapp.git
   cd hotelapp
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env.local` file in the project root and add the required environment variables (see below).

4. Start the development server:

   ```bash
   npx expo start
   ```

## Environment Variables

Create a `.env.local` file with the following keys. All values come from your Firebase project settings and Google AI Studio.

```
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
EXPO_PUBLIC_GEMINI_API_KEY=
```

## Running the App

```bash
# Start the Expo development server
npx expo start

# Run on Android (emulator or connected device)
npm run android

# Run on iOS (simulator, macOS only)
npm run ios

# Run in a web browser
npm run web
```

## Scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm start`       | Start the Expo development server    |
| `npm run android` | Launch on Android                    |
| `npm run ios`     | Launch on iOS                        |
| `npm run web`     | Launch in a web browser              |
| `npm run lint`    | Run the linter                       |
| `npm test`       | Run tests                            |

## Database Schema

The application uses three top-level Firestore collections.

### restaurants

| Field          | Type     | Description                              |
| -------------- | -------- | ---------------------------------------- |
| name           | string   | Restaurant name                          |
| description    | string   | Short description                        |
| ownerId        | string   | Firebase Auth UID of the owner           |
| phone          | string   | Contact number                           |
| address        | string   | Physical address                         |
| cuisines       | string[] | List of cuisine types                    |
| heroImage      | string   | URL of the main restaurant image         |
| operatingHours | map      | Operating hours keyed by day of the week |
| menu           | array    | Array of MenuItem objects (see below)    |
| createdAt      | timestamp| Document creation time                   |
| updatedAt      | timestamp| Last modification time                   |

Each entry in the `menu` array:

| Field       | Type    | Description                    |
| ----------- | ------- | ------------------------------ |
| id          | string  | Unique item identifier         |
| name        | string  | Item name                      |
| description | string  | Item description               |
| price       | number  | Price in local currency        |
| category    | string  | Category (e.g., Appetizers)    |
| isVeg       | boolean | Vegetarian flag                |
| isAvailable | boolean | Currently available for order  |
| image       | string  | URL of the item image          |

### orders

| Field          | Type      | Description                                                       |
| -------------- | --------- | ----------------------------------------------------------------- |
| orderNumber    | string    | Human-readable order number                                       |
| restaurantId   | string    | Reference to the restaurant                                       |
| customerId     | string    | Customer identifier                                               |
| customerName   | string    | Customer display name                                             |
| customerEmail  | string    | Customer email                                                    |
| customerPhone  | string    | Customer phone number                                             |
| items          | array     | Array of ordered items (id, name, price, quantity, isVeg)         |
| totalAmount    | number    | Order total                                                       |
| status         | string    | pending, confirmed, preparing, ready, completed, or cancelled     |
| paymentStatus  | string    | pending, paid, or failed                                          |
| createdAt      | timestamp | Order placement time                                              |
| updatedAt      | timestamp | Last status change time                                           |

### reviews

| Field          | Type      | Description                          |
| -------------- | --------- | ------------------------------------ |
| orderId        | string    | Reference to the reviewed order      |
| orderNumber    | string    | Human-readable order number          |
| customerId     | string    | Reviewer identifier                  |
| customerName   | string    | Reviewer display name                |
| restaurantId   | string    | Reference to the restaurant          |
| rating         | number    | Rating from 1 to 5                   |
| description    | string    | Review text                          |
| photoUrl       | string    | Optional photo attached to review    |
| items          | array     | Items that were part of the order    |
| createdAt      | timestamp | Review submission time               |

## License

This project does not currently specify a license. Contact the repository owner for usage terms.
