# HEALTHBOX Architecture Documentation

This document provides an overview of the HEALTHBOX application architecture, design patterns, and technical implementation details.

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Project Structure](#project-structure)
3. [Architecture Patterns](#architecture-patterns)
4. [Data Flow](#data-flow)
5. [State Management](#state-management)
6. [Routing](#routing)
7. [Styling System](#styling-system)
8. [Component Library](#component-library)
9. [Storage Strategy](#storage-strategy)
10. [Security Considerations](#security-considerations)

## Technology Stack

### Core Framework
- **React 18.3** - UI library with concurrent features
- **TypeScript 5.7** - Type-safe JavaScript
- **Vite 6.3** - Fast build tool and dev server

### Routing & Navigation
- **React Router 7.13** - Client-side routing with data APIs

### Styling
- **Tailwind CSS 4.1** - Utility-first CSS framework
- **Radix UI** - Headless UI components for accessibility
- **CSS Variables** - Theme customization

### UI Libraries
- **Lucide React** - Icon library (500+ icons)
- **Recharts** - Data visualization and charts
- **Sonner** - Toast notifications
- **Motion** - Animation library

### Development Tools
- **@tailwindcss/vite** - Tailwind integration
- **@vitejs/plugin-react** - React Fast Refresh

## Project Structure

```
healthbox/
├── public/                      # Static assets
│   └── favicon.svg             # App icon
│
├── src/
│   ├── main.tsx                # Application entry point
│   │
│   ├── app/
│   │   ├── App.tsx             # Root component
│   │   ├── routes.tsx          # Route configuration
│   │   ├── types.ts            # Global TypeScript types
│   │   │
│   │   ├── components/         # React components
│   │   │   ├── ui/            # Reusable UI components (shadcn/ui based)
│   │   │   │   ├── button.tsx
│   │   │   │   ├── card.tsx
│   │   │   │   ├── input.tsx
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── Layout.tsx      # Main app layout
│   │   │   ├── AuthLayout.tsx  # Auth pages layout
│   │   │   ├── ProtectedRoute.tsx
│   │   │   ├── CameraScanner.tsx
│   │   │   └── ...
│   │   │
│   │   ├── contexts/          # React Context providers
│   │   │   └── AuthContext.tsx # Authentication state
│   │   │
│   │   ├── pages/             # Page components (routes)
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── Signup.tsx
│   │   │   ├── Medications.tsx
│   │   │   ├── Scanner.tsx
│   │   │   ├── HealthScore.tsx
│   │   │   ├── Exercises.tsx
│   │   │   ├── FoodGuide.tsx
│   │   │   ├── CareCircle.tsx
│   │   │   └── Settings.tsx
│   │   │
│   │   └── utils/             # Utility functions
│   │       ├── drugDatabase.ts
│   │       └── aiPredictions.ts
│   │
│   └── styles/                # Global styles
│       ├── index.css          # Main stylesheet
│       ├── theme.css          # CSS variables & design tokens
│       ├── tailwind.css       # Tailwind directives
│       └── fonts.css          # Font imports
│
├── index.html                 # HTML template
├── package.json               # Dependencies & scripts
├── tsconfig.json              # TypeScript configuration
├── vite.config.ts             # Vite configuration
└── postcss.config.mjs         # PostCSS configuration
```

## Architecture Patterns

### Component Architecture

HEALTHBOX follows a **component-based architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│           App.tsx (Root)                │
│  ┌─────────────────────────────────┐   │
│  │   AuthProvider (Context)        │   │
│  │  ┌──────────────────────────┐   │   │
│  │  │  RouterProvider          │   │   │
│  │  │  ┌──────────────────┐    │   │   │
│  │  │  │  Layout          │    │   │   │
│  │  │  │  ┌────────────┐  │    │   │   │
│  │  │  │  │  Pages     │  │    │   │   │
│  │  │  │  └────────────┘  │    │   │   │
│  │  │  └──────────────────┘    │   │   │
│  │  └──────────────────────────┘   │   │
│  │  Toaster (Notifications)        │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### Design Patterns Used

1. **Container/Presentational Pattern**
   - Pages are containers (logic + state)
   - UI components are presentational (props + render)

2. **Context API Pattern**
   - AuthContext for global authentication state
   - Avoids prop drilling

3. **Compound Component Pattern**
   - Used in UI library (Card, Dialog, etc.)
   - Related components work together

4. **Hooks Pattern**
   - Custom hooks for reusable logic
   - useAuth() hook for authentication

## Data Flow

### Authentication Flow

```
┌─────────────┐
│   Login     │
│   Page      │
└──────┬──────┘
       │
       ├──────► AuthContext.login()
       │           │
       │           ├──────► Validate credentials
       │           │
       │           ├──────► Update localStorage
       │           │
       │           └──────► Set currentUser state
       │
       ├──────► Navigate to Dashboard
       │
       └──────► Protected by ProtectedRoute
```

### Data Storage Flow

```
User Action
    │
    ├──────► Component State Update
    │           │
    │           ├──────► localStorage.setItem()
    │           │
    │           └──────► Re-render UI
    │
    └──────► Context Update (if global)
                │
                └──────► All consumers re-render
```

## State Management

### Local State (useState)
Used for:
- Form inputs
- UI toggles
- Component-specific data

Example:
```typescript
const [medication, setMedication] = useState("");
```

### Context State (useContext)
Used for:
- Authentication state
- User profile
- Global settings

Example:
```typescript
const { currentUser, login, logout } = useAuth();
```

### Persistent State (localStorage)
Used for:
- User accounts
- Medication lists
- Health metrics
- App settings

Example:
```typescript
localStorage.setItem('saved-accounts', JSON.stringify(accounts));
```

## Routing

### Route Structure

```typescript
// routes.tsx
const router = createBrowserRouter([
  {
    path: "/",
    element: <ProtectedLayout />,
    children: [
      { path: "/", element: <Dashboard /> },
      { path: "/medications", element: <Medications /> },
      { path: "/scanner", element: <Scanner /> },
      { path: "/health-score", element: <HealthScore /> },
      { path: "/exercises", element: <Exercises /> },
      { path: "/food-guide", element: <FoodGuide /> },
      { path: "/care-circle", element: <CareCircle /> },
      { path: "/settings", element: <Settings /> },
    ],
  },
  {
    path: "/",
    element: <AuthLayout />,
    children: [
      { path: "/login", element: <Login /> },
      { path: "/signup", element: <Signup /> },
      { path: "/forgot-password", element: <ForgotPassword /> },
    ],
  },
]);
```

### Protected Routes

```typescript
// ProtectedRoute pattern
const ProtectedLayout = () => {
  const { currentUser, loading } = useAuth();
  
  if (loading) return <LoadingSpinner />;
  if (!currentUser) return <Navigate to="/login" />;
  
  return <Layout />;
};
```

## Styling System

### Tailwind Configuration

HEALTHBOX uses Tailwind CSS 4.0 with custom design tokens:

```css
/* theme.css */
@theme {
  --color-primary: #0066CC;      /* Blue */
  --color-secondary: #00AA66;    /* Green */
  --color-accent: #00BCD4;       /* Teal */
  
  --font-size-base: 16px;
  --spacing-unit: 0.25rem;
  --radius-base: 0.5rem;
}
```

### Component Styling Pattern

```tsx
// Consistent class patterns
<div className="p-4 bg-card rounded-lg border border-border">
  <h3 className="text-lg mb-2">Title</h3>
  <p className="text-sm text-muted-foreground">Description</p>
</div>
```

### Responsive Design

```tsx
// Mobile-first approach
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Responsive grid */}
</div>
```

## Component Library

### UI Components (shadcn/ui based)

All UI components are based on Radix UI primitives with custom styling:

- **Fully accessible**: ARIA labels, keyboard navigation
- **Themeable**: CSS variables for customization
- **Type-safe**: TypeScript interfaces
- **Composable**: Can be combined easily

Example component structure:
```typescript
// button.tsx
interface ButtonProps {
  variant?: "default" | "outline" | "ghost";
  size?: "sm" | "md" | "lg";
  children: React.ReactNode;
}

export const Button = ({ variant, size, children }: ButtonProps) => {
  return (
    <button className={cn(buttonVariants({ variant, size }))}>
      {children}
    </button>
  );
};
```

## Storage Strategy

### localStorage Schema

```typescript
// Storage keys
const STORAGE_KEYS = {
  SAVED_ACCOUNTS: 'saved-accounts',
  CURRENT_USER: 'current-user',
};

// Data structure
interface SavedAccount {
  user: {
    uid: string;
    email: string | null;
    displayName: string | null;
  };
  password: string;
  timestamp: number;
}
```

### Data Persistence

```typescript
// Write
const saveData = (key: string, data: any) => {
  localStorage.setItem(key, JSON.stringify(data));
};

// Read
const loadData = (key: string) => {
  const data = localStorage.getItem(key);
  return data ? JSON.parse(data) : null;
};
```

## Security Considerations

### Current Implementation (Demo)

⚠️ **For demonstration purposes only:**
- Plain text password storage
- Client-side only validation
- localStorage for sensitive data
- No encryption

### Production Requirements

For real healthcare applications:

1. **Backend Authentication**
   ```typescript
   // Replace localStorage with API calls
   const login = async (email: string, password: string) => {
     const response = await fetch('/api/auth/login', {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify({ email, password }),
     });
     const { token, user } = await response.json();
     // Store JWT token securely
   };
   ```

2. **Encryption**
   - TLS/SSL for data in transit
   - Database encryption at rest
   - Hash passwords (bcrypt, Argon2)

3. **HIPAA Compliance**
   - Audit logs
   - Access controls
   - Data encryption
   - Business Associate Agreements

## Performance Optimizations

### Code Splitting

```typescript
// Lazy loading pages
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Medications = lazy(() => import('./pages/Medications'));
```

### Memoization

```typescript
// Prevent unnecessary re-renders
const MedicationCard = memo(({ medication }: Props) => {
  return <Card>...</Card>;
});
```

### Bundle Optimization

```typescript
// vite.config.ts
rollupOptions: {
  output: {
    manualChunks: {
      'vendor-react': ['react', 'react-dom'],
      'vendor-ui': ['@radix-ui/...'],
    },
  },
}
```

## Testing Strategy (Future)

Recommended testing approach:

1. **Unit Tests**: Jest + React Testing Library
2. **Integration Tests**: Test user flows
3. **E2E Tests**: Playwright or Cypress
4. **Accessibility Tests**: axe-core

## Future Enhancements

Potential architectural improvements:

1. **State Management**: Zustand or Redux for complex state
2. **API Layer**: React Query for server state
3. **Form Management**: React Hook Form (already included)
4. **Validation**: Zod for schema validation
5. **Testing**: Comprehensive test suite
6. **CI/CD**: Automated testing and deployment

## Development Workflow

```mermaid
graph LR
    A[Local Development] --> B[Git Commit]
    B --> C[Push to GitHub]
    C --> D[CI/CD Pipeline]
    D --> E[Automated Tests]
    E --> F[Build]
    F --> G[Deploy]
```

## Additional Resources

- [React Documentation](https://react.dev)
- [React Router Docs](https://reactrouter.com)
- [Tailwind CSS Docs](https://tailwindcss.com)
- [Radix UI Docs](https://radix-ui.com)
- [Vite Documentation](https://vitejs.dev)

---

**Questions or suggestions?** Open an issue or contribute to the documentation!
