# Savor & Spice Bistro

A responsive static restaurant website for **Savor & Spice Bistro**. The project presents a bistro landing page with a hero section, about section, customer reviews, contact details, mobile navigation, and a floating back-to-top control.

This project is built with plain HTML, CSS, and JavaScript. It does not require Node.js, npm, a bundler, a backend server, or a database.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Live Page Structure](#live-page-structure)
- [Tech Stack](#tech-stack)
- [Folder Structure](#folder-structure)
- [File Details](#file-details)
- [Asset Inventory](#asset-inventory)
- [External Resources](#external-resources)
- [How to Run](#how-to-run)
- [JavaScript Behavior](#javascript-behavior)
- [Styling Details](#styling-details)
- [Responsive Design](#responsive-design)
- [Customization Guide](#customization-guide)
- [Deployment](#deployment)
- [Manual Testing Checklist](#manual-testing-checklist)
- [Known Issues](#known-issues)
- [Suggested Improvements](#suggested-improvements)
- [License](#license)

## Project Overview

**Savor & Spice Bistro** is a single-page restaurant website. It is designed as a front-facing promotional page where visitors can learn about the bistro, read customer reviews, find contact information, and send an email to book a table.

The site includes:

- A desktop navigation bar.
- A mobile hamburger menu.
- Smooth scrolling between sections.
- A large hero area with a restaurant plate image.
- An about section describing the bistro story.
- A customer review section with profile images and star ratings.
- A contact section with email, phone number, and social handle.
- A floating back-to-top button that appears after the page is scrolled.

## Features

- **Static single-page layout**: Everything runs from `index.html`.
- **Responsive design**: CSS media queries adjust layout for desktop, tablet, and mobile screens.
- **Mobile sidebar navigation**: The hamburger button toggles the navigation menu on smaller screens.
- **Smooth anchor scrolling**: Internal section links scroll smoothly because of `scroll-behavior: smooth`.
- **Back-to-top button**: A fixed button appears after scrolling more than 75 pixels.
- **Restaurant branding**: Uses bistro-themed text, restaurant imagery, and customer review content.
- **External icons**: Uses Font Awesome icons through a CDN.
- **Custom font**: Uses the Poppins font from Google Fonts.
- **No build step**: The project can be opened directly in a browser.

## Live Page Structure

The page is divided into these major areas:

| Section | HTML Area | Purpose |
| --- | --- | --- |
| Header | `<header>` | Contains the site name, desktop navigation links, and mobile burger icon. |
| Hero | `<main>` | Introduces the bistro with a welcome message, social icons, and the `plate1.png` image. |
| About | `<div class="about-section" id="about">` | Shares the bistro story, founding year, chef reference, and food philosophy. |
| Reviews | `<section class="review" id="review">` | Shows three customer review cards with names, ratings, and profile images. |
| Contact | `<div class="contact" id="contact">` | Shows contact email, phone number, LinkedIn handle, and booking email link. |
| Back to Top | `<a href="#" class="back-top">` | Scroll shortcut that becomes visible after the user scrolls down. |

## Tech Stack

| Technology | Used For |
| --- | --- |
| HTML5 | Page structure and content. |
| CSS3 | Layout, colors, typography, animation, responsiveness, and visual styling. |
| JavaScript | Mobile menu toggle and back-to-top visibility. |
| Font Awesome 6.5.1 | Icons for menu, social links, contact details, stars, and back-to-top button. |
| Google Fonts | Poppins font family. |

## Folder Structure

```text
resto/
├── app.js
├── index.html
├── styles.css
├── README.md
└── images/
    ├── p1.png
    ├── p2.png
    ├── p3.png
    ├── pfp.png
    ├── plate1.png
    └── tablesetting.jpg
```

## File Details

### `index.html`

Main HTML file for the website.

Important details:

- Defines the document language as English with `<html lang="en">`.
- Uses UTF-8 character encoding.
- Includes a responsive viewport meta tag.
- Loads Font Awesome from CDN.
- Loads local stylesheet `styles.css`.
- Loads local script `app.js`.
- Contains all visible page content.
- Uses anchor links for page navigation.
- Uses local image assets from the `images/` folder.

Main content blocks:

- Navigation/header.
- Hero landing section.
- About section.
- Customer reviews section.
- Contact section.
- Back-to-top link.

Current page title:

```html
<title>Savor & Spice Bistro - Personal Portfolio</title>
```

The visible page is a restaurant website, so the title could be renamed in the future to something like:

```html
<title>Savor & Spice Bistro - Restaurant Website</title>
```

### `styles.css`

Main stylesheet for the website.

Important details:

- Imports the Poppins font from Google Fonts.
- Defines a CSS custom property:

```css
:root {
  --primary: #222;
}
```

- Applies a global reset with `margin: 0`, `padding: 0`, and `box-sizing: border-box`.
- Sets `scroll-behavior: smooth` globally.
- Uses `html { font-size: 62.5%; }`, which makes `1rem` equal to about `10px` in default browser settings.
- Creates a large decorative triangle background shape with `.shape`.
- Uses flexbox for header, hero, about, and contact layouts.
- Uses CSS Grid for the review cards.
- Includes media queries for responsive behavior.

Notable selectors:

| Selector | Purpose |
| --- | --- |
| `.shape` | Decorative triangular background block on the right side of the hero. |
| `header nav` | Main navigation layout. |
| `.burger` | Mobile hamburger menu button. |
| `.links.show` | Active state for the mobile navigation overlay. |
| `main .container` | Hero layout wrapper. |
| `.icons` | Social icon row in the hero section. |
| `.about-section` | About section layout. |
| `.review .box-container` | Responsive grid for review cards. |
| `.contact` | Contact section wrapper. |
| `.back-top` | Fixed floating back-to-top button. |
| `.back-top.active` | Visible state for the back-to-top button. |

### `app.js`

JavaScript file for simple page interactions.

It handles:

- Showing and hiding the back-to-top button when the user scrolls.
- Opening and closing the mobile navigation menu.
- Closing the mobile navigation menu after a nav link is clicked.

Important selectors:

```js
const toTop = document.querySelector(".back-top");
const burger = document.querySelector(".burger");
const sidebar = document.querySelector(".links");
const links = document.querySelectorAll(".links li a");
```

Back-to-top behavior:

```js
window.addEventListener("scroll", () => {
  if (pageYOffset > 75) {
    toTop.classList.add("active");
  } else {
    toTop.classList.remove("active");
  }
});
```

Mobile menu behavior:

```js
function toggleSidebar() {
  sidebar.classList.toggle("show");
}
```

## Asset Inventory

Existing assets in the `images/` folder:

| File | Dimensions | Size | Current Status |
| --- | ---: | ---: | --- |
| `images/p1.png` | 1918 x 890 | 759.4 KB | Present but not currently used in `index.html`. |
| `images/p2.png` | 1771 x 886 | 1749.7 KB | Present but not currently used in `index.html`. |
| `images/p3.png` | 1530 x 815 | 1915.7 KB | Present but not currently used in `index.html`. |
| `images/pfp.png` | 408 x 612 | 214.8 KB | Used as the profile image in all three review cards. |
| `images/plate1.png` | 709 x 758 | 667.4 KB | Used in the hero section. |
| `images/tablesetting.jpg` | 500 x 750 | 53.1 KB | Used in the about section. |

Referenced image that is currently missing:

| File | Referenced In | Current Status |
| --- | --- | --- |
| `images/quote-img2.png` | Review cards in `index.html` | Missing from the `images/` folder. The browser will show a broken image unless this file is added or the image references are removed. |

## External Resources

This project relies on internet access for:

### Font Awesome

Loaded in `index.html`:

```html
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
/>
```

Used for:

- Hamburger menu icon.
- GitHub icon.
- LinkedIn icons.
- Paper plane icon.
- Phone icon.
- Star rating icons.
- Back-to-top arrow icon.

### Google Fonts

Loaded in `styles.css`:

```css
@import url("https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;...&display=swap");
```

Used for:

- The main page font family: `Poppins`.

If the user is offline, the website will still load, but Font Awesome icons and the Poppins font may not appear correctly.

## How to Run

Because this is a static website, no installation is required.

### Option 1: Open Directly

Open this file in a browser:

```text
index.html
```

### Option 2: Use a Local Static Server

From the project folder, run:

```bash
python -m http.server 5500
```

Then open:

```text
http://localhost:5500
```

### Option 3: Use VS Code Live Server

1. Open the `resto` folder in Visual Studio Code.
2. Install the "Live Server" extension if it is not already installed.
3. Right-click `index.html`.
4. Select "Open with Live Server".

## JavaScript Behavior

### Back-to-Top Button

The `.back-top` button is hidden by default:

```css
opacity: 0;
pointer-events: none;
```

When the page is scrolled more than 75 pixels, JavaScript adds the `.active` class:

```css
.back-top.active {
  opacity: 1;
  pointer-events: auto;
}
```

Clicking the button navigates to `#`, which returns the page to the top.

### Mobile Navigation

The burger menu is hidden on larger screens and shown below `768px`.

When the burger icon is clicked:

```js
sidebar.classList.toggle("show");
```

The `.show` class changes the mobile menu transform from:

```css
transform: translateX(-100%);
```

to:

```css
transform: translateX(0);
```

Each mobile nav link also calls `toggleSidebar()` so the menu closes after a link is selected.

## Styling Details

### Color Palette

Main colors currently used:

| Color | Usage |
| --- | --- |
| `#eee` | Body background and light text on dark buttons. |
| `#111` | Main text color. |
| `#222` | Primary brand color through `--primary`. |
| `#565656` | Hero triangle background shape. |
| `#bababa` | Review card background. |
| `rgba(0, 0, 0, 0.518)` | Mobile menu overlay and shadow-related styling. |

### Typography

- Main font: Poppins.
- Base HTML font size: `62.5%`.
- Many font sizes use `rem`, `vw`, or fixed pixel values.
- Header nav links use `1.7rem`.
- Hero heading uses `3vw` on larger screens and `4rem` on smaller screens.
- Contact heading uses `60px` on large screens and `7vw` on smaller screens.

### Layout Techniques

- Flexbox is used for navigation, hero layout, about section, and contact section.
- CSS Grid is used for review cards:

```css
grid-template-columns: repeat(auto-fit, minmax(30rem, 1fr));
```

- Fixed positioning is used for the back-to-top button.
- Absolute positioning and borders are used for the decorative triangle shape.

## Responsive Design

The stylesheet includes three responsive breakpoints:

### `max-width: 900px`

Adjusts:

- Main container width.
- Hero image dimensions.

### `max-width: 768px`

Adjusts:

- Shows the hamburger menu.
- Converts nav links into a full-screen mobile overlay.
- Stacks the hero layout vertically.
- Shrinks hero image size.
- Centers hero text.
- Adjusts section and contact typography.
- Makes contact text scale better on smaller screens.

### `max-width: 550px`

Adjusts:

- Further reduces heading sizes.
- Adjusts contact section spacing.
- Reduces contact section minimum height.
- Centers some legacy/about text selectors.

## Customization Guide

### Change the Restaurant Name

Update the name in:

- The `<title>` tag in `index.html`.
- The `<h1>` inside `<nav>`.
- The hero heading.
- About and contact copy if needed.

### Change the Brand Color

Edit the `--primary` variable in `styles.css`:

```css
:root {
  --primary: #222;
}
```

This affects:

- Navigation hover underline.
- Social icon background.
- Contact heading accent.
- Contact button.
- Back-to-top button.
- Some borders and line decorations.

### Change Hero Image

Replace:

```html
<img src="./images/plate1.png" alt="plate1" />
```

with another image path.

### Change About Image

Replace:

```html
<img class="about-img" src="./images/tablesetting.jpg" />
```

with another image path.

### Change Contact Details

Update these values in the contact section:

```html
info@savorandspicebistro.com
+1 (123) 456-7890
@savorandspice
```

Also update the booking email link:

```html
<a href="mailto:info@savorandspicebistro.com">
```

### Change Social Links

Update the hero social links:

```html
https://github.com/savorandspice
https://linkedin.com/in/savorandspice
```

### Add a Menu Section

The navigation includes:

```html
<li><a href="#menu">menu</a></li>
```

At the moment there is no section with `id="menu"`. To make this link work, add a section like:

```html
<section id="menu">
  <h1>Menu</h1>
</section>
```

Then add the related CSS in `styles.css`.

## Deployment

This project can be deployed on any static hosting platform.

Good options:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Firebase Hosting
- Any standard web server

The deployed site only needs:

- `index.html`
- `styles.css`
- `app.js`
- `images/`

No server-side runtime is required.

## Manual Testing Checklist

After changes, check these items in a browser:

- The page loads without console errors.
- Font Awesome icons appear.
- Google font loads, or fallback font is acceptable.
- Hero image appears.
- About image appears.
- Review profile images appear.
- Review quote image appears after `images/quote-img2.png` is added, or the quote image markup is removed.
- Header navigation scrolls to the correct sections.
- The `about` link scrolls to the about section.
- The `contact` link scrolls to the contact section.
- The `menu` link works after a menu section is added.
- The burger icon appears below `768px`.
- The mobile menu opens and closes.
- Clicking a mobile nav link closes the mobile menu.
- The back-to-top button appears after scrolling.
- The back-to-top button returns the user to the top.
- Text remains readable on desktop, tablet, and mobile widths.
- No horizontal scrolling appears on mobile.

## Known Issues

These are current project details that may need attention:

1. **Missing menu section**

   The navbar includes a `menu` link:

   ```html
   <a href="#menu">menu</a>
   ```

   But there is no element with `id="menu"` in `index.html`.

2. **Missing quote image**

   The review cards reference:

   ```html
   images/quote-img2.png
   ```

   This file is not currently present in the `images/` folder.

3. **Unused images**

   These files exist but are not currently used by the page:

   - `images/p1.png`
   - `images/p2.png`
   - `images/p3.png`

4. **Page title says "Personal Portfolio"**

   The HTML title currently says:

   ```html
   Savor & Spice Bistro - Personal Portfolio
   ```

   The page content is restaurant-focused, so this title is probably leftover text.

5. **Some CSS appears to be leftover from another project**

   Selectors such as `.projects`, `.about`, `.card`, and `.overview` appear in responsive sections but are not used by the current HTML.

6. **Invalid `box-shadow` value**

   In `styles.css`, this rule has a space between `10` and `px`:

   ```css
   box-shadow: 5px 5px 10 px rgba(0, 0, 0, 0.518);
   ```

   It should be:

   ```css
   box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.518);
   ```

7. **Accessibility improvements are available**

   Some images have empty or missing `alt` text. More descriptive alt text would improve accessibility.

8. **JavaScript uses `pageYOffset` directly**

   The scroll logic works in browsers, but using `window.pageYOffset` would be clearer.

## Suggested Improvements

Possible next improvements:

- Add a real menu section with food categories and pricing.
- Add the missing `quote-img2.png` file or remove the quote image markup.
- Replace repeated profile image usage with separate customer images.
- Remove unused CSS selectors from previous layout experiments.
- Fix the invalid review card `box-shadow`.
- Rename the page title to match the restaurant website.
- Add better `alt` text for all meaningful images.
- Add active navigation highlighting for the current section.
- Improve mobile spacing in the about section.
- Add a footer with copyright and opening hours.
- Add structured data for a restaurant using JSON-LD.
- Add a favicon.
- Optimize large unused images or remove them from the project.
