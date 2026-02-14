# WebGL Flower Drawing App

## Overview
An interactive WebGL-based flower drawing application. Users click anywhere on the canvas to grow animated flowers with stems, using Three.js and GLSL fragment shaders.

## Project Architecture
- **Type**: Static frontend (no backend)
- **Framework**: Vanilla JS with Three.js (loaded via CDN)
- **Rendering**: WebGL with custom GLSL shaders for flower generation
- **Structure**:
  - `src/` - Source files (HTML partial, JS, CSS)
  - `dist/` - Production-ready files served to users
    - `dist/index.html` - Main HTML file
    - `dist/script.js` - Three.js application logic
    - `dist/style.css` - Styles

## Running
- Served as static files from `dist/` directory using Python HTTP server on port 5000
- No build step required

## Deployment
- Static deployment serving the `dist/` directory
