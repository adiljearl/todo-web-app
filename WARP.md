# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a vanilla JavaScript todo web application built without frameworks or build tools. The app uses HTML5, CSS3, and ES6+ JavaScript with browser localStorage for persistence. It follows a class-based architecture with the `TodoApp` class as the main controller.

## Development Commands

### Running the Application
```bash
# Start local development server (recommended)
npm run start
# or
npm run dev
# Then visit http://localhost:8000

# Alternative: Open directly in browser
open index.html
```

### Testing
- No automated testing framework is configured
- Test manually by opening the app in a browser
- To test localStorage persistence: add todos, refresh the page, verify todos persist

## Architecture & Code Structure

### Core Architecture
- **Single Page Application**: All functionality in one HTML file with separate CSS and JS files
- **Class-based JavaScript**: `TodoApp` class handles all application logic
- **Event-driven interactions**: Uses addEventListener for user input handling
- **Local storage persistence**: All todos are saved to `localStorage` as JSON

### Key Components
- **TodoApp class** (`js/app.js`): Main application controller
  - Manages todo data array and localStorage synchronization
  - Handles all CRUD operations (create, read, update, delete)
  - Controls DOM rendering and event handling
  - Maintains statistics (total/completed counts)

### Data Model
```javascript
// Todo item structure
{
    id: Date.now(),           // Unique identifier (timestamp)
    text: string,            // Todo description
    completed: boolean,      // Completion status
    createdAt: ISO string    // Creation timestamp
}
```

### DOM Structure
- **Container**: Single container with header and main sections
- **Add Todo**: Input field with add button
- **Todo List**: Dynamic `<ul>` populated by JavaScript
- **Stats**: Real-time counters for total and completed todos

## Important Implementation Details

### Local Storage Integration
- All todos are persisted to `localStorage` under the key `'todos'`
- Data is automatically saved on every change (add, toggle, delete)
- App loads existing todos on initialization
- No backend or API integration

### Security Measures
- HTML escaping implemented via `escapeHtml()` method to prevent XSS
- User input validation (empty string check)
- Confirmation dialogs for destructive actions (delete, clear)

### Responsive Design
- Mobile-first CSS approach with media queries
- Flexbox-based layouts throughout
- Touch-friendly button sizes and hover states
- Gradient backgrounds with modern animations

### Browser Compatibility
Targets modern browsers (Chrome 60+, Firefox 55+, Safari 11+, Edge 79+) with ES6+ features including:
- Arrow functions
- Template literals
- Destructuring
- Classes
- Local storage API

## File Relationships

- `index.html`: Entry point, includes CSS and JS files
- `css/style.css`: Complete styling including responsive breakpoints
- `js/app.js`: All application logic in TodoApp class plus initialization
- `package.json`: Minimal configuration with start scripts only

## Extending the Application

When adding new features:
- Add new methods to the `TodoApp` class for functionality
- Update the data model if new fields are needed
- Maintain localStorage synchronization with `saveTodos()`
- Add corresponding DOM manipulation in render methods
- Update CSS for new UI elements

The app is designed for easy extension as noted in the README's future enhancements list.