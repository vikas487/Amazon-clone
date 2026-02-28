# Amazon Clone - Frontend Project

This project is a visually accurate, front-end strictly built clone of the Amazon homepage. It was created from scratch using **pure HTML5** and **CSS3** without relying on any external CSS frameworks (like Bootstrap or Tailwind) to demonstrate a strong understanding of web layout, flexbox, and styling principles.

## 🎯 Project Overview

The primary goal of this project was to replicate the complex layout of the Amazon homepage. It focuses heavily on structured semantic HTML and advanced CSS techniques to achieve a responsive and visually appealing user interface.

### Key Features Implemented:
*   **Navigation Bar (Header):** A complex, multi-section navbar featuring a logo, location selector, interactive search bar with dropdown category selection, user account & lists dropdown trigger, returns & orders section, and a shopping cart with an icon.
*   **Sub-Navigation Panel:** A secondary navigation bar containing quick links (All, Today's Deals, Customer Service, Registry, Gift Cards, Sell) with hover effects.
*   **Hero Section:** A large promotional banner area with a background image and an overlaid message container.
*   **Product Grid (Shop Section):** A responsive grid displaying various product categories (e.g., Clothes, Health & Personal Care, Furniture, Electronics). Each card includes a title, a high-quality relevant image, and a "See more" link.
*   **Comprehensive Footer:** A detailed, multi-layered footer divided into four distinct sections:
    1.  A "Back to Top" dynamic button area.
    2.  A large link directory organized into columns (Get to Know Us, Make Money with Us, Amazon Payment Products, Let Us Help You).
    3.  A section containing the Amazon logo.
    4.  A final bottom bar with legal links (Conditions of Use, Privacy Notice) and copyright information.

## 🛠️ Technology Stack

*   **HTML5:** Used for the structural skeleton of the website, employing semantic tags like `<header>`, `<footer>`, `<section>`, and `<div>` to organize content logically.
*   **CSS3:** Used for all visual styling, layout management (heavily relying on Flexbox), typography, colors, and interactive hover states.
*   **Font Awesome (v6.5.1):** Integrated via CDN to provide scalable vector icons for the location pin, search magnifying glass, shopping cart, and menu bars.
*   **External Assets:** High-quality imagery sourced from Unsplash and the official Amazon SVG logo from Wikimedia Commons to ensure a polished look without bloating the repository with local image files.

## 📂 File Structure Breakdown

The project is intentionally kept minimal and clean, consisting of only two main files:

### 1. `index.html` (Structure)
This file dictates the hierarchy of the page. It's broken down into three main semantic areas:
*   **`<header>`**: Contains the primary`.navbar` and the secondary `.panel`. It uses nested divs to group elements logically (e.g., `.nav-search` groups the select dropdown, input field, and magnifying glass icon together).
*   **`<body>` Main Content**: Contains the `.hero-section` banner and the `.shop-section` which houses the 8 individual `.box` product category containers.
*   **`<footer>`**: Divided into `.foot-panel1` through `.foot-panel4` to manage the complex layout of Amazon's massive footer link directory.

### 2. `style.css` (Styling & Layout)
This file handles the visual presentation. Key CSS patterns used include:
*   **Global Reset**: `* { margin: 0; padding: 0; box-sizing: border-box; }` ensures consistent rendering across different browsers.
*   **Flexbox Layouts**: `display: flex;` is used extensively throughout the project, particularly in the navbar (`justify-content: space-evenly; align-items: center;`), the shop section to wrap cards (`flex-wrap: wrap;`), and the footer link columns.
*   **Custom Borders & Hover Effects**: The `.border` utility class dictates the transparent-to-white border transition seen when hovering over navbar items.
*   **Background Images**: The `.logo`, `.hero-section`, and `.box-img` elements use CSS `background-image` properties combined with `background-size: cover` or `contain` and `background-position: center` to responsively handle imagery.

## 💡 Learning Outcomes & Skills Demonstrated

Building this clone demonstrates proficiency in:
*   **Translating Design to Code:** Converting a complex, real-world UI design into functional code.
*   **CSS Flexbox Mastery:** Deep understanding of aligning, justifying, and distributing space among items in a container, even when their size is unknown or dynamic.
*   **Semantic HTML:** Structuring content meaningfully for accessibility and SEO.
*   **CSS Specificity and Architecture:** Organizing styles logically to prevent conflicts and maintain cleaner code.
*   **Debugging UI Issues:** Handling image sizing, margin collapsing, and responsive breaks.

## 🚀 How to Run Locally

Since this is a static frontend project, no special server setup is required.
1. Optionally, clone this repository: `git clone https://github.com/vikas487/Amazon-clone.git`
2. Navigate to the project directory.
3. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge) to view the project.
