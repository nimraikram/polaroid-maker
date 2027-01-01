# Polaroid Photo Card Maker

An interactive, aesthetic web application that lets users transform any photo into a customizable Polaroid-style memory card and download it instantly as a high-quality PNG. Built purely with **HTML5 Canvas, CSS3, and Vanilla JavaScript**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Live Demo
[Try the Polaroid Photo Card Maker](https://nimraikram.github.io/polaroid-maker/)

## Features
- **Instant Photo Upload:** Upload any image directly from your phone or computer using the `FileReader` API.
- **Smart Auto-Cropping:** Automatically fits and centers photos cleanly inside the Polaroid frame without stretching or distortion.
- **Custom Captions & Dates:** Personalize each card with handwritten-style captions (`Caveat` font) and date stamps.
- **Live Photo Filters:** Choose from *Original*, *Warm Vintage*, *Classic B&W*, *Vibrant*, and *Soft Film* filters.
- **Aesthetic Frame Colors:** Switch between 5 curated frame palettes (*Classic White*, *Cream*, *Blush Pink*, *Baby Blue*, and *Retro Black*).
- **One-Click Download:** Exports the final customized Polaroid directly as a PNG file (`my-polaroid.png`) ready to share on WhatsApp or Instagram.
- **100% Client-Side & Private:** Photos are processed entirely inside your browser—nothing is ever uploaded to a server.

## Tech Stack
- **HTML5 Canvas API** – Real-time image rendering, cropping, filtering, and PNG export
- **CSS3** – Glassmorphism UI controls, responsive flexbox layout, and smooth hover transitions
- **JavaScript (ES6)** – `FileReader` API, live event handling, and dynamic canvas drawing
- **Google Fonts** – `Caveat` (handwritten captions) and `Poppins` (clean UI)

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/nimraikram/polaroid-maker.git](https://github.com/nimraikram/polaroid-maker.git)
