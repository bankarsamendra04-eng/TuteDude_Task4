# Coastal Horizon – CSS Units, Box Models, and Fonts

## 1. Project Title
**Coastal Horizon – CSS Units, Box Models, and Fonts**

## 2. Project Description
A beginner-friendly, responsive single-page web project built for TuteDude Task 4. The webpage displays a coastal nature photograph inside a centered container alongside an **Explore More** button, styled using standard CSS layout properties, the CSS Box Model, viewport units (`vw` and `vh`), and clean typography without any CSS frameworks, Flexbox, positioning tricks, or JavaScript.

## 3. Objective
The objective of this project is to practice and demonstrate fundamental HTML5 and CSS3 concepts—specifically viewport-based sizing (`vw` and `vh`), the CSS Box Model (`width`, `height`, `padding`, `margin`, `border`, and `box-sizing: border-box`), font styling, and semantic HTML5 structure—while keeping the entire layout comfortably within a desktop viewport without unnecessary vertical scrolling.

## 4. Features
- Semantic HTML5 layout using `<main>` and `<section>` elements.
- Responsive `<meta name="viewport" content="width=device-width, initial-scale=1.0">` configuration.
- Centered content section occupying `50vw` with equal `25vw` left and right spacing and `10vh` top and bottom spacing.
- Coastal photograph framed with padding and borders, using `object-fit: cover` to preserve aspect ratio without stretching.
- Blue gradient **Explore More** button with custom font styling, comfortable padding, and a subtle hover effect.
- Fits cleanly within a standard desktop viewport without unnecessary scrolling and without `overflow: hidden`, Flexbox, or `position: relative`/`absolute`.

## 5. Technologies Used
- **HTML5** – Semantic document structure (`<main>`, `<section>`, `<div>`, `<img>`, `<button>`).
- **CSS3** – Viewport units, Box Model properties, gradients, and typography.

## 6. CSS Concepts Demonstrated
- **Viewport Units (`vw` and `vh`)**: Sizing and spacing the main section and image relative to the browser viewport.
- **CSS Box Model**: Controlling element dimensions, inner spacing, borders, and outer spacing with `box-sizing: border-box`.
- **Typography**: Setting `font-family`, `font-size`, `font-weight`, and `color` for readable UI text.
- **Backgrounds & Gradients**: Using a light neutral page background (`#f4f6f8`) and a multi-stop blue `linear-gradient` on the button.
- **Image Fitting**: Using `display: block`, `width: 100%`, `height: 55vh`, and `object-fit: cover` so the image scales cleanly without distortion.
- **Pseudo-classes**: Applying a simple `:hover` state on the button for interactive visual feedback.

## 7. Box Model Explanation
Every HTML element is treated as a rectangular box made up of four layers:
1. **Content**: The inner area where text or an image appears, controlled by `width` and `height`.
2. **Padding**: The space between the content and the border (used on `.showcase-section`, `.image-container`, and `.explore-button`).
3. **Border**: The visible edge wrapping the padding and content (used on the section, image container, image, and button).
4. **Margin**: The outer space outside the border separating elements from one another or from the viewport edges (`margin: 10vh 25vw` on `.showcase-section` and `margin-bottom: 3vh` on `.image-container`).

Setting `box-sizing: border-box` ensures that `padding` and `border` are included inside the declared `width` and `height` instead of adding extra pixels to the element's total size. This keeps `width: 50vw` and `margin: 10vh 25vw` exact (`25vw + 50vw + 25vw = 100vw`).

## 8. Viewport Units Explanation
Viewport units size elements as a percentage of the browser window:
- **`vw` (Viewport Width)**: `1vw` equals 1% of the viewport's width. In this project, `.showcase-section` uses `width: 50vw` with `25vw` left and right margins, centering it horizontally across the screen.
- **`vh` (Viewport Height)**: `1vh` equals 1% of the viewport's height. The section uses `10vh` top and bottom margins, and `.coastal-image` uses `height: 55vh`, ensuring the entire page fits comfortably inside a standard desktop viewport without vertical scrolling.

## 9. Project Structure
```text
Task 4/
├── assets/
│   └── coastal-shore.jpg
├── index.html
├── style.css
└── README.md
```

## 10. How to Run the Project
1. Download or clone the project folder.
2. Ensure `index.html`, `style.css`, and `assets/coastal-shore.jpg` are in the same structure shown above.
3. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, or Safari).

## 11. Learning Outcomes
- Learned how to structure a clean webpage using semantic HTML5 tags (`<main>` and `<section>`).
- Understood how `box-sizing: border-box` prevents padding and borders from breaking percentage or viewport-based layouts.
- Practiced calculating `vh` heights and margins so a page fits neatly inside a desktop screen without relying on `overflow: hidden`.
- Learned how to style images with `object-fit: cover` and buttons with CSS linear gradients and hover states.

## 12. Author
Samendra Bankar
