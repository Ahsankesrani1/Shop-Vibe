# ShopVibe 🛍️

A modern, fully-featured e-commerce shopping platform built with React, Redux, and Tailwind CSS. ShopVibe provides a seamless online shopping experience with product browsing, cart management, user authentication, and payment integration.

## 🚀 Features

- **Product Catalog**: Browse through a wide range of products with categories and filters
- **Shopping Cart**: Add, remove, and manage items in your cart with persistent storage
- **User Authentication**: Sign up and sign in functionality for personalized experience
- **Product Details**: Detailed product pages with images, descriptions, and specifications
- **Search & Filter**: Find products quickly with search and filtering capabilities
- **Responsive Design**: Fully responsive design that works on all devices
- **Modern UI/UX**: Beautiful and intuitive user interface built with Tailwind CSS
- **State Management**: Efficient state management using Redux Toolkit
- **Payment Integration**: Secure payment gateway integration
- **Special Offers**: Display special offers and discounts
- **Newsletter**: Subscribe to newsletter for updates and offers

## 🛠️ Tech Stack

- **Frontend Framework**: React 18.2.0
- **State Management**: Redux Toolkit, React Redux
- **Routing**: React Router DOM v6
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: React Icons
- **Carousel**: React Slick
- **Pagination**: React Paginate
- **Persistence**: Redux Persist
- **Build Tool**: Create React App

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ahsankesrani1/shopvibe.git
   cd shopvibe
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application

## 🎯 Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (one-way operation)

## 📁 Project Structure

```
shopvibe/
├── public/                 # Static files
├── src/
│   ├── assets/            # Images and other assets
│   ├── components/        # Reusable React components
│   │   ├── Banner/        # Banner components
│   │   ├── home/          # Home page components
│   │   └── ...
│   ├── constants/         # Constants and configurations
│   ├── pages/             # Page components
│   │   ├── Home/          # Home page
│   │   ├── Shop/          # Shop page
│   │   ├── Cart/          # Shopping cart
│   │   └── ...
│   ├── redux/             # Redux store and slices
│   ├── App.js             # Main App component
│   └── index.js           # Entry point
├── package.json
└── README.md
```

## 🎨 Key Features Explained

### Shopping Cart
- Add products to cart with quantity selection
- Persistent cart storage using Redux Persist
- Real-time cart total calculation
- Easy item removal and quantity updates

### Product Management
- Product listing with pagination
- Product detail pages with full specifications
- Category-based filtering
- Search functionality

### User Experience
- Smooth animations and transitions
- Responsive design for all screen sizes
- Loading states and error handling
- Intuitive navigation

## 🔧 Configuration

The application uses Tailwind CSS for styling. Configuration can be found in `tailwind.config.js`. Redux store configuration is in `src/redux/store.js`.


Made with ❤️ by Ahsan Kesrani
