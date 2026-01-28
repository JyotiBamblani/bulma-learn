# Theme Toggle Project - Bulma CSS

A simple and beginner-friendly project demonstrating theme switching (light/dark mode) using HTML, Bulma CSS, and JavaScript.

## 📋 Project Overview

This project shows how to create a theme toggle feature that allows users to switch between light and dark themes with a single click. The theme preference is saved in the browser's local storage, so it persists across page reloads.

## 🎯 Features

- ✅ Clean and simple HTML structure
- ✅ Beautiful styling with Bulma CSS framework
- ✅ Theme toggle functionality (Light ↔ Dark)
- ✅ Theme preference saved in local storage
- ✅ Smooth transitions between themes
- ✅ Responsive design (mobile-friendly)
- ✅ Beginner-friendly code with comments

## 📁 Project Structure

```
bulma-learn/
│
├── index.html      # Main HTML file with structure
├── styles.css      # Custom CSS for theme styling
├── script.js       # JavaScript for theme toggle logic
└── README.md       # This file
```

## 🚀 How to Use

1. **Open the project**: Simply open `index.html` in your web browser
2. **Toggle theme**: Click the "Dark Mode" or "Light Mode" button in the top-right corner
3. **See the magic**: Watch as the entire page switches between light and dark themes!

## 💡 How It Works

### HTML Structure
- Uses semantic HTML5 elements
- Includes Bulma CSS framework via CDN
- Contains a navigation bar, hero section, feature cards, and footer

### CSS (styles.css)
- Uses CSS custom properties (variables) for theming
- Defines light and dark theme color schemes
- Smooth transitions for theme changes

### JavaScript (script.js)
- Detects current theme from local storage
- Toggles between light and dark themes
- Updates the UI (icon and text) based on current theme
- Saves user preference to local storage

## 🎨 Key Concepts for Beginners

### 1. **CSS Variables (Custom Properties)**
```css
:root {
    --bg-color: #ffffff;
    --text-color: #363636;
}
```
These variables store colors that can be changed dynamically.

### 2. **Data Attributes**
```html
<html data-theme="dark">
```
Used to apply different styles based on the theme.

### 3. **Local Storage**
```javascript
localStorage.setItem('theme', 'dark');
```
Saves user preferences in the browser.

### 4. **Event Listeners**
```javascript
themeToggle.addEventListener('click', toggleTheme);
```
Responds to user interactions (clicks).

## 🔧 Customization

### Change Colors
Edit the CSS variables in `styles.css`:
```css
[data-theme="dark"] {
    --bg-color: #1a1a1a;  /* Change this to your preferred dark color */
    --text-color: #f5f5f5; /* Change this to your preferred text color */
}
```

### Add More Themes
You can extend this to support more themes (e.g., blue theme, green theme) by:
1. Adding new CSS variable sets
2. Updating the JavaScript toggle function
3. Adding more theme options in the UI

## 📚 Learning Resources

- [Bulma CSS Documentation](https://bulma.io/documentation/)
- [MDN Web Docs - CSS Variables](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [MDN Web Docs - Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

## 🎓 What You'll Learn

- HTML structure and semantic elements
- CSS custom properties and theming
- JavaScript DOM manipulation
- Event handling
- Local storage API
- Responsive design with Bulma CSS

## 📝 Notes

- No build process required - just open the HTML file!
- All dependencies are loaded via CDN
- Works in all modern browsers
- Mobile-responsive out of the box

---

**Happy Learning! 🎉**

