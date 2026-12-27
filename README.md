# Mansha Heals 🌿

**A digital space for mindfulness, wellness and meaningful healing journeys.**

Mansha Heals is a full-stack wellness and e-commerce platform that combines immersive digital experiences, holistic wellness products, guided reflections and practitioner booking services.

The platform integrates modern frontend development, cinematic animations, secure authentication, payment gateway integration and cloud-ready backend infrastructure into a unified digital wellness experience.

## Features

### Design & User Experience

- Premium wellness-inspired visual identity
- Cinematic scrolling animations
- Interactive 3D background effects
- GSAP-powered motion and transitions
- ScrollTrigger-based animations
- Lenis smooth scrolling
- Interactive typography and micro-interactions
- Responsive desktop, tablet and mobile layouts
- Locally hosted fonts and visual assets

### E-Commerce

- Categorized wellness product catalogue
- Individual product pages
- Essential oils, incense, crystals and aromatherapy products
- Interactive shopping cart
- Product reviews and ratings
- Coupon validation
- Configurable shipping charges
- Free-shipping threshold
- Checkout and order management
- Razorpay payment integration
- Payment verification and webhook handling

### Customer Accounts

- User registration and authentication
- Personal account management
- Persistent browser sessions
- Password recovery and reset
- Customer profile management
- Order history
- Role-based access control

### Wellness & Practitioner Services

- Practitioner profiles
- One-to-one wellness services
- Group facilitation
- Appointment availability management
- Session booking system
- Double-booking prevention logic
- Guided reflection journeys
- Healing Compass
- Private reflection submissions
- Interactive wellness resources

### Reflections Library

- Guided breathing exercises
- Emotional check-in worksheets
- Mindfulness reading materials
- Audio-based relaxation resources
- Visual grounding exercises
- Personal reflection prompts

### Management Dashboards

- Client dashboard
- Practitioner dashboard
- Therapist dashboard
- Administrative API endpoints
- Role-separated access
- Booking management
- Product management
- Customer order management

### Communication

- Contact enquiry system
- Spam-protection logic
- Newsletter registration
- Resend transactional email integration
- Password reset emails
- Booking and order notification infrastructure

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and page architecture |
| CSS3 | Styling, responsive layouts and visual effects |
| JavaScript | Interactive frontend functionality |
| Three.js | Interactive 3D visual experiences |
| GSAP | Advanced animation engine |
| ScrollTrigger | Scroll-based animations |
| Lenis | Smooth scrolling |
| Python | Backend development |
| Flask | REST API and serverless backend |
| Werkzeug | Authentication and password security |
| PostgreSQL | Persistent cloud database |
| SQLite | Local development database |
| Psycopg | PostgreSQL connectivity |
| Razorpay | Payment gateway integration |
| Resend | Transactional email services |
| Vercel | Serverless cloud deployment |
| Neon | PostgreSQL cloud infrastructure |
| Git & GitHub | Version control and source management |

## System Architecture

```text
Mansha Heals
      |
      +-- Frontend
      |   +-- HTML / CSS / JavaScript
      |   +-- GSAP / ScrollTrigger
      |   +-- Three.js / Lenis
      |
      +-- Flask REST API
      |   +-- Authentication
      |   +-- Products and reviews
      |   +-- Orders and payments
      |   +-- Practitioner bookings
      |   +-- Guided reflections
      |   +-- Role-based dashboards
      |
      +-- Database
      |   +-- PostgreSQL (Cloud)
      |   +-- SQLite (Local)
      |
      +-- External Services
          +-- Razorpay
          +-- Resend
          +-- Vercel
```

## Project Structure

```text
mansha-heals/
├── index.html
├── 404.html
├── requirements.txt
├── vercel.json
├── .env.example
├── .gitignore
├── robots.txt
├── sitemap.xml
│
├── api/
│   └── index.py
│
├── assets/
│   ├── css/
│   ├── js/
│   ├── data/
│   ├── fonts/
│   ├── images/
│   └── vendor/
│       ├── gsap.min.js
│       ├── ScrollTrigger.min.js
│       ├── lenis.min.js
│       └── three.module.min.js
│
├── migrations/
│   └── 001_init.sql
│
├── about/
├── shop/
├── product/
├── product-category/
├── cart/
├── checkout/
├── my-account/
├── contact/
├── therapists/
├── therapy-services/
├── guided-reflection/
├── guided-reflection-call/
├── reflection-complete/
├── reflections/
├── client-dashboard/
├── practitioner-dashboard/
├── therapist-dashboard/
├── privacy-policy/
├── refund-policy/
├── shipping-policy/
└── terms/
```

## API Overview

| Endpoint | Functionality |
|---|---|
| `/api/health` | Backend health check |
| `/api/auth/register` | Customer registration |
| `/api/auth/login` | User authentication |
| `/api/auth/logout` | Session termination |
| `/api/auth/profile` | Profile management |
| `/api/products` | Product catalogue |
| `/api/cart/validate` | Cart validation |
| `/api/coupons/validate` | Coupon validation |
| `/api/checkout/create-order` | Order creation |
| `/api/payments/razorpay/verify` | Payment verification |
| `/api/webhooks/razorpay` | Payment webhook processing |
| `/api/orders` | Customer orders |
| `/api/practitioners` | Practitioner directory |
| `/api/bookings/availability` | Appointment availability |
| `/api/bookings` | Appointment booking |
| `/api/reflections` | Guided reflection submissions |
| `/api/contact` | Contact enquiries |
| `/api/newsletter` | Newsletter registration |
| `/api/dashboard/client` | Client dashboard |
| `/api/dashboard/practitioner` | Practitioner dashboard |
| `/api/dashboard/admin` | Administrative dashboard |

## Local Development

### Prerequisites

- Python 3.10 or later
- pip
- Node.js and npm for Vercel CLI
- Git

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
npx vercel dev
```

### Windows

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
npx vercel dev
```

Configure the required environment variables before starting the application.

Vercel CLI provides a local development environment that supports both the static frontend and serverless API routing.

## Environment Variables

The project includes `.env.example` as a configuration template.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `MANSHA_SESSION_SECRET` | Session signing secret |
| `RAZORPAY_KEY_ID` | Razorpay API identifier |
| `RAZORPAY_KEY_SECRET` | Razorpay private API secret |
| `RAZORPAY_WEBHOOK_SECRET` | Payment webhook verification |
| `RESEND_API_KEY` | Transactional email API key |
| `MANSHA_FROM_EMAIL` | Verified sender email |
| `MANSHA_NOTIFY_EMAIL` | Notification recipient |
| `MANSHA_SHIPPING_FEE_INR` | Standard shipping charge |
| `MANSHA_FREE_SHIPPING_THRESHOLD_INR` | Free-shipping threshold |
| `MANSHA_ADMIN_EMAIL` | Initial administrator account |
| `MANSHA_ADMIN_PASSWORD` | Initial administrator password |
| `MANSHA_PRACTITIONER_EMAIL` | Initial practitioner account |
| `MANSHA_PRACTITIONER_PASSWORD` | Initial practitioner password |
| `MANSHA_SITE_URL` | Public website base URL |

Never commit actual credentials or private environment files to GitHub.

## Cloud Deployment

Mansha Heals is configured for serverless deployment through Vercel.

The deployment architecture includes:

- Static frontend hosting
- Python Flask serverless functions
- Neon PostgreSQL database integration
- Razorpay payment processing
- Resend email delivery
- Static asset caching
- API cache restrictions
- HTTP security headers

### Deploy to Vercel

```bash
npx vercel --prod
```

Configure production environment variables and persistent PostgreSQL storage before accepting customer orders or bookings.

The included Vercel configuration currently disables search engine indexing. Review this setting before a public production launch.

## Security & Privacy

- Hashed user passwords
- Signed session cookies
- HTTP-only authentication cookies
- HTTPS-only cookies in production
- Role-based authorization
- Payment signature verification
- Webhook authentication
- Environment-based credential management
- Private reflection storage
- Separation of customer and practitioner access

Production deployments must use a strong, explicitly configured session secret and persistent database storage.

Because the platform handles potentially sensitive wellness information, independent security, privacy and data-handling reviews are recommended before public deployment.

## Design Philosophy

Mansha Heals follows a calm, immersive and human-centered design philosophy.

The platform combines meaningful motion, natural visual elements, elegant typography and intuitive interactions to create a welcoming digital wellness experience.

Its architecture brings wellness commerce, practitioner services and personal reflection resources together within a consistent digital ecosystem.

## Future Development

- Enhanced practitioner management
- Advanced appointment scheduling
- Personalized wellness journeys
- Expanded guided reflection library
- Improved accessibility and performance
- Advanced e-commerce analytics
- Enhanced administrative tools
- Production security and privacy audits
- Scalable cloud infrastructure

## Developer

**Shlok Singh**

Computer Science student and independent software developer interested in artificial intelligence, full-stack development, automation, cloud infrastructure and immersive digital experiences.

[GitHub Profile](https://github.com/shloksingh121)

## Acknowledgements

Mansha Heals was developed through human-directed design, software engineering, iterative refinement and AI-assisted development.

---

**Mansha Heals — Technology with intention.**

*Where wellness, creativity and digital innovation come together.*
