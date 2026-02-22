# Google Search Homepage Clone - Platzi Course Exercises

## Project Title
**Google Search Homepage Clone**

A responsive, pixel-perfect clone of the Google Search homepage built with semantic HTML5 and modern CSS3 as part of the Platzi web development course exercises.

## Course Description
This project is part of the Platzi Frontend Developer course curriculum. It demonstrates fundamental web development skills including:

- Semantic HTML5 structure
- CSS3 styling with Flexbox layout
- CSS custom properties (variables)
- Responsive design with media queries
- Accessibility best practices
- SVG integration for icons and logos

## Prerequisites

Before running this project, ensure you have the following:

- **Web Browser**: Any modern web browser (Chrome, Firefox, Safari, Edge)
- **Code Editor**: VS Code or any text editor (optional, for viewing source code)
- **Basic HTML/CSS Knowledge**: Understanding of HTML structure and CSS styling

## Project Structure

```
GOOGLE_CLONE/
├── index.html              # Main HTML file with semantic structure
├── styles.css              # CSS stylesheet with Flexbox layout
├── plans/
│   └── google-clone-plan.md    # Project planning document
└── README.md               # This documentation file
```

## Exercises List

### Exercise 1: HTML Semantic Structure
- **File**: [`index.html`](index.html)
- **Description**: Create a semantic HTML5 document structure
- **Key Concepts**:
  - Proper use of `<header>`, `<main>`, `<footer>` elements
  - Navigation with `<nav>` element
  - Form structure with accessible labels
  - SVG inline implementation for logo and icons

### Exercise 2: Header Navigation
- **File**: [`index.html`](index.html:12-37), [`styles.css`](styles.css:92-181)
- **Description**: Build the top navigation bar with links and buttons
- **Components**:
  - Gmail and Images navigation links
  - Grid menu button (3x3 dot pattern)
  - Sign-in button with hover effects

### Exercise 3: Main Content Layout
- **File**: [`index.html`](index.html:39-85), [`styles.css`](styles.css:185-327)
- **Description**: Create the centered main content area
- **Components**:
  - Google logo using SVG
  - Search bar with rounded corners
  - Search icon and voice search button
  - Action buttons ("Google Search", "I'm Feeling Lucky")

### Exercise 4: Footer Section
- **File**: [`index.html`](index.html:87-106), [`styles.css`](styles.css:331-368)
- **Description**: Build the footer with location and links
- **Components**:
  - Location display row
  - Footer links (Advertising, Business, Privacy, Terms, Settings)

### Exercise 5: CSS Variables & Theming
- **File**: [`styles.css`](styles.css:6-41)
- **Description**: Implement CSS custom properties for consistent styling
- **Variables Include**:
  - Google brand colors (blue, red, yellow, green)
  - UI colors (backgrounds, borders, text)
  - Typography settings
  - Spacing and transitions

### Exercise 6: Responsive Design
- **File**: [`styles.css`](styles.css:373-471)
- **Description**: Add responsive breakpoints for different screen sizes
- **Breakpoints**:
  - Desktop: > 768px
  - Tablet: 481px - 768px
  - Mobile: 321px - 480px
  - Extra Small: ≤ 320px

### Exercise 7: Accessibility Implementation
- **File**: [`styles.css`](styles.css:476-520)
- **Description**: Add focus states and accessibility features
- **Features**:
  - Focus outlines for keyboard navigation
  - ARIA labels for icons and buttons
  - Proper color contrast

## How to Run

### Option 1: Direct File Opening
1. Navigate to the project directory
2. Double-click on [`index.html`](index.html) to open in your default browser

### Option 2: Using VS Code Live Server
1. Open the project folder in VS Code
2. Install the "Live Server" extension
3. Right-click on [`index.html`](index.html) and select "Open with Live Server"

### Option 3: Using Python HTTP Server
```bash
# Navigate to project directory
cd GOOGLE_CLONE

# Python 3
python -m http.server 8000

# Open browser to http://localhost:8000
```

### Option 4: Using Node.js HTTP Server
```bash
# Install http-server globally (if not installed)
npm install -g http-server

# Navigate to project directory
cd GOOGLE_CLONE

# Start server
http-server -p 8000

# Open browser to http://localhost:8000
```

## Features

- ✅ Pixel-perfect Google homepage replica
- ✅ Responsive design (desktop, tablet, mobile)
- ✅ CSS Flexbox layout
- ✅ CSS custom properties (variables)
- ✅ SVG icons and logo
- ✅ Hover and focus states
- ✅ Accessible navigation
- ✅ No external dependencies

## Color Palette

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| Google Blue | `#4285f4` | Primary actions, logo |
| Google Red | `#ea4335` | Logo accent |
| Google Yellow | `#fbbc05` | Logo accent |
| Google Green | `#34a853` | Logo accent, voice icon |
| Footer Background | `#f2f2f2` | Footer section |
| Link Text | `#70757a` | Footer links |
| Button Background | `#f8f9fa` | Action buttons |

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Learning Objectives

By completing these exercises, you will learn:

1. **HTML Semantics**: Proper use of HTML5 semantic elements
2. **CSS Layout**: Flexbox for page layout and component alignment
3. **CSS Variables**: Creating maintainable stylesheets with custom properties
4. **Responsive Design**: Building mobile-first responsive layouts
5. **Accessibility**: Implementing keyboard navigation and screen reader support
6. **SVG Graphics**: Using inline SVG for scalable icons and logos

## Resources

- [Platzi Frontend Developer Course](https://platzi.com/cursos/frontend-developer/)
- [MDN Web Docs - HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN Web Docs - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [CSS Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

## Author

Created as part of the Platzi web development course exercises.

## License

This project is for educational purposes only. Google is a trademark of Google LLC.
