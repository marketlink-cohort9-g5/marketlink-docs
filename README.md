# MarketLink 

Bringing the Market to you in One Tap 

## About the Project 

MarketLink is a digital marketplace designed to connect wholesalers and retailers. It helps retailers find wholesalers, compare product prices, place orders and arrange delivery without leaving their shops.

The platform aims to make the buying and selling process easier, faster and more efficient.

## Project Objectives 

The purpose of MarketLink is to:

- Connect retailers with wholesalers.
- Make product prices easier to compare.
- Simplify product ordering.
- Reduce the time and effort spent on restocking.
- Improve product delivery and order management.
- Help wholesalers reach more customers.

## Target Users

- **Wholesaler:** Businesses that sell products in bulk.
- **Retailer:** Shop owners who purchases goods from wholesalers for resale.
- **Admin:** Individuals responsible for managing, monitoring, and overseeing activities.

## Key Features

### User Registration and Authentication
- Registration and sign-in using a phone number or email with OTP verification.
- Role-based access for retailers, wholesalers and administrators.
- Retailer and wholesaler profile management.

### Wholesaler Verification
- Wholesalers can submit their store details and verification information.
- Administrators can review, approve or reject wholesaler verification submissions.

### Product Catalogue and Management
- A shared product catalogue containing standard product names, brands, categories and pack sizes.
- Wholesalers can create product listings and update prices, stock availability and minimum order quantities (MOQ).

### Product Search and Price Comparison
- Retailers can search for products by name, brand or category.
- Retailers can compare wholesaler listings based on price, pack size, stock availability and minimum order quantity.

### Cart and Order Management
- Retailers can add products from one wholesaler to a cart and place restock orders.
- Minimum order quantity validation before order submission.
- Wholesalers can receive, accept and manage incoming orders.
- Retailers can view order details, order status updates and order history.

### Payment Options
- Pay on Pickup and Bank Transfer payment options.
- Retailers can upload bank-transfer payment receipts for wholesaler review.
- Wholesalers can review and confirm payment or receipt according to the agreed process.

### Partial Order Fulfilment
- Wholesalers can propose reduced quantities when some ordered products are unavailable.
- The system recalculates the order total and notifies the retailer.
- Retailers can accept the revised order or cancel it.

### Pickup and Delivery
- Retailers can choose between pickup and wholesaler-arranged delivery.
- Wholesalers coordinate delivery arrangements and order fulfilment.

### Order Notifications and Tracking
- Notifications for important order events, cancellations and partial-fulfilment decisions.
- Retailers and wholesalers can view relevant order status updates.

### Admin Management
- Administrators can manage shared product catalogue information.
- Administrators can review wholesaler verification submissions and reported platform issues.

## Technology Stack 

### Frontend 

- HTML.
- Tailwind CSS.
- JavaScript.

### Backend

- Node.js.
- Express.js.
- MongoDB.
- Mongoose.

### Mobile 

- TypeScript
- React Native
- Expo
- Expo Router
- React Native Components
- React
- React Native Reanimated
- Expo Image
- Expo Document Picker

## Development Tools
- Visual Studio Code
- Git
- GitHub
- ESLint
- Expo Go

## Installation and Setup

This section provides instructions for installing, configuring, and running the MarketLink application locally.

### Backend Setup 

#### Prerequisites

Before setting up the backend, ensure the following software and tools are installed:

- **Node.js:** v18.x or higher (LTS version recommended).
- **npm:** v9.x or higher (included with Node.js).
- **MongoDB Atlas:** A cloud database account.
- **Git:** Required for cloning the repository.

#### Installation 

1. Clone the backend repository:
   git clone <backend-repository-url>

2. Navigate to the project directory:
   cd <backend-project-directory>

3. Install the project dependencies:
   npm install

#### Environment Configuration

Create a .env file in the root directory of the backend project. You can use the .env.example file as a reference.

Add the following environment variables:

- PORT=5000
- NODE_ENV=development
- MONGO_URI=your_mongodb_atlas_connection_string_here

Note: Replace the MongoDB placeholder with your actual MongoDB Atlas connection string. Do not upload or commit your .env file to GitHub, as it contains sensitive configuration information.

#### Data Setup

MarketLink uses MongoDB Atlas for database management.

Follow these steps to configure the database:

1. Create a free account on MongoDB Atlas.
2. Create a new cluster (the free tier is sufficient for development).
3. Under Network Access, allow access from your current IP address.
4. Under Database Access, create a database user with a username and password.
5. Select Connect, choose Drivers, and copy the MongoDB connection string.
6. Add the connection string to the MONGO_URI variable in your .env file.
7. Add the database name marketlink to the connection string before the query parameters (?).

Example:

**MONGO_URI=mongodb+srv://user:password@cluster0.abcde.mongodb.net/marketlink?retryWrites=true&w=majority**

**Security Note:** Avoid using 0.0.0.0/0 for unrestricted network access except when temporarily necessary for development. Restrict database access to trusted IP addresses whenever possible.
#### Running the Backend

To start the backend development server, run:

npm run dev

Alternatively, you can start the server directly using:

node src/server.js

The backend server will run locally at:

http://localhost:5000

#### API Health Check 

To confirm that the backend server is running, send a GET request to:

http://localhost:5000/api/v1/health

A successful response confirms that the health-check endpoint is accessible.

### Frontend Setup 

#### Prerequisites 

Before setting up the frontend, ensure the following software and tools are installed:

- Node.js: v18.0.0 or higher (includes npm v9.0.0 or higher).
- Git: v2.40.0 or higher.
- Code Editor: Visual Studio Code (recommended).
- Live Server Extension: Ritwick Dey's Live Server extension for Visual Studio Code.
- Web Browser: A modern browser such as Google Chrome, Microsoft Edge, Firefox, or Safari.

#### Installation 

1. Clone the frontend repository:
   git clone <frontend-repository-url>

2. Navigate into the project directory:
   cd marketlink-frontend

3. Install the project dependencies:
   npm install

**Note:** Run this command if the project contains a package.json file. If the project uses the standalone Tailwind CLI or precompiled CSS without npm dependencies, this step may not be required.

#### Running the Frontend Locally

MarketLink uses static HTML, Vanilla JavaScript, and Tailwind CSS. Follow these steps during development:

##### Step 1: Start the Tailwind CSS watcher

Open a terminal in the frontend project directory and run:
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
This command compiles Tailwind CSS utility classes from src/input.css into src/output.css and watches for changes during development.

Alternatively, if a suitable script is defined in package.json, you can use:
npm run watch
or
npm run dev

##### Step 2: Launch the local development server

1. Open the frontend project folder in Visual Studio Code.
2. Locate index.html in the Explorer panel.
3. Right-click the file and select Open with Live Server, or select Go Live from the bottom-right corner of Visual Studio Code.
4. Open the local development address displayed by Live Server in your web browser.

#### Environment Variables and Configuration

The current frontend setup does not require environment variables or external API keys because it runs on the client side.

The application uses browser storage to retain certain information, including:

- User role selections (selectedRole).
- Onboarding details (marketlinkBusinessInfo and marketlinkDeliveryInfo).
- Store availability states (marketlinkStoreOpen).

These values are stored using the browser's localStorage and sessionStorage.

#### Additional Setup Requirements

- **Tailwind CSS Configuration:** Ensure that @import "tailwindcss"; is present at the top of src/input.css.

- **Compiled CSS File:** Keep src/output.css tracked in Git. Do not add it to .gitignore, as the precompiled stylesheet is served directly in production.

- **Local Development Server:** Always open HTML files through Live Server or another local HTTP server instead of opening them directly using the file:// protocol.

- **Testing File Uploads:** When testing the business details page (business-details.html) and the resubmission modal (verification-status.html), use valid .jpg, .png, or .webp images larger than 50 KB and with dimensions of at least 600 × 400 pixels to meet the client-side validation requirements.
