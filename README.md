# Momentum Plugin Prototype for Blackboard

A comprehensive web design prototype showcasing Momentum—a motivational plugin designed to support students in online learning by helping them build better study habits and feel more emotionally connected to their learning journey.

## 🎯 Project Overview

Momentum works alongside learning platforms like Blackboard without requiring changes to course content. It uses existing data (login frequency, study time, etc.) to provide smart reminders, encouragement, and personal progress tracking.

## ✨ Key Features

### 1. 📅 Habit Coach
- **Study Streak Tracking**: Visual calendar showing daily study consistency
- **Streak Bonuses**: Rewards for maintaining consecutive study days
- **Gentle Reminders**: Encouraging notifications to maintain momentum
- **Progress Visualization**: Clear display of current streak and goals

### 2. 🎯 Quest Mode
- **Gamified Learning**: Turn content engagement into rewarding goals
- **XP System**: Earn experience points for completing tasks
- **Boss Battles**: Special challenges for major assignments
- **Progress Tracking**: Visual progress bars and achievement badges

### 3. 👥 Check-in Circles
- **Peer Support Groups**: Small study circles for regular check-ins
- **Social Learning**: Connect with classmates for motivation
- **Discussion Prompts**: Guided questions for meaningful interactions
- **Activity Feed**: Real-time updates from study partners

## 📱 Prototype Files

### 1. `momentum_plugin_wireframe.html` (Main Entry Point)
**Main Blackboard Interface**
- Realistic Blackboard Learn layout
- Course materials with interactive modules
- Momentum sidebar with live widgets
- Responsive design for desktop and tablet
- Interactive features:
  - Click modules to complete them
  - Navigate between Course Materials and Momentum Dashboard
  - Real-time XP tracking
  - Animated progress bars

### 2. `quests.html`
**Quest Library & Gamification**
- Complete quest library with categories (Daily, Weekly, Special)
- Interactive quest cards with progress tracking
- XP rewards and achievement system
- Quest filtering and detailed information
- Boss battles and special challenges

### 3. `circles.html`
**Check-in Circles & Peer Support**
- Study circle management and creation
- Real-time activity feeds
- Member avatars and engagement tracking
- Discussion prompts and peer interactions
- Circle creation modal with customization options

### 4. `habit-coach.html`
**Habit Building & Streak Tracking**
- Visual streak calendar with daily progress
- Study session logging with detailed forms
- Habit analytics and goal setting
- Motivation system and progress visualization
- Weekly/monthly habit tracking

### 5. `qr-code-generator.html`
**QR Code Generator for Mobile Testing**
- Simple web-based QR code generator
- Works with any hosted URL
- Perfect for mobile testing via QR code
- No installation required



## 🚀 How to Use the Prototype

### Getting Started
1. **Open Main Interface**: Open `momentum_plugin_wireframe.html` in a web browser
2. **Course Materials Page** (default):
   - Click on any module card to simulate completion
   - Watch the progress bar animate and XP increase
   - View the dashboard showing weekly progress
3. **Momentum Dashboard**:
   - Click "⚡ Momentum" in the navigation
   - Explore the three main widgets (Habit Coach, Quest Progress, Check-in Circles)
   - Click buttons to navigate to detailed pages

### Feature Pages
4. **Quest Library**: Click "View All Quests" → `quests.html`
   - Browse quests by category (Daily, Weekly, Special)
   - Start quests and track progress
   - View XP rewards and achievements
5. **Check-in Circles**: Click "Join Check-in" → `circles.html`
   - View study circles and member activity
   - Join discussions and create new circles
   - Track peer engagement and support
6. **Habit Coach**: Click "View Habit Coach" → `habit-coach.html`
   - Log study sessions with detailed forms
   - View streak calendar and progress
   - Set goals and view analytics



## 🎨 Design Features

### Visual Design
- **Authentic Blackboard Integration**: Realistic Blackboard Learn interface with proper styling
- **Plugin Indicators**: Visual indicators showing plugin is active and integrated
- **Modern UI**: Clean, professional interface with enhanced animations
- **Gradient Themes**: Purple-blue gradients for Momentum branding
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Smooth Animations**: Progress bars, hover effects, shimmer effects, and transitions
- **Plugin Settings**: Realistic settings panel for plugin configuration
- **Loading States**: Authentic loading animations and states

### User Experience
- **Intuitive Navigation**: Clear separation between Blackboard and Momentum features
- **Progressive Disclosure**: Information revealed as needed
- **Visual Feedback**: Immediate response to user actions
- **Accessibility**: High contrast, readable fonts, clear hierarchy

## 📊 Sample Course Content

The prototype uses **Business Analytics 101** as the sample course with:
- **Week 5: Predictive Modeling & Data Visualization**
- **Course Modules**:
  - Lecture Video: Predictive Modeling Basics (25 XP)
  - Chapter 5: Regression Analysis (20 XP)
  - Weekly Quiz: Predictive Models (50 XP)
  - Assignment: Data Visualization (75 XP)

## 🔧 Technical Implementation

### Frontend Technologies
- **HTML5**: Semantic structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive features and state management
- **Responsive Design**: Mobile-first approach

### Key JavaScript Features
- **State Management**: Track XP, streaks, and completed modules
- **Real-time Updates**: Dynamic content updates
- **Event Handling**: User interactions and navigation
- **Animation Control**: Progress bar animations and transitions

## 🎯 Prototype Highlights

### Interactive Elements
- **Clickable Modules**: Complete tasks to earn XP
- **Navigation**: Switch between Course Materials and Momentum Dashboard
- **Progress Tracking**: Real-time XP and streak updates
- **Notification System**: Simulated alerts and reminders

### Realistic Blackboard Integration
- **Authentic Layout**: Matches actual Blackboard Learn interface
- **Course Structure**: Realistic course materials and assignments
- **Navigation**: Standard Blackboard navigation with Momentum integration
- **Responsive Design**: Adapts to different screen sizes

## 🔮 Future Enhancements

### Potential Additions
- **Advanced Analytics**: Detailed study pattern analysis
- **Social Features**: More interactive peer connections
- **Personalization**: Adaptive recommendations based on behavior
- **Integration APIs**: Real Blackboard data integration
- **Mobile App**: Native mobile application
- **Instructor Dashboard**: Tools for educators to monitor engagement

### Technical Improvements
- **Backend Integration**: Real data persistence
- **Real-time Updates**: WebSocket connections
- **Advanced Animations**: More sophisticated UI effects
- **Accessibility**: WCAG compliance improvements

## 📝 Usage Notes

- This is a **prototype** for demonstration purposes
- All data is simulated and resets on page refresh
- Interactive elements show alerts to simulate real functionality
- The design prioritizes user experience and visual appeal
- Responsive design works best on modern browsers

## 🎉 Getting Started

### 📱 Mobile Testing with QR Code
1. **Upload files** to any free hosting service (GitHub Pages, Netlify, Vercel)
2. **Open `qr-code-generator.html`** in your browser
3. **Enter your hosted URL** and generate a QR code
4. **Scan the QR code** with your phone to test the prototype!

### 🖥️ Desktop Testing
1. **Open the main prototype**: `momentum_plugin_wireframe.html`
2. **Explore the interface**: Click around to see different features
3. **Interact with elements**: Click buttons and modules to see responses

The prototype demonstrates how Momentum can seamlessly integrate with existing learning platforms while providing meaningful engagement and motivation for students. 