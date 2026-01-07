# AGENTS.md - Coding Guidelines for Next.js 16 Project

This document provides comprehensive guidelines for coding agents working in this Next.js 16 repository. Follow these conventions to maintain code quality and consistency.

## 🏗️ Build, Lint, and Test Commands

### Development Server
```bash
npm run dev          # Start development server on http://localhost:3000
```

### Building
```bash
npm run build        # Build production bundle
npm run start        # Start production server (requires build first)
```

### Code Quality
```bash
npm run lint         # Run ESLint on all files
```

### Testing (To Be Implemented)
Since no testing framework is currently set up, agents should install and configure Jest with React Testing Library:

```bash
# Install testing dependencies
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom

# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run a single test file
npm test -- path/to/test-file.test.tsx

# Run tests with coverage
npm test -- --coverage

# Run specific test by name pattern
npm test -- -t "test name pattern"
```

### Type Checking
```bash
npx tsc --noEmit    # Type check without emitting files
```

## 📝 Code Style Guidelines

### TypeScript Configuration
- **Strict mode**: Enabled - all type checks must pass
- **Target**: ES2017 with modern ESNext features
- **JSX**: Use `react-jsx` (not `react-jsxdev`)
- **Path aliases**: Use `@/*` for imports from project root
- **Module resolution**: `bundler` mode for optimal Next.js compatibility

### Import Organization
```typescript
// 1. React imports first
import React from 'react';

// 2. Third-party libraries (alphabetically sorted)
import { useState, useEffect } from 'react';
import Image from 'next/image';

// 3. Local imports (use @/* aliases)
// Components
import { Button } from '@/components/ui/Button';
// Utils
import { formatDate } from '@/lib/utils';
// Types
import type { User } from '@/types/user';

// Group related imports with blank lines between groups
```

### Component Structure
```typescript
// Use named exports for components
export default function ComponentName({ prop }: ComponentProps) {
  // Component logic here
}

// For complex components, use early returns and proper TypeScript types
interface ComponentProps {
  title: string;
  onClick?: () => void;
}

export default function MyComponent({ title, onClick }: ComponentProps) {
  if (!title) return null;

  return (
    <div>
      <h1>{title}</h1>
      {onClick && <button onClick={onClick}>Click me</button>}
    </div>
  );
}
```

### Naming Conventions

#### Components and Files
- **Components**: PascalCase (`UserProfile.tsx`, `Button.tsx`)
- **Files**: kebab-case for utilities (`date-utils.ts`, `api-client.ts`)
- **Directories**: kebab-case (`user-profile/`, `api-routes/`)
- **Hooks**: camelCase with `use` prefix (`useUserData`, `useLocalStorage`)
- **Custom hooks**: Place in `hooks/` directory or co-locate with related components

#### Variables and Functions
```typescript
// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_ATTEMPTS = 3;
const API_BASE_URL = 'https://api.example.com';

// Functions: camelCase
function fetchUserData(userId: string) {}

// Variables: camelCase
const userName = 'John';
let isLoading = false;

// Boolean variables: prefix with is/has/can/should
const isAuthenticated = true;
const hasPermission = false;
const canEdit = true;
const shouldShowModal = false;
```

### TypeScript Best Practices

#### Type Definitions
```typescript
// Use interface for object shapes (especially for props)
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// Use type for unions, primitives, and complex types
type UserRole = 'admin' | 'user' | 'guest';
type ApiResponse<T> = {
  data: T;
  error?: string;
  status: number;
};

// Avoid any - use unknown or specific types
function processData(data: unknown) {
  if (typeof data === 'string') {
    return data.toUpperCase();
  }
  throw new Error('Invalid data type');
}
```

#### Generic Components
```typescript
interface SelectProps<T> {
  options: T[];
  value: T | null;
  onChange: (value: T) => void;
  renderOption: (option: T) => string;
}

export function Select<T>({ options, value, onChange, renderOption }: SelectProps<T>) {
  return (
    <select
      value={value ? renderOption(value) : ''}
      onChange={(e) => {
        const selected = options.find(opt => renderOption(opt) === e.target.value);
        if (selected) onChange(selected);
      }}
    >
      {options.map(option => (
        <option key={renderOption(option)} value={renderOption(option)}>
          {renderOption(option)}
        </option>
      ))}
    </select>
  );
}
```

### Error Handling
```typescript
// Use try-catch for async operations
async function fetchUser(userId: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      throw new Error(`Failed to fetch user: ${response.statusText}`);
    }
    return await response.json();
  } catch (error) {
    console.error('Error fetching user:', error);
    throw error; // Re-throw to let caller handle
  }
}

// Use error boundaries for React components
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Component error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <div>Something went wrong.</div>;
    }
    return this.props.children;
  }
}
```

### Styling with Tailwind CSS

#### Class Organization
```typescript
// Group related classes and use logical ordering
<div className="
  flex items-center justify-between
  w-full max-w-md
  p-4 rounded-lg
  bg-white border border-gray-200
  hover:bg-gray-50 transition-colors
  dark:bg-gray-800 dark:border-gray-700 dark:hover:bg-gray-700
">
  {/* Content */}
</div>

// Use responsive prefixes consistently
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Responsive grid */}
</div>

// Extract complex class combinations to constants
const buttonClasses = `
  px-4 py-2 rounded-md font-medium
  bg-blue-600 text-white
  hover:bg-blue-700 focus:ring-2 focus:ring-blue-500
  disabled:opacity-50 disabled:cursor-not-allowed
  transition-colors duration-200
`;

<button className={buttonClasses} disabled={isLoading}>
  {isLoading ? 'Loading...' : 'Submit'}
</button>
```

#### Dark Mode
- Always include dark mode variants using `dark:` prefix
- Use CSS custom properties for theme colors defined in `globals.css`
- Test components in both light and dark modes

### File Structure Conventions

```
app/
├── layout.tsx          # Root layout
├── page.tsx           # Home page
├── globals.css        # Global styles
└── (routes)/          # Route groups

components/
├── ui/                # Reusable UI components
├── forms/             # Form components
└── layout/            # Layout components

lib/
├── utils.ts           # Utility functions
├── constants.ts       # App constants
└── api/               # API client functions

types/
├── index.ts           # Type exports
└── api.ts             # API-related types

hooks/
├── useLocalStorage.ts
└── useAuth.ts
```

### Performance Best Practices

#### Image Optimization
```typescript
// Always use Next.js Image component with proper sizing
<Image
  src="/hero-image.jpg"
  alt="Hero image"
  width={800}
  height={400}
  priority // For above-the-fold images
  placeholder="blur" // With blurDataURL for better UX
/>
```

#### Code Splitting
```typescript
// Use dynamic imports for heavy components
const HeavyComponent = dynamic(() => import('@/components/HeavyComponent'), {
  loading: () => <div>Loading...</div>,
  ssr: false // If component requires browser-only APIs
});
```

#### Memoization
```typescript
// Memoize expensive calculations
const expensiveValue = useMemo(() => {
  return heavyComputation(props.data);
}, [props.data]);

// Memoize callbacks
const handleClick = useCallback(() => {
  doSomething(props.id);
}, [props.id]);
```

### Accessibility (a11y)
```typescript
// Always include semantic HTML and ARIA attributes
<button
  aria-label="Close modal"
  aria-expanded={isOpen}
  onClick={handleClose}
>
  <XIcon aria-hidden="true" />
</button>

// Use proper heading hierarchy
<h1>Main Title</h1>
<section>
  <h2>Section Title</h2>
  <h3>Subsection Title</h3>
</section>
```

### Testing Guidelines (When Implemented)

#### Component Testing
```typescript
// Use describe blocks for component suites
describe('Button', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

#### Custom Hook Testing
```typescript
describe('useLocalStorage', () => {
  it('returns initial value', () => {
    const { result } = renderHook(() => useLocalStorage('key', 'initial'));
    expect(result.current[0]).toBe('initial');
  });

  it('persists value to localStorage', () => {
    const { result } = renderHook(() => useLocalStorage('key', 'initial'));
    act(() => {
      result.current[1]('updated');
    });
    expect(localStorage.getItem('key')).toBe('"updated"');
  });
});
```

### Commit Message Conventions
```
feat: add user authentication feature
fix: resolve memory leak in data fetching
docs: update API documentation
style: format code with prettier
refactor: simplify user validation logic
test: add unit tests for utils functions
chore: update dependencies
```

### Pre-commit Hooks
Ensure code passes all checks before committing:
1. ESLint passes (`npm run lint`)
2. TypeScript compilation succeeds (`npx tsc --noEmit`)
3. Tests pass (when implemented)
4. Code is properly formatted

This document should be updated as the project evolves and new conventions are established.