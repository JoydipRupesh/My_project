# Shopping Cart (Frontend Only, Tailwind + JavaScript)

## Features
- Product grid with image, name, description, price, and **Add to Cart**
- **Cart modal**: view items, change quantity, remove items, **clear cart**
- **Auto total** updates when quantities change
- **Checkout summary** modal with grand total
- **Responsive** (Tailwind CSS)
- **Error handling** (quantity must be >= 1)
- **LocalStorage persistence**: cart survives page refresh

## Structure
```
shopping-cart/
│── index.html
│── js/
│    ├── products.js   (product data & accessors)
│    ├── cart.js       (cart operations + localStorage persist)
│    ├── ui.js         (UI rendering & events)
│    └── main.js       (bootstrapping)
│── assets/
│    └── images/       (optional local images)
```

## Run
Just open `index.html` in your browser (or use VS Code Live Server).

## Submission
Push to GitHub or zip the folder.
