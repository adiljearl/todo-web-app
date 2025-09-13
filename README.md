# Todo Web App

A simple, elegant todo application built with vanilla HTML, CSS, and JavaScript. Features a modern design with local storage persistence and a responsive layout.

## Features

- ✅ Add new todo items
- ✅ Mark todos as complete/incomplete
- ✅ Delete individual todos
- ✅ Local storage persistence (todos survive browser refresh)
- ✅ Responsive design for mobile and desktop
- ✅ Modern gradient UI with smooth animations
- ✅ Real-time statistics (total todos, completed count)

## Project Structure

```
todo-web-app/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Styles and responsive design
├── js/
│   └── app.js         # Todo functionality and logic
├── src/               # Source files (for future development)
├── package.json       # Project metadata
└── README.md          # This file
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3.x (optional, for local server)

### Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd todo-web-app
   ```

2. Open the app in your browser:
   - **Option 1**: Double-click `index.html` to open directly in your browser
   - **Option 2**: Use a local server (recommended):
     ```bash
     npm run start
     # or
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`

## Usage

1. **Adding Todos**: Type your todo item in the input field and click "Add" or press Enter
2. **Completing Todos**: Click the checkbox next to any todo to mark it as complete
3. **Deleting Todos**: Hover over a todo item and click the "Delete" button
4. **Persistence**: Your todos are automatically saved to browser local storage

## Development

The app is built with vanilla technologies for simplicity and performance:

- **HTML5**: Semantic structure and accessibility
- **CSS3**: Modern styling with Flexbox, gradients, and animations
- **ES6+ JavaScript**: Class-based architecture with local storage integration

### Key Components

- `TodoApp` class: Main application logic
- Local storage integration for data persistence
- Responsive CSS with mobile-first approach
- Event-driven user interactions

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

## Contributing

1. Fork the project
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Future Enhancements

- [ ] Due dates and reminders
- [ ] Categories and tags
- [ ] Search and filter functionality
- [ ] Export/import todos
- [ ] Dark mode toggle
- [ ] Drag and drop reordering
- [ ] Backend integration with REST API

## Screenshots

The app features a modern, gradient-based design that's fully responsive and includes smooth animations for a delightful user experience.