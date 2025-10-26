# Pinterest Auto-Poster

## Overview

Pinterest Auto-Poster is a web application that automatically extracts product information (title, description, and images) from e-commerce URLs and facilitates the creation of Pinterest pins. The tool uses web scraping with Puppeteer to extract metadata from product pages across various e-commerce platforms (Amazon, AliExpress, eBay, Etsy, etc.) and provides a preview interface for users to review and customize the extracted data before posting to Pinterest.

The application is designed as a utility-focused productivity tool with emphasis on speed, simplicity, and privacy. It requires no user authentication or data persistence, operating as a stateless service that processes URLs on-demand.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework:** React with TypeScript
- **Routing:** Wouter (lightweight client-side routing)
- **State Management:** React hooks and TanStack Query for server state
- **UI Components:** Radix UI primitives with shadcn/ui components
- **Styling:** Tailwind CSS with custom design tokens

**Design System:**
- Material Design principles adapted for modern web aesthetics
- Custom theme system supporting light/dark modes via CSS variables
- Typography: Inter (primary) and JetBrains Mono (monospace)
- Responsive breakpoints: sm (640px), md (768px), lg (1024px)
- Container max-width: 56rem (max-w-4xl)

**Component Structure:**
- Single-page application (SPA) with modular component architecture
- Key components: Hero, UrlExtractor, PinterestPreview, Features, HowItWorks, Footer
- Form validation using react-hook-form with Zod schema validation
- Toast notifications for user feedback

**Rationale:** React provides component reusability and efficient DOM updates. Wouter offers lightweight routing without the overhead of React Router. TanStack Query manages server state caching and synchronization. The shadcn/ui approach allows component customization while maintaining consistency.

### Backend Architecture

**Technology Stack:**
- **Runtime:** Node.js with TypeScript
- **Framework:** Express.js
- **Web Scraping:** Puppeteer (headless Chrome automation)
- **Build Tool:** Vite for frontend, esbuild for backend bundling
- **Schema Validation:** Zod for runtime type checking

**API Design:**
- RESTful endpoint: `GET /api/extract?url={product_url}`
- Stateless request/response model
- No authentication or session management
- Response format: `{ success: boolean, data?: ProductData, error?: string }`

**Web Scraping Strategy:**
- Puppeteer launches headless Chrome instances for each extraction request
- User-agent spoofing to avoid bot detection
- Extraction priority: OpenGraph tags → Twitter Card tags → HTML elements
- Timeout: 30 seconds for page load
- Error handling for invalid URLs, timeouts, and extraction failures

**Rationale:** Puppeteer provides reliable extraction from JavaScript-heavy e-commerce sites that require browser rendering. Express offers minimal overhead for a simple API. Stateless design eliminates database dependencies and simplifies deployment.

### Data Storage Solutions

**Current Implementation:**
- No persistent data storage (stateless architecture)
- In-memory storage interface defined but not utilized
- MemStorage class serves as placeholder for future expansion

**Rationale:** The application's core functionality (URL extraction) doesn't require data persistence. Product data is extracted on-demand and only held in memory during the request lifecycle. This eliminates database overhead and privacy concerns.

### Authentication and Authorization

**Current Implementation:**
- No authentication or authorization mechanisms
- Public API endpoint accessible without credentials
- No user accounts or sessions

**Rationale:** The tool is designed as a free, privacy-focused utility. Requiring authentication would introduce friction and contradict the "no account required" value proposition. Future rate limiting could be implemented at infrastructure level if needed.

## External Dependencies

### Third-Party Services

**Pinterest API Integration:**
- Uses Pinterest's Pin Builder URL scheme: `https://www.pinterest.com/pin/create/button/`
- Parameters: url (source), media (image URL), description (title + description)
- Opens in popup window (750x550px)
- No API key required (client-side integration)

**Puppeteer:**
- Headless Chrome browser automation
- Launch arguments optimized for containerized environments (--no-sandbox, --disable-setuid-sandbox)
- GPU acceleration disabled for compatibility
- Window size: 1920x1080 for consistent rendering

### UI Component Libraries

**Radix UI:**
- Unstyled, accessible UI primitives
- Components: Dialog, Dropdown, Toast, Accordion, Select, etc.
- Provides keyboard navigation and ARIA attributes

**shadcn/ui:**
- Pre-styled component implementations built on Radix UI
- Customizable via Tailwind and CSS variables
- New York style preset with custom border radius and color system

### Database

**Drizzle ORM:**
- Configured for PostgreSQL (Neon serverless)
- Schema defined in `shared/schema.ts`
- Currently unused (no tables defined)
- Database connection string expected in `DATABASE_URL` environment variable

**Note:** While Drizzle and PostgreSQL are configured, the application doesn't currently use any database functionality. This infrastructure appears to be scaffolding from the template but isn't utilized for the core features.

### Development Tools

**Replit Integration:**
- Vite plugins for runtime error overlay, code cartographer, and dev banner
- Development-only features conditionally loaded

**Build Pipeline:**
- Vite for frontend bundling (React, TypeScript, CSS)
- esbuild for backend bundling (Express server)
- TypeScript compilation checking without emit
- PostCSS with Tailwind and Autoprefixer