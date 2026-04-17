# HEALTHBOX - Local Development Setup Guide

This guide will help you set up and run HEALTHBOX on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### Required Software

1. **Node.js** (v18.0.0 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js) or **pnpm** (optional, faster alternative)
   - Verify npm: `npm --version`
   - Install pnpm (optional): `npm install -g pnpm`

3. **Git** (for cloning the repository)
   - Download from: https://git-scm.com/
   - Verify installation: `git --version`

### System Requirements

- **Operating System**: Windows 10+, macOS 10.15+, or Linux
- **RAM**: 4GB minimum (8GB recommended)
- **Disk Space**: 500MB for dependencies and build files
- **Browser**: Modern browser (Chrome, Firefox, Safari, or Edge)

## Installation Steps

### Step 1: Clone or Download the Repository

**Option A: Using Git (Recommended)**
```bash
# Clone the repository
git clone https://github.com/yourusername/healthbox.git

# Navigate to the project directory
cd healthbox
```

**Option B: Download ZIP**
1. Download the project as a ZIP file
2. Extract it to your desired location
3. Open terminal/command prompt in the extracted folder

### Step 2: Install Dependencies

Run one of the following commands based on your package manager:

**Using npm (default):**
```bash
npm install
```

**Using pnpm (faster alternative):**
```bash
pnpm install
```

This will install all required packages including:
- React and React DOM
- React Router for navigation
- Tailwind CSS for styling
- Lucide React for icons
- Recharts for data visualization
- And many other dependencies

**Installation time:** Approximately 2-5 minutes depending on your internet speed.

### Step 3: Start the Development Server

After installation is complete, start the local development server:

**Using npm:**
```bash
npm run dev
```

**Using pnpm:**
```bash
pnpm dev
```

You should see output similar to:
```
  VITE v6.3.5  ready in 450 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Step 4: Open the Application

1. Open your web browser
2. Navigate to the URL shown in the terminal (typically `http://localhost:5173`)
3. You should see the HEALTHBOX login screen

## First Time Usage

### Demo Account

To quickly explore the app, use the demo account:
- **Email**: `demo@healthbox.com`
- **Password**: `demo123`

### Create Your Own Account

1. Click "Sign Up" on the login screen
2. Enter your email and password
3. Click "Create Account"
4. You'll be automatically logged in

**Note:** All data is stored locally in your browser's localStorage. Your credentials never leave your device.

## Available Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build production-ready files |
| `npm run preview` | Preview the production build locally |

## Development Features

### Hot Module Replacement (HMR)

The development server includes HMR, which means:
- Changes to your code are reflected instantly in the browser
- No need to manually refresh the page
- Component state is preserved during updates

### Development URLs

- **Local**: `http://localhost:5173` - Access from your machine
- **Network**: Use `npm run dev -- --host` to access from other devices on your network

## Troubleshooting

### Common Issues and Solutions

#### Issue: Port 5173 is already in use

**Solution:**
```bash
# Kill the process using the port (Windows)
netstat -ano | findstr :5173
taskkill /PID <process_id> /F

# Kill the process using the port (Mac/Linux)
lsof -ti:5173 | xargs kill -9

# Or specify a different port
npm run dev -- --port 3000
```

#### Issue: Module not found errors

**Solution:**
```bash
# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall dependencies
npm install
```

#### Issue: TypeScript errors

**Solution:**
- Ensure you're using Node.js v18 or higher
- Delete `node_modules` and reinstall
- Check that `tsconfig.json` exists in the root directory

#### Issue: Blank screen on load

**Solution:**
1. Open browser Developer Tools (F12)
2. Check the Console tab for errors
3. Clear browser cache and localStorage
4. Hard refresh the page (Ctrl+Shift+R or Cmd+Shift+R)

#### Issue: Camera scanner not working

**Solution:**
- Ensure you're using HTTPS or localhost
- Grant camera permissions when prompted
- Check browser console for specific errors

### Browser Console

If you encounter issues, check the browser console:
1. Press F12 (Windows/Linux) or Cmd+Option+I (Mac)
2. Click the "Console" tab
3. Look for error messages in red

## Project Structure

```
healthbox/
├── public/                 # Static assets
│   └── favicon.svg        # App icon
├── src/
│   ├── app/
│   │   ├── components/    # React components
│   │   ├── contexts/      # React contexts
│   │   ├── pages/         # Page components
│   │   ├── utils/         # Utility functions
│   │   ├── routes.tsx     # Route configuration
│   │   └── App.tsx        # Root component
│   ├── styles/            # Global styles
│   └── main.tsx           # Application entry point
├── index.html             # HTML template
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Vite configuration
└── README.md              # Project documentation
```

## Building for Production

### Create Production Build

```bash
npm run build
```

This creates optimized files in the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

This serves the production build locally for testing.

### Deploy to Static Hosting

The built files in `dist/` can be deployed to:
- **Netlify**: Drag and drop the `dist` folder
- **Vercel**: Connect your Git repository
- **GitHub Pages**: Use the built-in GitHub Actions
- **Any static host**: Upload the contents of `dist/`

## Environment Variables (Optional)

If you need to add environment variables:

1. Create a `.env` file in the root directory
2. Add variables with `VITE_` prefix:
   ```
   VITE_API_URL=https://api.example.com
   VITE_APP_NAME=HEALTHBOX
   ```
3. Access in code: `import.meta.env.VITE_API_URL`

**Note:** Never commit `.env` files with sensitive data!

## Data Storage

HEALTHBOX uses browser localStorage for data persistence:

- **Location**: Browser's localStorage API
- **Scope**: Per domain and browser
- **Capacity**: ~5-10MB depending on browser
- **Persistence**: Data survives page refreshes but not browser data clearing

### Clearing Data

To reset the app completely:
1. Open browser DevTools (F12)
2. Go to Application > Storage > Local Storage
3. Select your localhost domain
4. Click "Clear All"
5. Refresh the page

Or use the "Clear All Database Data" button in Settings.

## Tips for Development

### VS Code Extensions (Recommended)

- **ES7+ React/Redux/React-Native snippets** - Code snippets
- **Tailwind CSS IntelliSense** - Tailwind class suggestions
- **TypeScript Vue Plugin (Volar)** - Better TypeScript support
- **ESLint** - Code quality
- **Prettier** - Code formatting

### Keyboard Shortcuts

- **Ctrl+C** (in terminal) - Stop the dev server
- **Ctrl+Shift+R** (browser) - Hard reload
- **F12** (browser) - Open DevTools

### Performance

For the best development experience:
- Use a modern browser (Chrome/Edge recommended)
- Close unnecessary browser tabs
- Ensure good internet connection for initial setup

## Getting Help

If you encounter issues:

1. **Check this guide** for common solutions
2. **Review error messages** in the terminal and browser console
3. **Check Node.js version**: Ensure you're using v18+
4. **Clear cache**: Delete `node_modules` and reinstall
5. **Search issues**: Look for similar problems in documentation

## Next Steps

After successful setup:

1. ✅ Explore the Dashboard and features
2. ✅ Try the camera scanner functionality
3. ✅ Add some medications
4. ✅ Check out the Health Score page
5. ✅ Customize settings for accessibility
6. ✅ Review the code structure
7. ✅ Start building your own features!

---

**Happy Coding! 🚀**

If you have questions or need help, refer to the main README.md or create an issue in the repository.
