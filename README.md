# Catering Connect — Luxury Catering Packages & Event Food Booking

A single-file, responsive web application for exploring Indian catering packages, customizing a 111-dish Veg and Non-Veg banquet menu, and generating instant per-plate event quotes.

## Overview

**File:** `catering_connect_luxury_catering_packages_event_food_booking.html`  
**Stack:** Self-contained HTML5, CSS3, and Vanilla JavaScript (no build tools or backend required).

## Key Features

- **111-Dish Menu Across 11 Courses**
  - **76 Pure Veg** and **35 Non-Veg** dishes with dietary indicators, course badges, subsection tags (`Royal Classic`, `Regional Heritage`, `Chef Special`, `Live / Street`), and per-plate pricing.
  - **11 Courses:**
    1. South Indian Breakfast & Tiffin (Idli, Masala Dosa, Ghee Roast Dosa, Pongal, Poori Masala, Medu & Masala Vada, Uttapam, Mutton Keema Kari Dosa)
    2. Welcome Drinks & Mocktails
    3. Soups & Salads
    4. Live Counters (Chaat & Street Food, including Live Tawa Chicken Kathi Roll, Pani Puri, Pav Bhaji, Vada Pav)
    5. Starters / Appetizers (Tandoori Chicken, Mutton Seekh Kebab, Chettinad Mutton Sukka, Mutton Pepper Roast, Paneer Tikka)
    6. Main Course (Curries & Gravies, including Vegetable Sambar, Paneer Butter Masala, Kashmiri Mutton Rogan Josh, Nalli Nihari, Chettinad Curries)
    7. Rice & Biryani Varieties (Hyderabadi, Lucknowi, Dindigul Thalappakatti, Kolkata, and Awadhi Subz Biryanis)
    8. Indian Breads (Butter Garlic Naan, Lachha Paratha, Soft Chapati, Malabar Parotta, Kothu Parotta, Mutton Keema Kulcha)
    9. Accompaniments (Raita, Masala Papad, Pickles, Chutneys)
    10. Desserts & Traditional Sweets (Gulab Jamun, Kesar Jalebi, Gajar Halwa, Ladoo, Barfi, Mishti Doi)
    11. Beverages, Paan & Mukhwas (Kullad Masala Chai, Madurai Filter Coffee, Meetha Paan)
  - Live dietary filtering (`All Dishes`, `Pure Veg`, `Non-Veg`), course tabs, subsection filters, and debounced search.

- **Celebration Categories & 8 Indian Marriage Traditions**
  - **Marriage** (deep-scrollable showcase of Hindu, Muslim, Christian, Sikh / Anand Karaj, Jain Satvik / Pure Veg, South Indian Traditional, North Indian Royal / Punjabi, and Bengali & Marathi wedding traditions with ritual sub-tabs and Veg/Non-Veg highlights).
  - **Anniversary**, **Office Functions**, and **Birthday Parties** with tailored catering formats.

- **Interactive UI, Cursor & Spinning 3D Logos**
  - **Compact Chicken Cursor & Bright Fire-Smoke Trail (Desktop):** 36px chicken-shaped cursor with a 10px fiery-orange pointer dot, hover/drag state indicators, and a canvas-rendered bright fire ember and smoke trail.
  - **Selection Glow Effect:** Warm gold, terracotta, and veg-green glow highlights on active navigation links, filter buttons, tabs, event cards, and selected dish cards.
  - **Spinning & Movable 3D Logos:** Enlarged 112px navbar logo and 184px login modal logo with a continuous 10-second rotation plus interactive 3D tilt and drag spring-back.

- **Live Cost Estimator & Booking Form**
  - Real-time calculation across package tiers (`Silver ₹550`, `Gold ₹850`, `Platinum ₹1,250`, or `Custom Menu Only`), custom selected dishes, serving styles (`Buffet`, `Banana Leaf +₹45/plate`, `VIP Plated +₹90/plate`), guest count slider (30–2,000), and 5% GST.
  - Generates an instant booking confirmation with a unique `CC-XXXXXX` reference ID.

- **Account Modal & Mobile Optimization**
  - Unified **Sign In / Create Account** modal accessible from the navbar (`Sign In / Join`), with `localStorage` session persistence.
  - Responsive mobile drawer navigation, `content-visibility: auto` rendering for smooth 111-dish scrolling, `decoding="async"` lazy-loaded images, and touch-safe disabling of desktop cursor/canvas effects.

## Usage

1. Open `catering_connect_luxury_catering_packages_event_food_booking.html` directly in any modern desktop or mobile browser.
2. Select an event category or Indian wedding tradition, then browse or filter the 111-dish menu and click **+ Add to Plate** on desired items.
3. Scroll to **Book Catering** to adjust guest count, tier, and serving style, and submit the form to generate a booking confirmation.
