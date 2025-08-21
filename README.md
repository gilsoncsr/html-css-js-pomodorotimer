# Pomodoro Timer

A modern and functional Pomodoro timer application built with vanilla JavaScript, featuring audio controls and dark/light mode toggle.

## 🎯 Project Overview

This project is a complete Pomodoro timer implementation that helps users manage their time using the Pomodoro Technique. It includes audio feedback, theme switching, and a clean, intuitive interface.

## 🛠️ Technologies Used

- **HTML5** - Semantic structure and accessibility
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript** - ES6+ modules and modern JS features
- **Web Audio API** - Sound management and playback
- **Local Storage** - Theme persistence
- **Phosphor Icons** - Modern icon library

## 📁 Project Structure

```
html-css-js-pomodorotimer/
├── index.html                    # Main HTML file
├── style.css                     # CSS styles
├── src/                          # JavaScript source code
│   ├── main.js                   # Application entry point
│   ├── toggle-mode.js            # Theme switching functionality
│   └── FocusTimer/               # Core timer module
│       ├── index.js              # Timer initialization
│       ├── state.js              # Application state management
│       ├── elements.js           # DOM element references
│       ├── actions.js            # Timer actions and controls
│       ├── events.js             # Event listeners
│       ├── timer.js              # Timer logic and countdown
│       └── sounds.js             # Audio management
├── assets/                       # Audio files
│   ├── bg-audio.mp3             # Background music
│   ├── button-press.wav         # Button click sound
│   └── kichen-timer.mp3         # Timer completion sound
└── README.md                     # Project documentation
```

## ⏰ Timer Features

- **25-minute Pomodoro sessions** (configurable)
- **Play/Pause functionality** with visual feedback
- **Reset timer** to initial state
- **Audio feedback** for timer completion
- **Background music** option
- **Dark/Light mode** toggle with persistence

## 🎨 Design Features

- **Clean Interface**: Minimalist design focused on functionality
- **Responsive Design**: Works on desktop and mobile devices
- **Theme Switching**: Dark and light mode support
- **Visual Feedback**: Clear button states and timer display
- **Accessibility**: Screen reader friendly with proper ARIA labels

## 🚀 How to Run

1. Clone or download the project
2. Open `index.html` in your web browser
3. No build process required - pure HTML/CSS/JS

## 🎵 Audio Features

- **Timer Completion**: Kitchen timer sound when session ends
- **Button Feedback**: Click sounds for better UX
- **Background Music**: Optional ambient audio
- **Volume Control**: Audio management system

## 📱 Responsive Design

The timer works seamlessly across devices:

- **Desktop**: Full-featured interface
- **Tablet**: Optimized touch controls
- **Mobile**: Compact layout with touch-friendly buttons

## 🔧 JavaScript Architecture

### Module Structure

- **State Management**: Centralized application state
- **Event Handling**: Clean event listener organization
- **Timer Logic**: Precise countdown implementation
- **Audio Management**: Web Audio API integration
- **Theme System**: Local storage persistence

### Key Features

- ✅ **ES6 Modules**: Modern JavaScript architecture
- ✅ **Event-Driven**: Clean event handling
- ✅ **State Management**: Centralized application state
- ✅ **Audio Integration**: Web Audio API usage
- ✅ **Local Storage**: Theme persistence
- ✅ **Accessibility**: Screen reader support

## 🎯 Pomodoro Technique

This timer implements the classic Pomodoro Technique:

- **25-minute work sessions**
- **5-minute short breaks**
- **15-minute long breaks** (after 4 sessions)
- **Focus on single tasks**

## 🎨 Theme System

- **Light Mode**: Clean, bright interface
- **Dark Mode**: Easy on the eyes
- **Persistence**: Remembers user preference
- **Smooth Transitions**: CSS transitions for theme switching

## 📝 Usage Instructions

1. **Start Timer**: Click the play button to begin
2. **Pause/Resume**: Use pause button to control timer
3. **Reset**: Stop and reset to 25:00
4. **Audio Toggle**: Enable/disable background music
5. **Theme Switch**: Toggle between light and dark modes

## 🔗 Dependencies

- **Phosphor Icons**: Modern icon library
- **Google Fonts**: Typography (if used)
- **Web Audio API**: Native browser audio support
