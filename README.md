# Food Order App

A React-based food ordering application that allows users to browse meals, add items to a cart, and view the total order amount.

## Features

- Browse a list of meals
- Add items to cart with selected quantity
- Dynamic cart updates using React Context and useReducer
- View total price of selected items
- Modal-based cart interface

## Tech Stack

- React (functional components and hooks)
- Context API for state management
- useReducer for handling cart logic
- CSS Modules for styling
- Vite for development and build

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/food-order-app.git
cd food-order-app
```

Install dependencies:

```bash
npm install
```

Run the app locally:

```bash
npm run dev
```

## Build

```bash
npm run build
```

## Project Structure

```
src/
  components/
    Cart/
    Meals/
    UI/
    Layout/
  store/
    cart-context.jsx
    CartProvider.jsx
  App.jsx
```

## Notes

This project focuses on learning state management in React using Context and reducers. It demonstrates how to structure a small application with reusable components and shared state.

## Future Improvements

- Merge duplicate items in cart instead of adding separate entries
- Implement item removal and quantity adjustment
- Connect to a backend for real data
- Improve mobile responsiveness

## Author

https://github.com/lucapantis
