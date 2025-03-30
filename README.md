# Landing-M1: Fixed Layout

## 📌 Project Overview
This project involves creating a structured, semantic web page using **HTML and CSS** while ensuring a pixel-perfect match with the provided Figma design.

## 🎯 Learning Objectives
- Master HTML fundamentals and semantic HTML
- Gain proficiency in CSS fundamentals, including **Grid & Flexbox**
- Learn how to structure layouts using **block, inline, and inline-block elements**
- Understand **positioning, pseudo-elements, and pseudo-classes**
- Develop debugging skills using **Chrome DevTools**

## 📜 Project Requirements
- Use only **vanilla HTML and CSS** (No external libraries or preprocessors such as Bootstrap, Tailwind, SCSS, etc.).
- The project must run **without console errors** in modern browsers.
- Ensure **cross-browser compatibility**.
- Pass the **W3C HTML & CSS validator**.
- Implement a **pixel-perfect design** based on Figma specifications (1440px width for Main and Projects pages).

## 📌 Features & Implementation
### 🏗️ **Structure & Semantics**
- Use **semantic HTML5 elements** like `<header>`, `<nav>`, `<main>`, `<footer>`, `<h1>` - `<h6>`, `<ul>`, etc.
- Example:
  ```html
  <!-- Bad -->
  <div class="top-bar">
    <div class="menu-item">Home</div>
  </div>
  
  <!-- Good -->
  <header>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
      </ul>
    </nav>
  </header>
  ```

### 🖼️ **Header**
- The **header remains fixed** at the top of the viewport while scrolling.

### 📂 **Projects Section**
- Implemented using **CSS Grid or Flexbox** for optimal responsiveness and structure.

### 🔗 **Buttons & Links**
- All buttons and links have **hover effects** and **click functionality**.
- Functional navigation:
  - **"About"** → Scrolls to the "About" section on the main page.
  - **"Projects"** → Navigates to the Projects page.
  - **"FAQ"** → Scrolls to the "FAQ" section.
  - **"Contact Us"** → Scrolls to the "Contact Us" section.
  - **"Logo"** → Navigates to the Main page.
- Additional functionality:
  - Clicking on a **phone number** initiates a call (`tel:` link).
  - Clicking on the **address** opens Google Maps (`https://maps.google.com?q=ADDRESS`).
  - Clicking on an **email** opens the default email client (`mailto:` link).
  - External links open in a **new tab** (`target="_blank" rel="noopener noreferrer"`).

## 🖥️ Installation & Usage
1. **Clone the repository**:
   ```sh
   git clone https://github.com/your-username/landing-m1.git
   ```
2. **Navigate to the project directory**:
   ```sh
   cd landing-m1
   ```
3. **Open `index.html` in a browser**:
   ```sh
   open index.html  # macOS
   start index.html # Windows
   ```
   Or simply drag and drop `index.html` into your preferred web browser.

## 📋 Validation
- Ensure the code **passes W3C HTML & CSS validation** using [W3C Validator](https://validator.w3.org/).

## 🛠️ Technologies Used
- **HTML5** (semantic structure)
- **CSS3** (Flexbox, Grid, positioning, pseudo-elements, animations)
- **Chrome DevTools** (for debugging and testing responsiveness)

## 🚀 Future Enhancements
- Implement a **mobile-responsive version**.
- Add **JavaScript interactivity** for enhanced UX (e.g., smooth scrolling, animations).
- Include **ARIA attributes** for accessibility improvements.

## 📜 License
This project is licensed under the **MIT License** – feel free to modify and use it as needed!

---