# State Management Demo

This application demonstrates state management using both Context API and Redux Toolkit.

## Features

### AuthContext (Context API)
- Manages authentication state: `isLoggedIn`, `userName`, `userRole`, `token`
- Login/logout functionality
- Role-based access control

### Products Slice (Redux Toolkit)
- Manages product catalog and cart state
- Actions: add, update, remove products
- Cart management: add/remove items

### Role-Based Features
- **Admin users**: Can add, edit, and delete products
- **Regular users**: Can only view products and add to cart

## Usage

1. Install dependencies: `npm install`
2. Start the app: `npm start`
3. Login with any username and select role (user/admin)
4. Test different features based on your role

## State Management Architecture

- **Context API**: Authentication state (user info, roles, token)
- **Redux Toolkit**: Product catalog and shopping cart state
- Components consume both state management solutions as needed