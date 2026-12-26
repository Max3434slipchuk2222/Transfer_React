# Transfer_React — Transfer Booking Web Client & Admin Dashboard

Single-page web application and admin panel for the Transfer booking platform, powered by the [WebApiTransfer](https://github.com/Max3434slipchuk2222/WebApiTransfer) backend API.

## Tech Stack

- **Core:** React 19, TypeScript 5.9, Vite 7
- **State & Data Fetching:** Redux Toolkit (`react-redux`), TanStack Query, Axios
- **Routing & Forms:** React Router v7, React Hook Form + Yup, Formik
- **Styling & UI:** Tailwind CSS v4, Lucide React
- **Integrations & Widgets:** `@react-oauth/google`, `jwt-decode`, ApexCharts, FullCalendar, TinyMCE, React DnD, React Dropzone, Swiper, Flatpickr

## Features

- **Authentication:** Login, registration, Google OAuth, forgot/reset password flows, and user profile management
- **Customer Flow:** Home page, cities listing, transportations catalog, shopping cart, and user search
- **Admin Panel (`src/admin/`):** Dedicated admin layout, dashboard charts and widgets, calendar, rich text editing, and management views

## Project Structure

```text
src/
├── pages/        # Home, City, Transportation, Cart, Login, Register, Profile, ForgotPassword, ResetPassword, SearchUsers
├── admin/        # Admin layout, pages, components, hooks, context, and icons
├── components/   # Reusable UI components
├── Modals/       # Modal dialogs
├── services/     # API service modules and auth slice
├── store/        # Redux Toolkit store configuration
├── router/       # Application routes
├── context/      # React contexts
└── Interfaces/   # TypeScript models and interfaces
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20+
- Running instance of [WebApiTransfer](https://github.com/Max3434slipchuk2222/WebApiTransfer)

### Environment Variables

Create a local `.env` file (and avoid committing real API keys):

```env
VITE_API_BASE_URL=http://localhost:8080
VITE_GOOGLE_CLIENT_ID=your_google_client_id
VITE_TINYMCE_API_KEY=your_tinymce_api_key
```

### Run Locally

```bash
npm install
npm run dev
```

### Available Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Type-check and build for production
- `npm run lint` — Run ESLint checks
- `npm run preview` — Preview the production build locally
