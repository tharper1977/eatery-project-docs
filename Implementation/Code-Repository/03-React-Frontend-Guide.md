# React Frontend Solution Creation Guide
## EateryBook Platform - Next.js + TypeScript Template

**Version:** 1.0  
**Last Updated:** February 8, 2026  
**Owner:** Lead Frontend Engineer  
**Audience:** Frontend Engineers

---

## ?? Prerequisites

### Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | 20.x LTS | Runtime environment |
| **npm** | 10.x+ | Package manager |
| **VS Code** | Latest | Primary editor |
| **Git** | 2.40+ | Version control |
| **Docker Desktop** | Latest | Local development |

### Verify Installation

```bash
node --version  # v20.x
npm --version   # 10.x
git --version
```

---

## Solution Structure

### Feature-Based Architecture

```mermaid
graph TB
    subgraph App["Next.js App Router"]
        Layout["app/layout.tsx<br/>Root Layout"]
        HomePage["app/page.tsx<br/>Home Page"]
        
        subgraph Routes["Route Groups"]
            AuthRoutes["(auth)/<br/>Login, Register"]
            RestRoutes["(restaurant)/<br/>Browse, Details"]
            ResRoutes["(reservation)/<br/>Book, Manage"]
        end
    end
    
    subgraph Features["Feature-Based Modules"]
        Auth["features/authentication/"]
        Restaurant["features/restaurants/"]
        Reservation["features/reservations/"]
    end
    
    subgraph FeatureStructure["Feature Module Structure"]
        Components["components/<br/>LoginForm, RestaurantCard"]
        Hooks["hooks/<br/>useAuth, useRestaurants"]
        Services["services/<br/>authService, restaurantService"]
        Store["store/<br/>authSlice, restaurantSlice"]
        Types["types/<br/>User, Restaurant"]
    end
    
    subgraph Shared["Shared Resources"]
        SharedComponents["shared/components/<br/>Button, Input, Modal"]
        SharedHooks["shared/hooks/<br/>useApi, useDebounce"]
        SharedUtils["shared/utils/<br/>formatDate, validation"]
        SharedTypes["shared/types/<br/>ApiResponse, PaginatedList"]
    end
    
    subgraph State["State Management"]
        Redux["Redux Store<br/>Global State"]
        ReactQuery["React Query<br/>Server State"]
    end
    
    subgraph External["External APIs"]
        UserAPI["User Service API<br/>http://localhost:5001"]
        RestAPI["Restaurant Service API<br/>http://localhost:5002"]
        ResAPI["Reservation Service API<br/>http://localhost:5003"]
    end
    
    Layout --> HomePage
    HomePage --> Routes
    
    Routes --> AuthRoutes
    Routes --> RestRoutes
    Routes --> ResRoutes
    
    AuthRoutes --> Auth
    RestRoutes --> Restaurant
    ResRoutes --> Reservation
    
    Auth --> FeatureStructure
    Restaurant --> FeatureStructure
    Reservation --> FeatureStructure
    
    Components --> SharedComponents
    Hooks --> SharedHooks
    Services --> SharedUtils
    Types --> SharedTypes
    
    Services --> State
    State --> Redux
    State --> ReactQuery
    
    Services --> External
    External --> UserAPI
    External --> RestAPI
    External --> ResAPI
    
    style App fill:#e3f2fd
    style Features fill:#e8f5e9
    style FeatureStructure fill:#fff3e0
    style Shared fill:#f3e5f5
    style State fill:#fff9c4
    style External fill:#ffebee
```

**Feature Module Example: Authentication**

```
eaterybook-web/
??? src/
?   ??? features/
?   ?   ??? authentication/
?   ?   ?   ??? components/
?   ?   ?   ?   ??? LoginForm.tsx
?   ?   ?   ?   ??? RegisterForm.tsx
?   ?   ?   ?   ??? PasswordReset.tsx
?   ?   ?   ??? hooks/
?   ?   ?   ?   ??? useAuth.ts
?   ?   ?   ?   ??? useUser.ts
?   ?   ?   ??? services/
?   ?   ?   ?   ??? authService.ts
?   ?   ?   ??? store/
?   ?   ?   ?   ??? authSlice.ts
?   ?   ?   ??? types/
?   ?   ?       ??? User.ts
?   ?   ?       ??? AuthResponse.ts
```

---

## Creation Script

### PowerShell Script

```powershell
# Create-EateryBookFrontend.ps1

param(
    [Parameter(Mandatory=$false)]
    [string]$ProjectName = "eaterybook-web"
)

Write-Host "Creating EateryBook Frontend..." -ForegroundColor Green

# Create Next.js app with TypeScript
npx create-next-app@latest $ProjectName `
  --typescript `
  --tailwind `
  --eslint `
  --app `
  --src-dir `
  --import-alias "@/*"

cd $ProjectName

# Install dependencies
Write-Host "`nInstalling additional dependencies..." -ForegroundColor Yellow

npm install --save `
  @reduxjs/toolkit react-redux `
  @tanstack/react-query `
  axios `
  @mui/material @mui/icons-material @emotion/react @emotion/styled `
  react-hook-form yup @hookform/resolvers `
  date-fns

# Install dev dependencies
npm install --save-dev `
  @testing-library/react @testing-library/jest-dom @testing-library/user-event `
  @types/jest jest jest-environment-jsdom `
  prettier eslint-config-prettier `
  husky lint-staged

# Create directory structure
Write-Host "`nCreating directory structure..." -ForegroundColor Yellow

New-Item -ItemType Directory -Force -Path "src/features/authentication/components" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/authentication/hooks" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/authentication/services" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/authentication/store" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/authentication/types" | Out-Null

New-Item -ItemType Directory -Force -Path "src/features/restaurants/components" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/restaurants/hooks" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/restaurants/services" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/restaurants/store" | Out-Null

New-Item -ItemType Directory -Force -Path "src/features/reservations/components" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/reservations/hooks" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/reservations/services" | Out-Null
New-Item -ItemType Directory -Force -Path "src/features/reservations/store" | Out-Null

New-Item -ItemType Directory -Force -Path "src/shared/components" | Out-Null
New-Item -ItemType Directory -Force -Path "src/shared/hooks" | Out-Null
New-Item -ItemType Directory -Force -Path "src/shared/utils" | Out-Null
New-Item -ItemType Directory -Force -Path "src/shared/constants" | Out-Null
New-Item -ItemType Directory -Force -Path "src/shared/types" | Out-Null

New-Item -ItemType Directory -Force -Path "src/store" | Out-Null
New-Item -ItemType Directory -Force -Path "tests/unit" | Out-Null
New-Item -ItemType Directory -Force -Path "tests/e2e" | Out-Null

Write-Host "`n? Frontend project created successfully!" -ForegroundColor Green
Write-Host "Next: npm run dev" -ForegroundColor Cyan
```

### Bash Script

```bash
#!/bin/bash
# create-eaterybook-frontend.sh

PROJECT_NAME="${1:-eaterybook-web}"

echo "Creating EateryBook Frontend..."

# Create Next.js app
npx create-next-app@latest $PROJECT_NAME \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*"

cd $PROJECT_NAME

# Install dependencies
echo "Installing additional dependencies..."
npm install --save \
  @reduxjs/toolkit react-redux \
  @tanstack/react-query \
  axios \
  @mui/material @mui/icons-material @emotion/react @emotion/styled \
  react-hook-form yup @hookform/resolvers \
  date-fns

npm install --save-dev \
  @testing-library/react @testing-library/jest-dom @testing-library/user-event \
  @types/jest jest jest-environment-jsdom \
  prettier eslint-config-prettier \
  husky lint-staged

# Create directory structure
echo "Creating directory structure..."
mkdir -p src/features/{authentication,restaurants,reservations}/{components,hooks,services,store,types}
mkdir -p src/shared/{components,hooks,utils,constants,types}
mkdir -p src/store
mkdir -p tests/{unit,e2e}

echo "? Frontend project created successfully!"
echo "Next: npm run dev"
```

---

## Key Configuration Files

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "preserve",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "allowJs": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "incremental": true,
    "paths": {
      "@/*": ["./src/*"],
      "@/features/*": ["./src/features/*"],
      "@/shared/*": ["./src/shared/*"],
      "@/store/*": ["./src/store/*"],
      "@/types/*": ["./src/types/*"]
    },
    "plugins": [
      {
        "name": "next"
      }
    ]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### .eslintrc.json

```json
{
  "extends": [
    "next/core-web-vitals",
    "plugin:@typescript-eslint/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn",
    "react/prop-types": "off",
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

### .prettierrc

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false
}
```

---

## Naming Conventions

### Files and Directories

```
Components: PascalCase .tsx
Hooks: camelCase .ts (e.g., useAuth.ts)
Services: camelCase .ts (e.g., authService.ts)
Types: PascalCase .ts (e.g., User.ts)
Utils: camelCase .ts (e.g., formatDate.ts)
Constants: UPPER_SNAKE_CASE .ts (e.g., API_ROUTES.ts)
```

### Namespace: Feature-Based

```typescript
// Authentication feature
@/features/authentication/components/LoginForm
@/features/authentication/hooks/useAuth
@/features/authentication/services/authService
@/features/authentication/store/authSlice
@/features/authentication/types/User

// Restaurants feature
@/features/restaurants/components/RestaurantCard
@/features/restaurants/hooks/useRestaurants
@/features/restaurants/services/restaurantService
@/features/restaurants/store/restaurantSlice
```

---

## Development Tools

### VS Code Extensions

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "dsznajder.es7-react-js-snippets",
    "ms-vscode.vscode-typescript-next",
    "formulahendry.auto-rename-tag",
    "christian-kohler.path-intellisense"
  ]
}
```

### Package.json Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "format": "prettier --write \"**/*.{ts,tsx,json,md}\"",
    "type-check": "tsc --noEmit"
  }
}
```

---

## Frontend Creation Flow

```mermaid
graph TB
    Start([Run Script])
    
    subgraph CreateApp["Create Next.js App"]
        NextJS["npx create-next-app<br/>--typescript --tailwind --eslint"]
        AppStructure["App Router Structure"]
    end
    
    subgraph InstallDeps["Install Dependencies"]
        Redux["Redux Toolkit + React Redux"]
        ReactQuery["@tanstack/react-query"]
        UI["Material-UI + Emotion"]
        Forms["React Hook Form + Yup"]
        Utils["date-fns, axios"]
    end
    
    subgraph InstallDevDeps["Install Dev Dependencies"]
        Testing["@testing-library/react"]
        Jest["Jest + jest-environment-jsdom"]
        Prettier["Prettier + eslint-config-prettier"]
        Husky["Husky + lint-staged"]
    end
    
    subgraph CreateDirs["Create Directory Structure"]
        Features["features/<br/>(authentication, restaurants, reservations)"]
        Shared["shared/<br/>(components, hooks, utils)"]
        Store["store/<br/>(Redux configuration)"]
        Tests["tests/<br/>(unit, integration, e2e)"]
    end
    
    subgraph CreateConfigs["Create Configuration Files"]
        TSConfig["tsconfig.json"]
        ESLint[".eslintrc.json"]
        PrettierConfig[".prettierrc"]
        NextConfig["next.config.js"]
    end
    
    subgraph Finalize["Finalize"]
        Install["npm install"]
        Build["npm run build"]
        Success["? Frontend Ready!"]
    end
    
    Start --> CreateApp
    CreateApp --> NextJS
    NextJS --> AppStructure
    
    AppStructure --> InstallDeps
    InstallDeps --> Redux
    Redux --> ReactQuery
    ReactQuery --> UI
    UI --> Forms
    Forms --> Utils
    
    Utils --> InstallDevDeps
    InstallDevDeps --> Testing
    Testing --> Jest
    Jest --> Prettier
    Prettier --> Husky
    
    Husky --> CreateDirs
    CreateDirs --> Features
    Features --> Shared
    Shared --> Store
    Store --> Tests
    
    Tests --> CreateConfigs
    CreateConfigs --> TSConfig
    TSConfig --> ESLint
    ESLint --> PrettierConfig
    PrettierConfig --> NextConfig
    
    NextConfig --> Finalize
    Finalize --> Install
    Install --> Build
    Build --> Success
    
    style CreateApp fill:#e3f2fd
    style InstallDeps fill:#fff3e0
    style InstallDevDeps fill:#e8f5e9
    style CreateDirs fill:#f3e5f5
    style CreateConfigs fill:#fff9c4
    style Success fill:#c8e6c9
```

### Data Flow Pattern

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant Hook
    participant Service
    participant ReactQuery
    participant Redux
    participant API
    
    User->>Component: Interact (Click, Type)
    Component->>Hook: Call Custom Hook
    Hook->>Service: Call Service Method
    Service->>ReactQuery: Check Cache
    
    alt Cache Hit
        ReactQuery-->>Service: Return Cached Data
    else Cache Miss
        Service->>API: HTTP Request
        API-->>Service: JSON Response
        Service->>ReactQuery: Update Cache
    end
    
    Service-->>Hook: Return Data
    Hook->>Redux: Update Global State (if needed)
    Redux-->>Component: State Change
    Component-->>User: Re-render UI
    
    Note over User,API: Optimistic updates for better UX
```

**Example: Restaurant Search**

```typescript
// 1. Component
function RestaurantSearch() {
  const { restaurants, isLoading } = useRestaurants({ city: 'Austin' });
  // Render UI
}

// 2. Custom Hook
function useRestaurants(filters) {
  return useQuery({
    queryKey: ['restaurants', filters],
    queryFn: () => restaurantService.search(filters)
  });
}

// 3. Service
async function search(filters) {
  const response = await axios.get('http://localhost:5002/api/restaurants', {
    params: filters
  });
  return response.data;
}
```

### PowerShell Script

````````
