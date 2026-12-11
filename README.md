<div align="center">

  <h1>🏎️ RIDE<span style="color:#d4af37;">ON</span> — Luxury & Executive Car Rental Concierge</h1>
  <p><strong>A cinema-grade, dark-obsidian & champagne-gold mobility platform with live GPS telemetry, biometric identity verification, and an executive fleet command center.</strong></p>

  <p>
    <a href="https://rideone-navy.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/LIVE_DEMO-rideone--navy.vercel.app-d4af37?style=for-the-badge&logo=vercel&logoColor=05070b" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Frontend-HTML5%20%7C%20TailwindCSS-0f172a?style=for-the-badge&logo=tailwindcss&logoColor=38bdf8" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Animations-GSAP%20%7C%20Lenis-0f172a?style=for-the-badge&logo=greensock&logoColor=88ce02" alt="GSAP" />
    <img src="https://img.shields.io/badge/Backend-Supabase-0f172a?style=for-the-badge&logo=supabase&logoColor=3ecf8e" alt="Supabase" />
    <img src="https://img.shields.io/badge/Maps-Leaflet.js-0f172a?style=for-the-badge&logo=leaflet&logoColor=199900" alt="Leaflet" />
  </p>

  <h3>
    🌐 <a href="https://rideone-navy.vercel.app" target="_blank">Launch Live Application &rarr;</a>
  </h3>

</div>

---

## ✨ Overview

**RideON** is a full-stack web application designed around a high-contrast **Obsidian & Champagne Gold** luxury showroom aesthetic. It delivers a seamless end-to-end vehicle reservation experience—from browsing Economy, Luxury, and Electric fleets to interactive Leaflet doorstep routing, webcam biometric driver verification, simulated multi-mode payment settlement, real-time GPS vehicle tracking, and a dedicated Admin Command Center.

---

## 🌐 Live Demo & Quick Access

* **Production URL:** [https://rideone-navy.vercel.app](https://rideone-navy.vercel.app)
* **Customer Showroom:** `/` (`home.html`) — Browse fleets, view live promotional offers, and reserve vehicles.
* **Concierge Checkout:** `/booking.html` — Interactive Leaflet route picker, hourly fare calculator, and biometric selfie verification.
* **Live GPS Telemetry:** `/track.html` — Real-time satellite dispatch map and ETA countdown.
* **Member & Admin Portal:** `/log.html` — Role-based login/registration for standard members and executive admins.

---

## 📸 Interface Preview

| Showroom & Fleet Discovery | Concierge Checkout & Interactive Map |
| :---: | :---: |
| <img src="screenshots/home.png" alt="RideON Home Showroom" width="460"/> | <img src="screenshots/booking.png" alt="RideON Concierge Checkout" width="460"/> |
| *Widescreen Hero, Kinetic Marquee & Fleet Categories* | *Live Fare Calculator, Leaflet Routing & Biometric Selfie* |

| VIP Boarding Pass & Settlement | Live Satellite GPS Telemetry |
| :---: | :---: |
| <img src="screenshots/confirmation.png" alt="RideON Dispatch Receipt" width="460"/> | <img src="screenshots/track.png" alt="RideON Live GPS Tracking" width="460"/> |
| *Encrypted Payment Gateway & Printable Dispatch Pass* | *Real-Time Chauffeur Route Tracking & ETA Telemetry* |

| Executive Admin Command Center | Fleet & Offer Studio |
| :---: | :---: |
| <img src="screenshots/admin-home.png" alt="RideON Admin Control Center" width="460"/> | <img src="screenshots/admin-dashboard.png" alt="RideON Admin Dashboard" width="460"/> |
| *Live KPI Counters, Role-Protected Access & Operations* | *Bookings Ledger, Fleet Onboarding & Promotional Offers* |

---

## 🚀 Key Features

### 👤 Customer Concierge Flow
* **Cinematic Showroom (`home.html`):** Curtain reveal preloader, Lenis inertial smooth scrolling, GSAP ScrollTrigger choreography, dynamic promotional offers, and category routing.
* **Curated Fleet Catalogs (`economy.html`, `luxury.html`, `electric.html`):** Real-time filtering by manufacturer, fuel type, transmission, and hourly tariff.
* **Concierge Checkout (`booking.html`):**
  * Interactive **Leaflet.js** map with OpenStreetMap/Nominatim forward & reverse geocoding autocomplete.
  * Dynamic hourly fare calculator based on pickup/dropoff date-time windows.
  * **Biometric & Document Verification:** Live webcam driver selfie capture (`MediaDevices API`) + PDF government ID upload to Supabase Storage.
* **VIP Boarding Pass & Payment (`bookcon.html`, `payment.html`, `confirmation.html`):** Perforated digital dossier, interactive virtual metal card preview, UPI/Net Banking options, and a clean `@media print` white invoice mode.
* **Live Vehicle Telemetry (`track.html`):** Scheduled radar standby and animated live GPS driver approach map with real-time ETA updates.
* **Member Suite (`profile.html`, `log.html`):** Split-screen Ken Burns login/register portal, member profile management, active booking tracking, and settlement history.

### 🛡️ Executive Admin Command Suite
* **Role-Based Access Control:** Persistent role verification (`user_metadata.role === "admin"`) across all administrative views.
* **Control Center (`admin-home.html`):** Animated real-time database metrics (`Active Fleet`, `Total Bookings`, `Registered Users`, `Live Offers`) and 3D tilt operation modules.
* **Bookings Ledger (`admin-dashboard.html`):** Live schedule status detection (`Currently Booked`, `Upcoming`, `Completed`), search/status filters, and one-click booking confirmation or deletion.
* **Fleet & Offer Studios (`addcar.html`, `offer.html`):** Live image preview dropzones, direct Supabase Storage uploads (`car-images`, `offer-images`), and instant showroom publishing.
* **Member Directory (`admin-users.html`):** Searchable user registry with role filters and signup timestamps.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A["Client Browser<br/>HTML5 • Tailwind • GSAP"] --> B["Supabase Auth<br/>Email/Password & Google OAuth"]
    A --> C["Supabase PostgreSQL<br/>cars • booking • users • offers"]
    A --> D["Supabase Storage<br/>documents • car-images • offer-images"]
    A --> E["Leaflet.js & Nominatim<br/>Geocoding & Live Telemetry"]