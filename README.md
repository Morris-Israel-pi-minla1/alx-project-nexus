# 🛒 Dynamic E-Commerce Product Catalog

*A ProDev Frontend Engineering Case Study*

## 📌 Overview

This project focuses on building a **dynamic, responsive, and scalable e-commerce product catalog**. Users can browse products, filter and sort them, and experience seamless navigation powered by modern frontend technologies.

The project simulates real-world e-commerce architecture used by production platforms.

---

## 🎯 Project Goals

* **API Integration:** Fetch and display product data dynamically from an external API.
* **User Convenience:** Implement filtering and sorting logic for easier product discovery.
* **Performance Optimization:** Implement pagination or infinite scrolling for large datasets.
* **Responsive UI:** Ensure seamless user experience across mobile, tablet, and desktop.

---

## 🧰 Technologies Used

* React / React Native
* Redux
* TypeScript
* Tailwind CSS
* Axios / Fetch API

---

## ✨ Key Features

### 1. 📡 API Data Integration

* Fetch dynamic product data from a backend API
* Robust loading states & error handling
* Search functionality (optional enhancement)

### 2. 🎚️ Filtering & Sorting

* Category filtering
* Price sorting (Low→High, High→Low)
* Multi-filter combinations
* Clear filters

### 3. 📄 Pagination & Infinite Scrolling

Choose either option:

* **Pagination** for controlled navigation
* **Infinite Scrolling** for smoother experience

### 4. 📱 Fully Responsive Design

* Mobile-first layout
* Tailwind utilities for fast styling
* Graceful desktop adjustments

---

## 🏗️ Architecture Structure

```
src/
 ├── components/
 │    ├── ProductCard.tsx
 │    ├── FilterSidebar.tsx
 │    ├── SortMenu.tsx
 │    └── Pagination.tsx
 ├── pages/
 │    └── Home.tsx
 ├── redux/
 │    ├── store.ts
 │    ├── productSlice.ts
 ├── services/
 │    └── api.ts
 ├── types/
 │    └── product.ts
 └── App.tsx
```

---

## 🚀 Implementation Process

### 🧱 1. Initial Setup

* React + TypeScript configuration
* Folder structure setup
* API integration

### ⚙️ 2. Feature Development

* Filtering & sorting implementation
* Pagination or infinite scrolling

### 🎨 3. UI Enhancements

* Tailwind-based responsive styling
* Product grid refinement

### 🐞 4. Bug Fixes

* Filtering logic improvements
* Pagination synchronization fixes

### 📝 5. Documentation

* README update
* Code comments & explanations

---

## 🧪 Evaluation Criteria

### ✔️ Functionality

* API data renders correctly
* Filtering and sorting operate smoothly
* Pagination works without glitches

### ✔️ Code Quality

* Modular components
* Redux for global state
* TypeScript interfaces

### ✔️ User Experience

* Clean product cards
* Fast loading & smooth navigation
* Accessibility considerations

### ✔️ Version Control

* Meaningful commits
* Branching best practices

---

## 📦 Deployment

Recommended platforms:

* Vercel
* Netlify
* Render

Build command:

```
npm run build
```

---

## ▶️ Getting Started

### 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/ecommerce-catalog.git
cd ecommerce-catalog
```

### 2️⃣ Install Dependencies

```
npm install
```

### 3️⃣ Add API URL

Create a `.env` file:

```
VITE_API_URL=https://api.example.com/products
```

### 4️⃣ Start Development

```
npm run dev
```

---

## 💡 Optional Enhancements

* Product search bar
* Wishlist/Favorites
* Product detail modal/page
* Skeleton loaders
* Dark mode
* Category icons
* Shopping cart (advanced)

---
