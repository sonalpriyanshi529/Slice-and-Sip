<p align="center">
  <img src="frames/ezgif-frame-240.jpg" alt="A wood-fired margherita pizza with a slice lifted and stretching melted mozzarella, steam rising behind it" width="100%" />
</p>

<h1 align="center">🍕 Slice &amp; Sip</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Bodoni+Moda&weight=600&size=24&duration=2800&pause=1000&color=F2CA50&center=true&vCenter=true&width=760&lines=Made+to+Savor;A+Scroll-Driven+Pizza+Experience;240+Frames%2C+One+Canvas%2C+Zero+Frameworks;Wood-Fired+Pizza+and+Artisanal+Coffee" alt="Typing animation: Made to Savor; a scroll-driven pizza experience; 240 frames, one canvas, zero frameworks; wood-fired pizza and artisanal coffee" />
</p>

<p align="center">
  <a href="https://sonalpriyanshi529.github.io/Slice-and-Sip/"><img src="https://img.shields.io/badge/%E2%96%B6%20LIVE%20DEMO-Visit%20the%20Website-f97316?style=for-the-badge&labelColor=16130b" alt="Visit the live website" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-16130b?style=for-the-badge&logo=html5&logoColor=f97316" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-16130b?style=for-the-badge&logo=css3&logoColor=f2ca50" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-16130b?style=for-the-badge&logo=javascript&logoColor=f97316" alt="Vanilla JavaScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-16130b?style=for-the-badge&logo=tailwindcss&logoColor=f2ca50" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-16130b?style=for-the-badge&logo=nodedotjs&logoColor=f97316" alt="Node.js" />
</p>

<p align="center">
  <a href="https://sonalpriyanshi529.github.io/Slice-and-Sip/">Live Demo</a> &bull;
  <a href="#overview">Overview</a> &bull;
  <a href="#preview">Preview</a> &bull;
  <a href="#features">Features</a> &bull;
  <a href="#getting-started">Getting Started</a> &bull;
  <a href="#project-structure">Structure</a> &bull;
  <a href="#notes">Notes</a>
</p>

---

## Overview

**Slice &amp; Sip** is a cinematic, single-page website for a fictional wood-fired pizza and coffee restaurant. As you scroll, a 240-frame animation plays on an HTML canvas: an empty wooden table, ingredients dropping in, a pizza taking shape, and finally a slice lifting with a long cheese pull. Story cards fade in and out along the way.

Below the animation sits a full restaurant page with a menu, a chef's special, reviews, a gallery, a reservation form and contact details.

It is built with plain HTML, CSS and JavaScript, with no framework and no build step. A small Node.js script serves it locally.

> This is a demo website made for portfolio purposes.

> ### 🌐 [**Visit the live website**](https://sonalpriyanshi529.github.io/Slice-and-Sip/)

---

## Preview

The scroll animation tells a short story. These are real frames from the project's `frames/` folder, one for each story card:

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="frames/ezgif-frame-001.jpg" alt="Frame 1: an empty rustic wooden table with a warm blurred restaurant behind it" width="100%" /><br />
      <sub><b>The Art of the Slice</b><br />An empty canvas: frame 1</sub>
    </td>
    <td align="center" width="50%">
      <img src="frames/ezgif-frame-070.jpg" alt="Frame 70: a whole pizza on the table with basil leaves and steam" width="100%" /><br />
      <sub><b>Fired to Perfection</b><br />The pizza comes together: frame 70</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="frames/ezgif-frame-120.jpg" alt="Frame 120: a slice being lifted from the pizza with melted mozzarella stretching" width="100%" /><br />
      <sub><b>The Ultimate Stretch</b><br />The cheese pull begins: frame 120</sub>
    </td>
    <td align="center" width="50%">
      <img src="frames/ezgif-frame-195.jpg" alt="Frame 195: a lifted slice with long strings of melted cheese above the whole pizza" width="100%" /><br />
      <sub><b>Slice &amp; Sip</b><br />The final pairing: frame 195</sub>
    </td>
  </tr>
</table>

---

## Features

### Scroll animation

- **240 JPEG frames** drawn on a full-screen `<canvas>`, driven by scroll position.
- **Smooth easing:** the displayed frame glides toward the target frame using time-based interpolation, so it feels the same on 60 Hz and 120 Hz screens.
- **Sharp rendering:** the canvas uses the device pixel ratio and an "object-fit: cover" crop, so the picture fills any window size.
- **Loading screen** with a progress bar ("Stoking the flames…") while the frames download.
- **Four story cards** appear at set frame ranges: *The Art of the Slice*, *Fired to Perfection*, *The Ultimate Stretch* and *Slice &amp; Sip*.
- **Mobile friendly:** on screens 768 px wide or narrower, the heavy animation is skipped and a static hero with an *Explore Menu* button is shown instead.

### Restaurant page

| Section | What it shows |
|---|---|
| **Our Story** | "The Art of Sprezzatura": a short brand story next to a looping video |
| **Menu** | Four cards (Wood-Fired Pizza, Artisanal Coffee, Bites &amp; Sides, Sweet Endings) with prices in ₹ |
| **Chef's Signature** | Truffle Burrata Wood-Fired Pizza, with a *Reserve a Slice* button |
| **The Slice &amp; Sip Difference** | Six highlights: fresh ingredients, wood-fired, premium coffee, fast service, cozy atmosphere, free Wi-Fi |
| **Reviews** | Three sample customer reviews |
| **Gallery** | A four-image photo strip |
| **Reserve a Table** | A form for name, email, phone, number of guests, date and time |
| **Visit Us** | Address, opening hours and a map image |

The page also has a transparent navigation bar that turns frosted as you scroll, and a dark, gold-and-ember look using the Bodoni Moda, Hanken Grotesk, Outfit and Inter fonts.

---

## Getting Started

You need [Node.js](https://nodejs.org). The server uses only built-in Node modules, so there is **nothing to install**.

### 1. Get the project

```bash
git clone https://github.com/sonalpriyanshi529/Slice-and-Sip.git
cd Slice-and-Sip
```

### 2. Start the local server

```bash
node server.js
```

### 3. Open the site

Go to **http://localhost:3000** in your browser.

> The page loads Tailwind CSS, Google Fonts and Material Symbols from the web, so you need an internet connection.

### Where the animation frames come from

By default `index.html` loads `frames-manifest.js`, which lists the 240 frames hosted on **Cloudinary**, so the site works without the local images. To use the local `frames/` folder instead, remove or comment out this line in `index.html`:

```html
<script src="frames-manifest.js"></script>
```

The page then falls back to `frames/ezgif-frame-001.jpg` through `ezgif-frame-240.jpg`.

### Optional helper scripts

| Script | Purpose |
|---|---|
| `node copy_frames.js` | Copies your extracted frame JPEGs into `frames/`. Set the source folder first with the `FRAMES_SRC` environment variable. |
| `node generate-manifest.js` | Rebuilds `frames-manifest.js` from your own Cloudinary account. Provide your account details through the `CLOUD_NAME`, `API_KEY` and `API_SECRET` environment variables. |

---

## Project Structure

```text
Slice-and-Sip/
├── index.html            The whole site: markup, styles and the scroll-animation script
├── server.js             Local static server (port 3000, built-in Node modules only)
├── frames/               240 animation frames: ezgif-frame-001.jpg to ezgif-frame-240.jpg
├── frames-manifest.js    List of the 240 Cloudinary frame URLs used by default
├── generate-manifest.js  Builds frames-manifest.js from a Cloudinary account
├── copy_frames.js        Copies extracted frames into frames/
├── app.js                Standalone version of the scroll controller (not loaded by index.html)
└── README.md             This file
```

---

## Tech Stack

| Area | Tools |
|---|---|
| **Markup and logic** | HTML5, vanilla JavaScript, Canvas API |
| **Styling** | CSS3 with custom properties, Tailwind CSS (via CDN) |
| **Fonts and icons** | Google Fonts (Bodoni Moda, Hanken Grotesk, Outfit, Inter), Material Symbols |
| **Media hosting** | Cloudinary (animation frames and the story video) |
| **Local server** | Node.js (`http`, `fs` and `path` only) |

---

## Notes

- **The reservation form is front-end only in this repository.** It sends its data to `/api/reservations`, but `server.js` does not provide that route, so pressing *Confirm Reservation* shows an error message. A backend for that route is needed to take real bookings.
- **Placeholder content:** the phone number, email address, sample reviews and map are demo content for the portfolio.
- **Large first load:** the animation loads 240 frames on desktop, so the first visit shows the loading screen for a moment.

---

## Credits

Made by **Priyanshi Sahu** &mdash; [github.com/sonalpriyanshi529](https://github.com/sonalpriyanshi529).

<p align="center">
  <sub>🍕 Crafted with sprezzatura &nbsp;&bull;&nbsp; <a href="https://sonalpriyanshi529.github.io/Slice-and-Sip/">Live demo</a> &nbsp;&bull;&nbsp; &copy; 2026 Slice &amp; Sip</sub>
</p>
