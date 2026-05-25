````markdown id="v7q3lp"
React Store App with Routing

This project is a responsive E-Commerce Store application built using React.js, React Router DOM, Tailwind CSS, and Vite.

The application allows users to:
- Navigate between pages
- View products from FakeStore API
- Search products dynamically
- View detailed product information
- Navigate using dynamic routing

Project Structure

React-Store-App/
├── public/
├── src/
│   ├── components/
│   │   ├── ContactUs.jsx
│   │   ├── Footer.jsx
│   │   ├── Header.jsx
│   │   ├── Home.jsx
│   │   ├── ProductList.jsx
│   │   ├── Products.jsx
│   │   └── RootLayout.jsx
│   │
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── vite.config.js
└── README.md

Technologies Used

- React.js
- React Router DOM
- Tailwind CSS
- JavaScript (ES6)
- Vite

Application Architecture

main.jsx
   ↓
App.jsx
   ↓
RouterProvider
   ↓
RootLayout.jsx
   ↓
Header.jsx
   ↓
Outlet
   ↓
Pages

Routing System

The application uses React Router DOM for client-side routing. :contentReference[oaicite:0]{index=0}

Available Routes

```jsx id="k4c4ml"
/
├── Home
├── /products
├── /contact
└── /product/:id
````

App Component

The App component configures the complete routing system using createBrowserRouter(). 

Features:

* Nested routes
* Dynamic routes
* Layout routing
* Route-based navigation

RootLayout Component

The RootLayout component acts as the shared layout wrapper. 

Responsibilities:

* Renders Header component
* Displays page content using Outlet
* Creates consistent application layout

Header Component

The Header component provides navigation links using NavLink. 

Features:

* Dynamic active navigation styling
* Responsive navigation bar
* Logo integration
* Route navigation

Navigation Links

```jsx id="m5f5xu"
<Home />
<Products />
<Contact />
```

Home Component

The Home component displays the landing page of the application. 

Features:

* Welcome message
* Centered layout
* Responsive typography

ProductList Component

The ProductList component fetches products from FakeStore API and displays them dynamically. 

Features:

* API data fetching
* Product search functionality
* Loading state handling
* Error handling
* Dynamic product cards
* Navigation to product details page

API Fetch Logic

```javascript id="z1bux1"
const res = await fetch("https://fakestoreapi.com/products");
```

Search Functionality

The application filters products dynamically based on:

* Product title
* Product category
* Product price

Search Filtering Logic

```javascript id="ntqvvh"
product.title.toLowerCase().includes(search)
```

Product Detail Component

The Products component displays detailed product information using dynamic route navigation. 

Features:

* Product image
* Product description
* Product category
* Product price
* Dynamic route handling

Dynamic Route Example

```jsx id="sd5x7u"
navigate(`/product/${product.id}`)
```

ContactUs Component

The ContactUs component displays contact information. 

Features:

* Contact page
* Simple route rendering

Tailwind CSS Styling

The project uses Tailwind CSS for responsive styling. 

Features Used

* Flexbox
* Grid Layout
* Responsive Breakpoints
* Typography Utilities
* Hover Effects
* Shadows
* Spacing Utilities

Responsive Product Grid

```jsx id="3hz4qj"
grid-cols-1
sm:grid-cols-2
md:grid-cols-3
lg:grid-cols-4
```

React Concepts Used

* Functional Components
* Props
* useState Hook
* useEffect Hook
* React Router DOM
* Dynamic Routing
* Nested Routing
* Conditional Rendering
* API Fetching
* Dynamic Rendering

Application Workflow

1. Application Loads
2. Router Initializes
3. Header Navigation Displays
4. User Opens Products Page
5. Products Fetch from API
6. Product Cards Render Dynamically
7. User Searches Products
8. User Opens Product Details Page
9. Dynamic Route Displays Product Information

How to Run the Project

Step 1: Clone Repository

```bash id="hbx5ta"
git clone https://github.com/ananya-pagidimarri/React-Store-App.git
```

Step 2: Navigate into Project

```bash id="jlwmrk"
cd React-Store-App
```

Step 3: Install Dependencies

```bash id="v1gwqt"
npm install
```

Step 4: Start Development Server

```bash id="yem4pr"
npm run dev
```

Development Server

```text id="xyjlwm"
http://localhost:5173
```

Features

* React Router Navigation
* Dynamic Product Listing
* API Integration
* Product Search
* Dynamic Product Details
* Responsive UI
* Tailwind CSS Styling
* Nested Routing


```
```
