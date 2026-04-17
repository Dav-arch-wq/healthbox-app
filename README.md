# HEALTHBOX - Medication Management App

A comprehensive medication management app with AI-powered features including smart medication reminders, drug interaction checking, predictive adherence analysis, camera scanning, and accessibility-first design.

![HEALTHBOX](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?w=1200&h=400&fit=crop)

## 🌟 Features

### Core Functionality
- 🔐 **Local Authentication** - Secure user authentication with localStorage persistence
- 💊 **Medication Management** - Track medications, dosages, and schedules
- 📸 **Camera Scanner** - Scan medication labels and meals using AI-powered analysis
- 🤖 **AI-Powered Insights** - Smart reminders based on drug half-life and safety logic
- 🍎 **Food Pairing Suggestions** - Recommendations for better absorption and reduced side effects
- ⚠️ **Drug Interaction Checking** - Real-time alerts for potential medication interactions

### Advanced Features
- 📊 **Health Score Dashboard** - Track your adherence and overall health metrics
- 🎯 **Predictive Reminders** - Smart scheduling for busy days
- 🏃 **Exercise Recommendations** - Personalized fitness guidance based on medications
- 👨‍👩‍👧 **Care Circle** - Share medication info with family members and caregivers
- 🎮 **Gamification** - Med-streaks and rewards to encourage adherence
- 🗣️ **Voice Commands** - Hands-free operation for elderly users

### Accessibility
- ♿ **Accessibility First** - Large buttons, high contrast themes, and screen reader support
- 🔤 **Adjustable Font Sizes** - Customize text size for comfortable reading
- 🌙 **Dark Mode** - Easier on the eyes in low light conditions
- ⌨️ **Keyboard Navigation** - Full keyboard support throughout the app

### Integration Features (UI Only)
- 🏥 **EHR Integration** - Connect to Electronic Health Records
- ⌚ **Wearable Syncing** - Sync with fitness trackers
- 🔗 **Blockchain Storage** - Tamper-proof medication history
- 📡 **Offline Mode** - Full functionality without internet

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **pnpm** package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/healthbox.git
   cd healthbox
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   
   The app will be running at `http://localhost:5173` (or the port shown in your terminal)

### Other Commands

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

📚 **Need more details?** Check out:
- [🚀 Quick Start Guide](QUICK_START.md) - Get running in 5 minutes
- [📖 Detailed Setup Guide](SETUP.md) - Complete installation instructions
- [🏗️ Architecture Documentation](ARCHITECTURE.md) - Technical deep dive
- [🚢 Deployment Guide](DEPLOYMENT.md) - Deploy to production
- [🤝 Contributing Guide](CONTRIBUTING.md) - How to contribute

## 🎯 Demo Account

Try the app immediately with the pre-configured demo account:

- **Email**: `demo@healthbox.com`
- **Password**: `demo123`

Or create your own account to get started!

## 📁 Project Structure

```
healthbox/
├── src/
│   ├── app/
│   │   ├── components/        # Reusable React components
│   │   │   ├── ui/           # UI component library (shadcn/ui based)
│   │   │   ├── Layout.tsx    # Main app layout with navigation
│   │   │   ├── CameraScanner.tsx  # Camera scanning component
│   │   │   └── ...
│   │   ├── contexts/         # React context providers
│   │   │   └── AuthContext.tsx
│   │   ├── pages/            # Page components (routes)
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Medications.tsx
│   │   │   ├── Scanner.tsx
│   │   │   ├── HealthScore.tsx
│   │   │   ├── Settings.tsx
│   │   │   └── ...
│   │   ├── utils/            # Utility functions
│   │   │   ├── drugDatabase.ts
│   │   │   └── aiPredictions.ts
│   │   ├── routes.tsx        # React Router configuration
│   │   ├── types.ts          # TypeScript type definitions
│   │   └── App.tsx           # Root component
│   └── styles/               # Global styles
│       ├── index.css
│       ├── theme.css         # Design tokens
│       └── fonts.css
├── package.json
├── vite.config.ts            # Vite configuration
├── tsconfig.json             # TypeScript configuration
└── README.md
```

## 🛠️ Technology Stack

- **Framework**: React 18.3 with TypeScript
- **Build Tool**: Vite 6.3
- **Routing**: React Router 7.13
- **Styling**: Tailwind CSS 4.1
- **UI Components**: Radix UI primitives
- **Icons**: Lucide React
- **Charts**: Recharts
- **Notifications**: Sonner
- **Animations**: Motion (Framer Motion)
- **Data Storage**: Browser localStorage

## 💾 Data Storage

This app uses **localStorage** for all data persistence. This means:

✅ **Advantages:**
- Data is stored locally in your browser
- Works completely offline
- No external server or database required
- Data persists across browser sessions
- Privacy-focused - data never leaves your device

⚠️ **Considerations:**
- Data is tied to the specific browser and device
- Clearing browser data will delete all stored information
- Not suitable for multi-device sync without additional setup

### Storage Keys

The app uses the following localStorage keys:
- `saved-accounts` - User accounts and credentials
- `current-user` - Current logged-in user session

## 🎨 Design System

HEALTHBOX uses a custom design system with:

- **Primary Color**: Blue (`#0066CC`) - Trust and stability
- **Secondary Color**: Green (`#00AA66`) - Health and wellness
- **Accent Color**: Teal - Highlights and interactive elements
- **High Contrast Mode**: Enhanced visibility for accessibility
- **Large Touch Targets**: Minimum 44px for easy interaction
- **Responsive Typography**: Scales from 14px to 24px

## 📱 Features Overview

### Dashboard
Central hub showing:
- Quick action cards for scanning medications and meals
- Upcoming medication reminders
- Recent activity feed
- Health score overview

### Medications
- Add and manage your medication list
- View detailed drug information
- Set custom schedules
- Check for drug interactions

### Scanner
- Scan medication bottles and labels
- Scan meals for nutritional analysis
- AI-powered text recognition
- Real-time feedback and suggestions

### Health Score
- Adherence tracking and trends
- Health metrics visualization
- Gamification with streaks
- Progress insights

### Exercises
- Personalized exercise recommendations
- Safety considerations based on medications
- Activity tracking integration
- Guided workout plans

### Food Guide
- Medication-specific dietary guidance
- Food-drug interaction warnings
- Meal timing recommendations
- Nutritional tips

### Care Circle
- Add family members and caregivers
- Share medication schedules
- Emergency contact management
- Activity notifications

### Settings
- Accessibility customization
- Voice command preferences
- Account management
- Privacy controls

## ⚠️ Important Notes

**This is a demonstration application.** For production use with real patient data:

- ✋ Implement proper backend authentication
- 🔐 Use encrypted database storage
- 📋 Comply with healthcare regulations (HIPAA, GDPR, etc.)
- 🛡️ Add proper security measures for sensitive health information
- ⚕️ Never store real medical data in localStorage in production
- 👨‍⚕️ Consult with healthcare professionals for medical accuracy

## 🌐 Browser Compatibility

HEALTHBOX works best on modern browsers:
- Chrome/Edge (v90+)
- Firefox (v88+)
- Safari (v14+)

## 🤝 Contributing

This is a demonstration project. Feel free to fork and customize for your own use!

## 📄 License

This project is provided as-is for demonstration and educational purposes.

## 🆘 Support

For issues or questions:
1. Check existing issues in the repository
2. Review the documentation
3. Create a new issue with detailed information

## 🔮 Future Enhancements

Potential features for future versions:
- Real backend integration with secure API
- Multi-device synchronization
- Actual AI/ML models for predictions
- Integration with health devices and wearables
- Blockchain-based medication history
- Telemedicine integration
- Prescription refill automation

---

**Built with ❤️ for better medication management and health outcomes**