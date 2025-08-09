# DMart Online Shopping Website

A modern, mobile-responsive e-commerce website built with React and Tailwind CSS, inspired by DMart, Amazon, and Flipkart. This project provides a complete shopping experience with features like product browsing, cart management, user authentication, and order tracking.

## 🚀 Features

### 🛍️ Shopping Experience
- **Product Catalog**: Browse products across multiple categories (Groceries, Electronics, Fashion, Home & Kitchen)
- **Advanced Filtering**: Filter by category, subcategory, price range, and ratings
- **Search Functionality**: Search products by name and description
- **Product Details**: Detailed product pages with images, descriptions, and reviews
- **Related Products**: Smart product recommendations

### 🛒 Cart & Checkout
- **Shopping Cart**: Add/remove items, update quantities
- **Cart Persistence**: Cart data saved in localStorage
- **Order Summary**: Real-time price calculations with delivery fees
- **Checkout Process**: Complete checkout with shipping and payment options
- **Multiple Payment Methods**: Cash on Delivery, Credit/Debit Card, UPI

### 👤 User Management
- **User Authentication**: Login and registration system
- **User Profiles**: Manage account information
- **Order History**: Track past orders and their status
- **Order Tracking**: View order details and delivery status

### 📱 Mobile Responsive Design
- **Responsive Layout**: Optimized for all screen sizes
- **Mobile-First Approach**: Touch-friendly interface
- **Progressive Web App**: Fast loading and smooth interactions
- **Cross-Platform**: Works on desktop, tablet, and mobile

### 🎨 Modern UI/UX
- **Clean Design**: Modern, minimalist interface
- **Tailwind CSS**: Utility-first CSS framework
- **Smooth Animations**: Hover effects and transitions
- **Accessibility**: Keyboard navigation and screen reader support

## 🛠️ Technology Stack

- **Frontend**: React 18
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **Icons**: React Icons (Feather Icons)
- **State Management**: React Context API
- **Build Tool**: Create React App

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dmart-online-shopping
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
   Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.js       # Navigation header
│   ├── Footer.js       # Site footer
│   └── ProductCard.js  # Product display card
├── context/            # React Context for state management
│   ├── AuthContext.js  # User authentication state
│   └── CartContext.js  # Shopping cart state
├── data/               # Static data and mock APIs
│   └── products.js     # Product catalog data
├── pages/              # Page components
│   ├── Home.js         # Landing page
│   ├── Products.js     # Product listing
│   ├── ProductDetail.js # Product details
│   ├── Cart.js         # Shopping cart
│   ├── Checkout.js     # Checkout process
│   ├── Orders.js       # Order history
│   ├── Login.js        # User login
│   └── Register.js     # User registration
├── App.js              # Main application component
├── index.js            # Application entry point
└── index.css           # Global styles and Tailwind imports
```

## 🎯 Key Features Explained

### Product Management
- **Categories**: Groceries, Electronics, Fashion, Home & Kitchen
- **Subcategories**: Detailed product classification
- **Pricing**: Support for original and discounted prices
- **Ratings & Reviews**: Product rating system
- **Stock Management**: In-stock/out-of-stock indicators

### Shopping Cart
- **Add to Cart**: One-click product addition
- **Quantity Control**: Increase/decrease item quantities
- **Remove Items**: Remove products from cart
- **Price Calculation**: Automatic subtotal and total calculation
- **Delivery Fee**: Free delivery for orders above ₹500

### User Experience
- **Responsive Design**: Works seamlessly on all devices
- **Fast Loading**: Optimized images and efficient code
- **Intuitive Navigation**: Easy-to-use interface
- **Search & Filter**: Quick product discovery
- **Order Tracking**: Real-time order status updates

## 🎨 Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:
```javascript
colors: {
  primary: {
    50: '#fef7ee',
    500: '#ed7519',
    600: '#de5a0f',
    // ... more shades
  }
}
```

### Products
Add or modify products in `src/data/products.js`:
```javascript
{
  id: 21,
  name: "New Product",
  price: 999.00,
  category: "electronics",
  // ... other properties
}
```

### Styling
Custom styles can be added in `src/index.css` using Tailwind's `@layer` directive.

## 📱 Mobile Responsiveness

The website is fully responsive with breakpoints:
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

Key mobile features:
- Collapsible navigation menu
- Touch-friendly buttons and controls
- Optimized product grids
- Mobile-first design approach

## 🔧 Available Scripts

- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm eject` - Eject from Create React App

## 🚀 Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to your preferred platform**
   - Netlify
   - Vercel
   - GitHub Pages
   - AWS S3
   - Any static hosting service

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support or questions, please open an issue in the repository.

---

**Built with ❤️ using React and Tailwind CSS** 