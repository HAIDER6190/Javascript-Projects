# Real Madrid CF Official Store

A beautiful and organized e-commerce website for Real Madrid merchandise.

## Project Structure

```
THE REAL PROJECT/
├── index.html          # Main homepage
├── pages/              # All HTML pages
│   ├── home.html       # Home page (alternative)
│   ├── products.html   # Product listing page with shopping cart
│   ├── about.html      # About us page
│   ├── contact.html    # Contact page
│   ├── signup.html     # User registration page
│   ├── login.html      # User login page
│   └── payment.html    # Payment page
├── css/                # All stylesheets
│   ├── home.css        # Home page styles
│   ├── product.css     # Product page styles
│   ├── about.css       # About page styles
│   ├── Contac.css      # Contact page styles
│   ├── FORM.css        # Signup form styles
│   ├── payment.css     # Payment page styles
│   └── style.css       # Additional styles
├── js/                 # All JavaScript files
│   ├── product.js      # Product cart functionality
│   ├── FORM.js         # Form validation
│   ├── auth.js         # Authentication system
│   ├── login.js        # Login functionality
│   ├── nav-auth.js     # Navigation authentication
│   ├── contact.js      # Contact form functionality
│   └── payment.js      # Payment processing
├── images/             # All images and assets
│   └── img/            # Contact page icons
└── data/               # JSON data files
    ├── PRODUCTS.json   # Product data
    └── users-export.js # User data export utility
```

## Features

- **Homepage**: Beautiful landing page with navigation
- **Products Page**: Browse products, add to cart, and manage quantities
- **Shopping Cart**: Add/remove items, update quantities
- **Payment Page**: Secure payment form with order summary
- **Contact Page**: Contact form with social media links
- **About Page**: Information about Real Madrid
- **Sign Up Page**: User registration with form validation
- **Login Page**: User authentication and login
- **User Management**: Store user data in localStorage as JSON
- **Session Management**: Track logged-in users with automatic navigation updates

## How to Use

1. Open `index.html` in your web browser to start
2. Register a new account by clicking "SIGN UP"
3. Login with your credentials using "LOGIN"
4. Navigate through pages using the navigation menu
5. Add products to cart from the Products page
6. Click "CHECKOUT" in the cart to proceed to payment
7. Fill in payment information and complete the order
8. Logout when finished

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- LocalStorage for cart persistence
- Font Awesome icons
- Google Fonts

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Notes

- Cart data is stored in browser's localStorage
- User registration and login data is stored in browser's localStorage as JSON
- Payment processing is simulated (no actual payment gateway)
- All images are stored locally in the images folder
- User passwords are stored in plain text (for demo purposes only - in production, use hashing)
- Users can register, login, and logout from the website
- Navigation automatically updates based on login status

## Navigation

All pages include a responsive navigation menu with:
- Home
- Products
- Contact
- About
- Sign Up (hidden when logged in)
- Login (hidden when logged in)
- User Info (shown when logged in)
- Logout (shown when logged in)

The navigation is mobile-responsive with a hamburger menu for smaller screens.
The navigation automatically updates based on user login status.

## User Registration & Login

### Registration
- Users can register with username, email, and password
- Validates for duplicate emails and usernames
- Stores user data in localStorage as JSON
- Redirects to login page after successful registration

### Login
- Users can login with email and password
- Validates credentials against stored user data
- Maintains session in localStorage
- Redirects to home page after successful login

### Logout
- Users can logout from any page
- Clears session data
- Navigation updates automatically

### Data Storage
- User data is stored in browser's localStorage
- Data persists across page reloads
- Users can export/import data using the utility functions
- All user data is stored as JSON format

