# PROJECT DOCUMENTATION

## EVENTIFY – DISCOVER EVENTS

---

## 1. Introduction

Eventify is an event discovery website designed to help users explore exciting events happening around them. It showcases upcoming events such as music festivals, technology summits, business conferences, sports marathons, art exhibitions, and food festivals, along with a featured event spotlight and an organizer call-to-action.

The website has a clean, modern, and responsive design that allows visitors to navigate easily across all sections on any device. It is developed using HTML5, CSS3, Bootstrap 5, and Bootstrap Icons.

---

## 2. Objectives of the Project

The main objectives of this project are:

- To create an attractive and user-friendly event discovery website.
- To display upcoming events with cover images, dates, timings, locations, and ticket prices.
- To organize events into clear categories for easy browsing.
- To highlight a featured event ("Event of the Month") and encourage event organizers to host events.
- To learn and implement HTML5, CSS3, and Bootstrap 5 concepts.
- To build a responsive layout that works smoothly on desktop, tablet, and mobile devices.
- To understand CSS custom properties, Flexbox, Bootstrap Grid, transitions, transforms, hover effects, and media queries.

---

## 3. Technologies Used

### HTML (HyperText Markup Language)
HTML is used to create the structure of the website. It organizes the content into semantic sections such as the navigation bar, hero banner, event categories, upcoming events, featured event spotlight, benefits section, organizer banner, newsletter section, and footer.

### CSS (Cascading Style Sheets)
CSS is used to design and style the website. It controls the colour palette (via CSS variables), typography, spacing, shadows, gradients, rounded cards, smooth scrolling, hover animations, and responsive breakpoints.

### Bootstrap 5.3.3 (via CDN)
Bootstrap is used for the responsive grid system (`container`, `row`, `col-*`), sticky collapsible navigation bar, utility classes, badges, buttons, and cards.

### Bootstrap Icons 1.11.3 (via CDN)
Bootstrap Icons are used to display clean vector icons across the logo, event categories, date/time/location details, feature cards, contact details, and social media links.

---

## 4. Website Features

The Eventify website contains the following sections:

### 4.1 Navigation Bar
- Displays the Eventify brand logo with a calendar icon.
- Remains visible at the top of the screen while scrolling (`sticky-top`).
- Contains navigation links: Home, Explore Events, Categories, About Us, and Contact.
- Includes Login and Create Account buttons.
- Collapses into a hamburger toggle menu on smaller screens for easy mobile navigation.

### 4.2 Hero Section
- Displays a "Discover Amazing Experiences" badge.
- Features the main heading: **"Discover Events. Create Memories."**
- Includes a short introduction explaining what Eventify offers.
- Provides two call-to-action buttons: **Explore Events** and **Host an Event**.
- Showcases a large rounded concert image beside the introduction text.

### 4.3 Event Categories
Displays six event category cards:
- Music & Concerts
- Technology
- Business
- Sports Events
- Art & Entertainment
- Food Festivals

Each card includes an icon, category title, and a short description with a hover lift animation.

### 4.4 Upcoming Events
Displays six upcoming event cards with an image, category badge, date box, event title, time, location, ticket price (in INR), and a **Register Now** button:
- **Tech Innovators Summit** – Technology | 15 Jan 2026 | Chandigarh | ₹999
- **Summer Music Festival** – Music | 20 Jan 2026 | Delhi | ₹1,499
- **Startup Growth Conference** – Business | 25 Jan 2026 | Gurugram | ₹799
- **City Marathon 2026** – Sports | 02 Feb 2026 | Chandigarh | ₹499
- **Creative Arts Exhibition** – Art | 10 Feb 2026 | Jaipur | ₹299
- **Street Food Carnival** – Food Festival | 15 Feb 2026 | Ambala | ₹199

### 4.5 Event of the Month
- Highlights a special recommended event in a split two-column layout.
- Features **Grand Music Night 2026** (28 February 2026, Chandigarh, starting at ₹1,999).
- Includes a full-height cover image, featured badge, description, event details, and a **Book Tickets** button.

### 4.6 Why Choose Eventify
Explains the main benefits of the platform using four feature cards:
- Easy Online Registration
- Verified Organizers
- Multiple Categories
- Secure Ticket Booking

### 4.7 Organizer Section
- Features a full-width purple gradient banner titled **"Have an Event to Organize?"**
- Invites organizers to create, promote, and manage events on Eventify.
- Includes a **Start Organizing** call-to-action button.

### 4.8 Newsletter Section
- Allows visitors to enter their email address in a clean input group.
- Contains a **Subscribe** button.
- Provides a visual subscription form for receiving updates and exclusive offers.

### 4.9 Footer & Contact Section
- Displays the Eventify logo and a short description of the platform.
- Contains Quick Links (Home, Explore Events, Categories, About Us, Contact).
- Lists Event Categories shortcuts.
- Shows contact details: Chandigarh, India; `info@eventify.com`; `+91 98765 43210`.
- Includes social media icon links (Facebook, Instagram, X/Twitter, LinkedIn).
- Displays the copyright notice.

---

## 5. HTML Concepts Used

The following HTML elements are used in the project:

| HTML Element | Purpose |
| :--- | :--- |
| `<html>` | Defines the root HTML document |
| `<head>` | Contains page metadata, title, CDN links, and embedded CSS |
| `<meta>` | Defines character encoding and responsive viewport settings |
| `<title>` | Sets the webpage title ("Eventify - Discover Events") |
| `<link>` | Connects external Bootstrap CSS and Bootstrap Icons stylesheets |
| `<style>` | Holds custom CSS styling inside the HTML file |
| `<body>` | Contains all visible webpage content |
| `<nav>` | Creates the sticky navigation bar |
| `<section>` | Divides the webpage into clear thematic sections |
| `<div>` | Groups related elements and defines grid containers/columns |
| `<h1>`, `<h2>`, `<h5>`, `<h6>` | Displays section and card headings |
| `<p>` | Displays paragraphs and event details |
| `<span>` | Displays inline badges, date boxes, prices, and highlighted text |
| `<img>` | Displays event and banner images |
| `<a>` | Creates navigation links, buttons, and social media links |
| `<ul>`, `<li>` | Creates navigation and footer link lists |
| `<i>` | Displays Bootstrap Icons |
| `<input>` | Accepts the user's email address in the newsletter section |
| `<button>` | Creates the mobile menu toggle and Subscribe button |
| `<footer>` | Creates the footer and contact section |
| `<script>` | Loads Bootstrap's JavaScript bundle for navbar toggle behavior |

---

## 6. CSS Concepts Used

### 6.1 CSS Variables (Custom Properties)
Defined inside `:root` to maintain a consistent theme across the site and override Bootstrap defaults:
- `--purple` / `--bs-primary`: `#6546D7`
- `--orange` / `--bs-secondary`: `#FF8A45`
- `--light-bg` / `--bs-light`: `#F6F4FC`
- `--navy` / `--bs-dark`: `#211D35`

### 6.2 CSS Selectors
Element, class, descendant, and grouping selectors are used to target and style components cleanly (e.g., `.event-card img`, `footer h4, footer h5`).

### 6.3 Box Model & Universal Reset
The universal selector (`*`) resets default margin and padding and applies `box-sizing: border-box` for predictable sizing.

### 6.4 Flexbox
Flexbox is used via Bootstrap utilities (`d-flex`, `justify-content-between`, `align-items-center`, `flex-column`, `flex-wrap`) and custom CSS (`display: inline-flex` on `.social-icons a`) to align navbar items, card footers, buttons, and icons.

### 6.5 Bootstrap Grid System
The 12-column responsive grid arranges categories, event cards, feature cards, split banners, and footer columns neatly across screen sizes.

### 6.6 Hover Effects (`:hover` Pseudo-Class)
The `:hover` pseudo-class changes colours, shadows, positions, and padding when the user hovers over navigation links, buttons, category cards, event cards, feature cards, footer links, and social icons.

### 6.7 CSS Transitions & Transforms
Smooth `transition: 0.3s` combined with `transform: translateY(-...)` creates polished lifting animations on cards and buttons.

### 6.8 Gradients & Box Shadows
- A diagonal `linear-gradient` gives visual emphasis to the Organizer section.
- Soft `box-shadow` rules add depth to the navbar, hero image, cards, and hover states.

### 6.9 Smooth Scrolling
`scroll-behavior: smooth` and `scroll-padding-top: 80px` on `html` provide smooth anchor navigation without hiding section headings behind the sticky navbar.

### 6.10 Media Queries
Custom media queries adjust font sizes, spacing, and image heights at two breakpoints:
- `@media (max-width: 991px)` for tablet screens
- `@media (max-width: 576px)` for mobile screens

---

## 7. Responsive Design

The website automatically adjusts its layout based on screen size:

- **Event Categories:** 6 cards per row on desktop, 3 on tablet, 2 on mobile.
- **Upcoming Events:** 3 cards per row on desktop, 2 on tablet, 1 on mobile.
- **Why Choose Eventify:** 4 cards per row on desktop, 2 on tablet, 1 on mobile.
- **Hero & Event of the Month:** 2 columns side-by-side on desktop, stacked vertically on tablet and mobile.
- **Footer:** 4 columns on desktop, 2 on tablet, 1 on mobile.
- **Navbar:** Full horizontal menu on desktop, collapsible hamburger menu on smaller screens.

---

## 8. Advantages of the Website

- Clean, modern, and visually appealing interface.
- Consistent colour theme managed with CSS custom properties.
- Easy navigation with a sticky navbar and smooth scrolling.
- Well-structured event cards with clear date, time, location, and pricing details.
- Fully responsive across desktop, tablet, and mobile devices.
- Smooth hover effects and transitions for better user experience.
- Beginner-friendly, single-file structure requiring no build tools.

---

## 9. Limitations

- The website is currently a front-end static UI prototype.
- Login, Create Account, Register Now, Book Tickets, Start Organizing, and social links are placeholders (`href="#"`).
- The newsletter form does not validate or store email addresses.
- Event listings, prices, and contact details are sample information.
- An active internet connection is required to load Bootstrap CDNs, Bootstrap Icons, and Unsplash images.

---

## 10. Future Scope

The website can be improved in the future by adding:

- Interactive event filtering by clicking category cards.
- Search bar with filters for city, date, and price range.
- Dedicated event details pages or popup modals.
- Working user authentication (Login and Sign Up).
- Online ticket booking and payment gateway integration.
- Organizer dashboard to create and manage events.
- Backend server and database connectivity.
- Newsletter form validation and email integration.

---

## 11. Conclusion

The Eventify – Discover Events website is a front-end web development project created using HTML5, CSS3, Bootstrap 5, and Bootstrap Icons. It provides an organized, attractive, and responsive platform for showcasing events and connecting attendees with experiences.

Through this project, I learned how to structure a modern single-page website using HTML and style it effectively with CSS variables, Flexbox, the Bootstrap Grid system, hover transitions, gradients, shadows, smooth scrolling, and media queries.

Overall, this project strengthened my understanding of front-end web development fundamentals and how HTML, CSS, and Bootstrap work together to create a complete, responsive webpage.
