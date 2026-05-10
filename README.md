# goit-js-hw-08
A responsive image gallery with lightbox modal, built as part of the GoIT JavaScript Fundamentals course.
Demo

🔗 Live page
💻 Repository

Features

Gallery rendered dynamically from a JavaScript data array
Event delegation on the gallery container
Click on any image opens a full-size version in a modal window
Clicking outside images does nothing (delegation guard)
Smooth hover zoom effect on gallery images
Modal overlay powered by basicLightbox

Technologies

HTML5
CSS3 (Grid Layout)
JavaScript (ES6+)
basicLightbox v5.0.4

Project Structure
goit-js-hw-08/
├── css/
│   └── styles.css
├── js/
│   └── gallery.js
├── index.html
└── README.md
How It Works

The images array in gallery.js contains objects with preview, original, and description fields
Gallery markup is generated dynamically using .map() and inserted via insertAdjacentHTML
A single click listener on ul.gallery uses event delegation to handle all image clicks
On click, basicLightbox opens a modal with the full-size image from data-source
