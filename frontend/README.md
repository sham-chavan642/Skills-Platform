# Skills Platform - Frontend

The customer-facing web application for browsing skill-development courses, viewing course details, authenticating users, managing course bookings, and handling payment redirects.

## Features

- Browse courses and faculty information
- View course details and course content
- Clerk-based user authentication
- Protected course routes for signed-in users
- Browse and manage the user's course bookings
- Stripe payment success and cancellation handling
- Responsive user interface built with React and Tailwind CSS

## Tech Stack

- React 19
- Vite 7
- React Router
- Clerk Authentication
- Axios
- Tailwind CSS
- Lucide React
- React Hot Toast and React Toastify

## Project Setup

### 1. Install dependencies

```bash
cd frontend
npm install
```

### 2. Configure environment variables

Create a `.env` file inside the `frontend` directory:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_BASE_URL=http://localhost:4000
```

- `VITE_CLERK_PUBLISHABLE_KEY` is required for Clerk authentication.
- `VITE_API_BASE_URL` should point to the backend API. For local development, use `http://localhost:4000`.

### 3. Start the development server

```bash
npm run dev
```

The frontend is normally available at `http://localhost:5173`.

## Available Scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint checks
```

## API Integration

The frontend communicates with the backend through the course and booking endpoints, for example:

- `GET /api/course/all`
- `GET /api/course/:courseId`
- `POST /api/booking/create-checkout-session`
- `GET /api/booking/user-bookings/:userId`

Set `VITE_API_BASE_URL` to the deployed backend URL when building for production.

## Production Build

```bash
npm run build
```

The generated files are placed in the `dist` directory and can be deployed to Vercel or another static hosting provider.

## Main Routes

- `/` - Home
- `/about` - About
- `/contact` - Contact
- `/faculty` - Faculty
- `/courses` - Course listing
- `/course/:id` - Protected course details
- `/mycourses` - Signed-in user's courses
- `/booking/success` - Payment success
- `/booking/cancel` - Payment cancellation
