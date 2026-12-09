# Style Decor — Decoration Service Booking Platform (Client)

Book interior design and decoration services online (homes, weddings, offices, events, commercial spaces and hospitality), pay with Stripe, and get a vetted decorator assigned to your project.

**Live:** [style-decor-5b2fb.web.app](https://style-decor-5b2fb.web.app) · **Backend:** [style-decor-server](https://github.com/masumislambadsha/style-decor-server)

| Home | Services |
| --- | --- |
| ![Style Decor home page](./src/assets/heroSS.png) | ![Decoration services with prices](./src/assets/serviSS.png) |

## The problem

Hiring a decorator usually means phone calls, unclear prices and no way to see who is coming or when. Style Decor puts the service catalogue, prices, booking, payment and decorator assignment in one place, with separate dashboards for customers, decorators and admins.

## Features

**Customers**
- Browse services by category (home, wedding, office, event, commercial, hospitality) with prices and details
- Book a service for a date and location, then pay with Stripe Checkout
- Track bookings and payment history, and manage their profile
- Check where the service is available on an interactive coverage map

**Decorators**
- Apply to become a decorator from the site
- See assigned projects, today's schedule and earnings charts

**Admins**
- Review decorator applications, and manage decorators, services, users and bookings
- Assign decorators to bookings
- Analytics dashboard with booking and revenue charts

Routes are protected by role: `PrivateRoute` for signed-in users, `DecoratorRoute` and `AdminRoute` for their dashboards.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | React 19 + TypeScript, Vite |
| Routing | React Router 7 |
| Styling | Tailwind CSS + DaisyUI |
| Data | TanStack Query + Axios (with a token-attaching `useAxiosSecure` hook) |
| Auth | Firebase Authentication (email/password and Google) |
| Forms | React Hook Form |
| Maps | Leaflet + React-Leaflet |
| Charts | Recharts |
| Animation | Framer Motion, AOS, Lottie |
| Payments | Stripe Checkout, created by the backend |
| Hosting | Firebase Hosting |

## Getting started

```bash
git clone https://github.com/masumislambadsha/style-decor-client.git
cd style-decor-client
npm install
echo "VITE_API_URL=https://style-decor-server-two.vercel.app" > .env   # or your local server
npm run dev   # http://localhost:5173
```

Production build:

```bash
npm run build
npm run preview
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Base URL of the Style Decor API |

The Firebase web config lives in `src/Firebase/firebase.init.ts`. Replace it with your own Firebase project to run against your own auth.

## Routes

| Area | Routes |
| --- | --- |
| Public | `/`, `/services`, `/services/:id`, `/service-coverage`, `/be-a-decorator`, `/about`, `/blog`, `/blog/:id`, `/contact`, `/help`, `/privacy`, `/terms`, `/login`, `/register` |
| Customer | `/dashboard/bookings`, `/dashboard/payment-history`, `/dashboard/profile`, `/dashboard/payment-success`, `/dashboard/payment-cancelled` |
| Decorator | `/dashboard/decorator`, `/dashboard/decorator/projects`, `/dashboard/decorator/schedule`, `/dashboard/decorator/earnings` |
| Admin | `/dashboard/admin/analytics`, `/dashboard/admin/manage-bookings`, `/dashboard/admin/manage-decorators`, `/dashboard/admin/manage-services`, `/dashboard/admin/manage-user`, `/dashboard/admin/decorator-applications` |

## Project structure

```
src/
├── Components/      # Navbar, Footer, ServiceCard, Logo, skeletons, spinner, error pages
├── Context/         # AuthContext + AuthProvider (Firebase auth state)
├── Firebase/        # Firebase app init
├── Hooks/           # useAuth, useAxiosSecure, useRole, useServices, useDecorators, ...
├── constants/
├── layouts/
│   ├── RootLayout/
│   └── DashboardLayout/   # Sidebar + customer, decorator and admin dashboards
├── pages/           # Home (hero, categories, coverage map, top decorators, FAQ, ...),
│                    # Services, ServiceDetails, BeADecorator, Auth, Blog, About, ...
└── routes/          # Router + PrivateRoute, DecoratorRoute, AdminRoute
```

## Contact

- GitHub: [masumislambadsha](https://github.com/masumislambadsha)
- LinkedIn: [Masum Islam Badsha](https://www.linkedin.com/in/masum-islam-badsha/)
- Email: [mohammadbadsha468@gmail.com](mailto:mohammadbadsha468@gmail.com)
