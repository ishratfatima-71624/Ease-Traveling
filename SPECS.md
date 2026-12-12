# MASTER SYSTEM & ARCHITECTURE PROMPT: FULL-STACK INTERCITY BUS & CAR BOOKING PLATFORM

Act as a Principal Full-Stack Software Architect and Senior UI/UX Engineer. Build a complete, production-ready, mobile-app-ready intercity **Bus & Car Ticket Booking Web Application** using **Django (Backend)** and **React (Frontend)**.

---

## 1. TECH STACK & MOBILE-READY ARCHITECTURE
Design the backend strictly as an API-first platform so future React Native / Flutter customer, counter-agent, and driver mobile apps can consume the exact same endpoints without backend rewrites:
* **Backend:** Python, Django 5+, Django REST Framework (DRF), Django Channels (WebSockets via ASGI/Daphne), Celery + Redis (background tasks & seat lock expiry), PostgreSQL (with `select_for_update()` row-level concurrency locks), and OpenAPI/Swagger (`drf-spectacular`) auto-generated API docs.
* **Frontend:** React 18+, Vite, TypeScript, Tailwind CSS, React Router v6, Zustand or Redux Toolkit, TanStack Query, `i18next` + `react-i18next` (full English LTR & Urdu RTL support), Lucide Icons, and `qrcode.react`.
* **Real-Time Engine:** WebSockets via Django Channels for live seat selection/locking, real-time counter POS synchronization, and live GPS bus/car location broadcasting.

---

## 2. VISUAL THEME, UI/UX & RESPONSIVE DESIGN
Match the exact visual aesthetic of the reference design while supporting seamless **Light Mode**, **Dark Mode**, and **English (LTR) / Urdu (RTL)** switching:
* **Color Palette (Light Mode - Reference Match):**
  * Header & Footer Background: Deep Navy (`#0F1E36` / `#112240`) with crisp white navigation text.
  * Primary Brand Accent & CTAs: Vibrant Royal Blue (`#2563EB`, hover `#1D4ED8`).
  * Page Canvas Background: Soft Ice Slate (`#F4F7FA`).
  * Floating Cards & Search Containers: Pure White (`#FFFFFF`) with subtle drop shadows (`shadow-xl`) and rounded corners (`rounded-xl`).
  * Text Colors: Deep Slate (`#0F172A`) for headings, Muted Slate (`#64748B`) for secondary labels.
* **Color Palette (Dark Mode):**
  * Page Canvas: Deep Obsidian (`#0B1120`).
  * Cards & Modals: Dark Slate Navy (`#162032`) with subtle `1px` borders (`#1E293B`).
  * Maintain Royal Blue (`#3B82F6`) highlights and high-contrast light text (`#F8FAFC`).
* **Hero Section & Navigation Layout:**
  * **Top Navbar:** Brand logo on the left, clean navigation links (`Home`, `My Bookings`, `Routes`, `Partner With Us`, `FAQ`, `Contact`), **Language Switcher (`EN | اردو`)**, **Dark/Light Theme Toggle**, and **Quick Ticket Lookup / Partner Portal** dropdown menu (replacing traditional login/register buttons).
  * **Hero Banner:** Full-width scenic mountain highway background with subtle dark gradient overlay, bold white headline (`"Your Journey"` in white, `"Our Priority"` in sky/royal blue accent), and subtitle.
  * **Floating Multi-Mode Search Widget:** Overlapping the bottom of the hero banner with tabs for:
    1. **Bus Booking**
    2. **Car Seat-Sharing (Per Seat)**
    3. **Full Car Charter / Rental (With Driver)**
    * Include **One-Way / Round-Trip** toggle, searchable **From** & **To** city dropdowns (pre-populated with Pakistani cities like Lahore, Islamabad, Karachi, Quetta, Peshawar, Multan, Faisalabad, Rawalpindi), **Departure Date** (and **Return Date** if Round-Trip), and prominent Royal Blue `"Search"` button.
  * **Trust Badges Strip:** 4-column horizontal trust bar (`Safe & Secure`, `Comfortable Travel`, `Affordable Prices`, `24/7 Support`).
  * **Popular Routes Grid:** Visual destination cards with city photos, route arrows (`Quetta → Islamabad`, `Lahore → Karachi`, etc.), starting fare (`From Rs. 3,500`), and `"View All Routes →"` link.
* **Dual-Language (English & Urdu) + RTL Support:**
  * Complete translation JSON files (`en.json` and `ur.json`) covering every UI label, button, status badge, validation message, and static page.
  * Switching to Urdu dynamically updates `<html dir="rtl" lang="ur">`, applies clean Urdu typography (e.g., *Noto Nastaliq Urdu* / *Gulzar* / *Noto Sans Arabic*), and mirrors flexbox/grid layouts cleanly.
* **100% Mobile-First Responsive:** Fluid layouts across mobile phones, tablets, and desktop screens.

---

## 3. AUTHENTICATION & SECURITY FLOW (PASSWORDLESS + PAKISTANI MOBILE OTP)
* **Frictionless Browsing:** Users browse routes, compare fares, inspect live seat maps, and check schedules **without any login or registration wall**.
* **Checkout OTP Verification (`+92` Pakistani Mobile Format):**
  * When a passenger clicks `"Proceed to Book"` after selecting seats/vehicle, prompt for **Full Name**, **CNIC (optional/configurable per company)**, and **Pakistani Mobile Number (`+92 3XX XXXXXXX`)**.
  * Trigger a 6-digit **SMS / WhatsApp OTP** verification (include a sandbox/console OTP bypass mode for testing).
  * Upon OTP verification, automatically create/retrieve the user profile and issue a secure short-lived JWT session token.
* **My Bookings / Ticket Management Without Passwords:**
  * Passengers retrieve, download, or cancel tickets anytime via the `"My Bookings"` tab using **Booking Reference ID + Mobile OTP verification**.
* **Role-Based Access Control (RBAC) for Staff:**
  * Secure email/phone + password/2FA authentication strictly for **Super Admins**, **Company Admins**, **Counter POS Agents**, and **Drivers**.

---

## 4. COMPLETE FEATURE SPECIFICATIONS

### A. Dual Transport Modes (Bus + Flexible Car System)
1. **Intercity Buses:** Standard, Executive, Business Class, and Sleeper buses with customizable deck/seat layouts (2x2, 2x1, Sleeper berths, driver cabin, door indicators, and ladies-only seat tagging).
2. **Flexible Car Module (All Options Supported):**
   * **Option 1 — Intercity Seat-Sharing:** Book individual seats (Front Passenger, Rear Left, Rear Middle, Rear Right) in Sedans, SUVs, or Hiace vans on fixed city-to-city routes.
   * **Option 2 — Full Car Rental / Private Charter (With Driver):** Book an entire vehicle (Sedan, SUV, Hiace, Coaster) for One-Way point-to-point, Round-Trip, or Multi-Day charter with dynamic per-km / per-day pricing and pickup/dropoff address input.

### B. Live Seat Availability, Temporary Locks & Double-Booking Prevention
* **Interactive Visual Seat Map:** Color-coded seats (`Available`, `Selected`, `Locked by Another User`, `Booked - Male`, `Booked - Female`, `Counter Reserved`).
* **Temporary Seat Lock (Redis TTL + WebSockets):**
  * Clicking a seat locks it in Redis for **5 minutes (300 seconds)** with a live countdown timer visible to the user.
  * Broadcasts the lock state instantly via WebSockets to all online users and physical counter screens so no two users can select the same seat.
  * Automatically releases the seat if payment is not completed before the timer expires.
* **Unified Counter POS & Zero Double-Booking:**
  * Transport companies use the built-in **Counter POS Portal** (web/mobile) at their terminal windows.
  * When a counter agent books a cash ticket, PostgreSQL executes an atomic transaction (`select_for_update()`) and broadcasts a WebSocket event that immediately marks the seat `Unavailable` on the public website and mobile apps.

### C. Smart Fare Comparison, Multi-Seat Discounts & Dynamic Availability
* **Automatic Availability Engine:** Automatically displays active schedules based on selected **Origin, Destination, Date, and Trip Type (One-Way / Round-Trip)**, filtering out departed trips.
* **Smart Fare Comparison:** Allow users to compare multiple bus/car operators side-by-side by **Price, Departure Time, Bus Class, Amenities (Wi-Fi, AC, Refreshments, Charging Ports), and User Rating**, with a `"Best Value"` / `"Cheapest"` / `"Fastest"` smart badge.
* **Multi-Booking Discounts:** Admin/Company-configurable tiered discount rules (e.g., *Book 3+ seats get 10% off*, *Round-trip booking gets 15% off return leg*, or promo codes).

### D. QR Code Digital Tickets, Passenger Safety Check-In & Cancellation
* **QR Code Digital E-Tickets:** Generate a downloadable PDF/PNG ticket containing a unique encrypted **QR Code**, Booking ID, Passenger List, Seat Numbers, Vehicle Number, Departure Terminal, and Boarding PIN.
* **Passenger Safety Check-In:**
  * Inside `"My Bookings"`, passengers have an interactive **"Safety Check-In"** button once onboard, plus an **"Emergency SOS / Share Live Trip"** link that generates a public read-only live-tracking URL to share with family via WhatsApp.
  * Drivers/conductors can scan the QR ticket at boarding to mark the passenger as `Boarded / Checked-In`.
* **Seat Cancellation & Refund Policy Engine:**
  * One-click partial (single seat) or full booking cancellation with automated refund calculation based on configurable time slabs (e.g., *>24 hrs before departure: 90% refund*, *6–24 hrs: 50% refund*, *<6 hrs: non-refundable*) and instant seat release back to live inventory.

### E. Live GPS Bus & Car Tracking (Driver App API Ready)
* Expose high-frequency REST + WebSocket telemetry endpoints (`/api/v1/tracking/update-location/`) built for the **Driver Mobile App** to stream `latitude`, `longitude`, `speed`, `heading`, and `trip_id` every 5–10 seconds.
* Display an interactive live map (Leaflet / OpenStreetMap or Google Maps) on the user's booking page showing vehicle movement, route polyline, current speed, and dynamic ETA.
* Include a **Driver Telemetry Simulator** in the admin/dev panel so live movement along a route can be tested immediately.

### F. Payment Integration (JazzCash, Easypaisa & Dummy Testing Gateway)
* Build a clean, modular **Payment Gateway Interface** supporting:
  * **JazzCash Mobile Account**
  * **Easypaisa Mobile Account**
  * **Dummy Testing Gateway (Active Default):** Simulates realistic payment states (`Success`, `Insufficient Balance`, `Timeout/Failed`) with a 1-click test confirmation modal so end-to-end bookings, seat locks, and QR ticket generation work out of the box.

### G. WhatsApp Booking Assistant, Partner Invitations & Engagement
* **WhatsApp Booking Assistant:**
  * Floating WhatsApp widget + dedicated webhook endpoint (`/api/v1/webhooks/whatsapp/`) prepared for WhatsApp Business Cloud API, allowing users to check routes, receive OTPs, and get PDF QR tickets directly on WhatsApp.
* **Partner With Us (Company Onboarding Invitations):**
  * Public `"Join as a Partner"` application form for bus/car transport operators + Admin ability to generate tokenized **Partner Invitation Links** to onboard new transport companies.
* **Ratings & Reviews:** Verified passengers can rate trips (1–5 stars across Punctuality, Cleanliness, Driver Behavior) after trip completion; scores aggregate onto search result cards.
* **Upcoming Features Roadmap Page, Dynamic FAQ Accordion, & Social Media Links** in the footer/navbar.

---

## 5. MULTI-TENANT DASHBOARDS & SUPER ADMIN CRUD PORTAL
1. **Separate Company Partner Dashboard (Multi-Tenant Isolation):**
   * Each registered transport company logs into its own isolated dashboard to manage **only its own** fleet (buses & cars), custom seat layouts, routes, schedules, fares, multi-seat discounts, live Counter POS bookings, trip passenger manifests (printable Passenger List), live GPS fleet map, and revenue/cancellation reports.
2. **Super Admin Portal (Full System CRUD):**
   * Complete CRUD interface (both custom React Admin Dashboard + configured Django Admin) to manage Cities, Routes, Partner Companies, Partner Invitations, Users, Vehicles, Schedules, Bookings, Refunds, Discount Rules, FAQs, Upcoming Features, Reviews, and System Settings.

---

## 6. DELIVERABLES & CODE STRUCTURE REQUIRED
Provide the complete, well-organized codebase and setup instructions:
1. **Project Directory Structure** (`backend/` and `frontend/`).
2. **Backend Implementation:**
   * Complete PostgreSQL models (`Company`, `Vehicle`, `SeatLayout`, `Route`, `Schedule`, `CarCharterBooking`, `Booking`, `Passenger`, `SeatLock`, `PaymentTransaction`, `GPSTrackingLog`, `Review`, `PartnerInvite`, `FAQ`, `UpcomingFeature`).
   * Serializers, ViewSets, Permissions (RBAC + Multi-tenant filtering), Redis Seat-Lock service, OTP auth service, and Django Channels WebSocket consumers.
   * Seed management command (`python manage.py seed_demo_data`) populating Pakistani cities, sample bus/car companies, routes, schedules, and FAQs.
3. **Frontend Implementation:**
   * All pages (`Home`, `SearchResults & Smart Comparison`, `SeatSelection & Checkout`, `CarCharterBooking`, `MyBookings & LiveTracking`, `CounterPOS`, `CompanyDashboard`, `SuperAdminCRUD`, `PartnerWithUs`, `FAQ`, `UpcomingFeatures`).
   * Reusable components (`Navbar`, `HeroSearch`, `SeatMap`, `CountdownTimer`, `QRTicketModal`, `DummyPaymentModal`, `LanguageToggle`, `ThemeToggle`, `WhatsAppWidget`).
   * Complete `en.json` and `ur.json` localization files.
4. **Setup & Run Guide:** Step-by-step commands to run PostgreSQL, Redis, Django (`daphne`), Celery, and React (`npm run dev`).