# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static website project for a law firm. The site will be built using modern web technologies and will include key sections such as:
- Homepage with firm introduction
- Attorney profiles
- Practice areas
- Contact information
- Blog/news section

## Development Setup

To work on this project, you'll need to:

1. Install Node.js (version 16 or higher)
2. Use npm or yarn for package management
3. The site will be built using HTML, CSS, and JavaScript with optional frameworks like React or Vue.js

## Key Directories and Files

- `/src` - Source files including HTML templates, CSS stylesheets, and JavaScript
- `/assets` - Media assets such as images, icons, and documents
- `/dist` - Built output files (to be generated during build process)
- `index.html` - Main landing page
- `style.css` or similar - Global styling

## Common Development Tasks

### Running the development server
```powershell
# Start local development server
npm run dev
```

### Building for production
```powershell
# Build optimized static files
npm run build
```

### Running tests
```powershell
# Run all tests
npm test
```

### Linting code
```powershell
# Check code quality
npm run lint
```

## Architecture Notes

This is a static site that will be hosted on a web server or CDN. The architecture follows modern web standards with:
- Responsive design for mobile and desktop
- Semantic HTML structure for accessibility
- Clean separation of concerns between content, presentation, and behavior