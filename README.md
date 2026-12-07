# 📸 Interactive Image Gallery – CodeAlpha Internship

![HTML5](https://img.shields.io/badge/HTML5-Structure-orange?logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue?logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactivity-yellow?logo=javascript)
![Frontend](https://img.shields.io/badge/Domain-Frontend%20Development-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Key Skills:** HTML5 | CSS3 | JavaScript | Responsive Web Design | CSS Grid | Flexbox | DOM Manipulation | Event Handling | Lightbox Implementation | Keyboard Events | Image Gallery | UI/UX Design

---

## 📌 Project Overview

The **Interactive Image Gallery** is a responsive frontend web application developed as part of **Task 1 of the CodeAlpha Frontend Development Internship**.

The application displays a collection of images in an organized grid layout. Users can select an image to open it in a full-screen lightbox viewer, navigate between images, and close the viewer using either on-screen controls or keyboard shortcuts.

The project demonstrates how HTML, CSS, and JavaScript can be combined to create an interactive and responsive image browsing experience.

## 🎯 Project Objectives

- Build an interactive image gallery using frontend technologies.
- Display images in an organized grid layout.
- Implement a full-screen lightbox image viewer.
- Add Next and Previous navigation controls.
- Support keyboard-based image navigation.
- Create responsive layouts for different screen sizes.
- Apply CSS Grid and Flexbox for layout management.
- Use JavaScript for DOM manipulation and event handling.
- Improve the overall user experience through animations and transitions.

## ✨ Features

### 1. Responsive Image Grid

The gallery displays images in a grid layout that automatically adjusts according to the available screen size.

It supports:
- Desktop screens.
- Tablet screens.
- Mobile devices.

CSS Grid helps organize images into rows and columns while maintaining a consistent layout.

### 2. Full-Screen Lightbox Viewer

A lightbox allows users to open an image in an enlarged overlay without navigating away from the gallery page.

**How it works:**
1. The user clicks an image.
2. JavaScript identifies the selected image.
3. The lightbox opens.
4. The selected image is displayed in a larger view.
5. The user can navigate or close the viewer.

### 3. Next and Previous Navigation

The lightbox includes navigation controls that allow users to move between gallery images.

- **Next:** Displays the following image.
- **Previous:** Displays the preceding image.

This makes it easier to browse multiple images without repeatedly closing the lightbox.

### 4. Keyboard Navigation

The application supports keyboard interactions for a more convenient browsing experience.

| Keyboard Key | Function |
|---|---|
| Right Arrow (→) | Move to the next image |
| Left Arrow (←) | Move to the previous image |
| Escape (Esc) | Close the lightbox |

### 5. Smooth Animations and Hover Effects

CSS transitions and hover effects improve the visual experience.

Examples include:
- Image hover effects.
- Smooth transitions.
- Interactive gallery elements.
- Lightbox presentation effects.

---

## 🛠️ Technologies Used

### 1. HTML5 – Structure

HTML stands for HyperText Markup Language.

It defines the structure and content of a webpage.

**Application in this project:**
- Creating the image gallery container.
- Organizing image elements.
- Defining the lightbox structure.
- Creating navigation buttons.
- Structuring the webpage.

Example:

```html
<div class="gallery">
    <img src="images/image1.jpg" alt="Gallery Image 1">
    <img src="images/image2.jpg" alt="Gallery Image 2">
    <img src="images/image3.jpg" alt="Gallery Image 3">
</div>
```

### 2. CSS3 – Styling and Layout

CSS stands for Cascading Style Sheets.

It controls the visual presentation, spacing, layout, and responsiveness of webpages.

**CSS concepts used:**

**CSS Grid**

CSS Grid is a two-dimensional layout system that organizes elements into rows and columns.

Example:

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}
```

**Flexbox**

Flexbox is a layout system used to arrange elements along a row or column.

Example:

```css
.lightbox {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

**Responsive Media Queries**

Media queries apply different styles depending on the screen size.

Example:

```css
@media (max-width: 768px) {
    .gallery {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .gallery {
        grid-template-columns: 1fr;
    }
}
```

### 3. JavaScript – Functionality

JavaScript adds interactive behavior to webpages.

**Application in this project:**
- Detecting image clicks.
- Opening and closing the lightbox.
- Tracking the currently selected image.
- Navigating between images.
- Handling keyboard events.
- Updating the displayed image dynamically.

Example:

```javascript
let currentIndex = 0;

function showNextImage() {
    currentIndex++;
    // Update the displayed image
}

function showPreviousImage() {
    currentIndex--;
    // Update the displayed image
}
```

*This is an illustrative example of gallery navigation logic; refer to the actual `script.js` for the complete implementation.*

---

## 🧠 Important Web Development Concepts

### 1. DOM Manipulation

DOM stands for Document Object Model.

It represents an HTML document as a tree of objects that JavaScript can access and modify.

Example:

```javascript
const images = document.querySelectorAll(".gallery img");
```

This selects all image elements matching the specified CSS selector.

**Application:** Selecting gallery images and dynamically changing the image displayed inside the lightbox.

### 2. Event Handling

Event handling allows JavaScript to respond to actions performed by users.

Examples:
- Clicking an image.
- Clicking navigation buttons.
- Pressing keyboard keys.
- Clicking the close button.

Example:

```javascript
element.addEventListener("click", function () {
    console.log("Element clicked");
});
```

### 3. Keyboard Events

JavaScript provides keyboard events to detect user input.

Example:

```javascript
document.addEventListener("keydown", function(event) {
    console.log(event.key);
});
```

**Application:** Detecting Arrow Left, Arrow Right, and Escape keys to control the lightbox.

### 4. Array Indexing

An array is a data structure used to store multiple values in a single variable.

Image galleries commonly use arrays or collections to track images and their positions.

Example:

```javascript
const images = [
    "image1.jpg",
    "image2.jpg",
    "image3.jpg"
];

console.log(images[0]);
```

Output:

```text
image1.jpg
```

**Application:** Identifying the selected image and navigating through the gallery.

### 5. Responsive Web Design

Responsive Web Design ensures that a webpage adapts to different screen sizes.

Common techniques include:
- CSS Grid.
- Flexbox.
- Media queries.
- Flexible dimensions.
- Responsive image sizing.

### 6. CSS Transitions and Animations

CSS transitions create smooth visual changes when an element's properties change.

Example:

```css
.gallery img {
    transition: transform 0.3s ease;
}

.gallery img:hover {
    transform: scale(1.05);
}
```

**Application:** Adding smooth hover effects to gallery images.

---

## 📁 Project Structure

```text
CodeAlpha_image_gallery/
│
├── images/
│   └── Gallery images
│
├── index.html       # Image gallery webpage structure
├── style.css        # Gallery styling and responsive layout
├── script.js        # Lightbox and navigation functionality
│
└── README.md        # Project documentation
```

## ⚙️ How to Run the Project

### Prerequisites

- A modern web browser.
- Visual Studio Code or another code editor.
- Git (optional).

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/CodeAlpha_image_gallery.git
```

### Step 2: Navigate to the Project Folder

```bash
cd CodeAlpha_image_gallery
```

### Step 3: Open the Project

Open the project folder in Visual Studio Code.

### Step 4: Run the Application

Open `index.html` directly in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

No backend server or database configuration is required.

## 🧪 How to Test the Application

1. Open the image gallery in your browser.
2. Browse the images displayed in the grid.
3. Click any image to open the lightbox.
4. Click Next to view the following image.
5. Click Previous to return to the earlier image.
6. Press the Right Arrow key to navigate forward.
7. Press the Left Arrow key to navigate backward.
8. Press Escape to close the lightbox.
9. Resize the browser window to test responsive behavior.

## 🌟 Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing interactive frontend applications.
- Structuring webpages using HTML5.
- Styling layouts using CSS3.
- Creating responsive image grids using CSS Grid.
- Aligning elements using Flexbox.
- Implementing a lightbox image viewer.
- Managing image navigation using JavaScript.
- Understanding DOM manipulation.
- Handling mouse and keyboard events.
- Creating smooth transitions and hover effects.
- Designing responsive user interfaces.

## 🚀 Future Enhancements

Potential improvements include:

- Adding image filtering by category.
- Implementing image search.
- Adding zoom-in and zoom-out functionality.
- Supporting touch gestures for mobile navigation.
- Adding image captions and descriptions.
- Implementing lazy loading for better performance.
- Adding fullscreen browser API support.
- Providing downloadable images.

## 🙏 Acknowledgement

I sincerely thank **CodeAlpha** for providing the opportunity to develop an interactive image gallery and strengthen my frontend development skills through practical implementation.

This project helped me understand how HTML, CSS, and JavaScript work together to create responsive and interactive web applications.

---

**Author:** Bhuvaneshwari Rebba  
**Internship Organization:** CodeAlpha  
**Project:** Task 1 – Image Gallery  
**Domain:** Frontend Development

**GitHub Repository:** [CodeAlpha_image_gallery](https://github.com/Bhuvaneshwari244/CodeAlpha_image_gallery)

**LinkedIn:** [View Project Post](https://www.linkedin.com/posts/bhuvaneshwari-rebba-650800280_codealpha-internship-frontenddevelopment-activity-7410577051218272257-rhY4)

⭐ If you find this project useful, feel free to explore the repository!
