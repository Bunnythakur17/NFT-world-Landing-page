# NFT Landing Page – CSS Grid Only

## 📌 Project Overview

This project is a responsive **NFT landing page** built by strictly following the given constraints:

* ✅ Layout replicated from the provided design reference
* ✅ **CSS Grid only** for layout (no Flexbox, no frameworks)
* ✅ Fully responsive for **desktop, tablet, and mobile**
* ✅ Use of modern CSS units like `clamp()`, `rem`, `%`
* ✅ Hover interactions added for better UI experience

The goal of this task was not only visual replication but also to demonstrate **strong CSS Grid understanding and responsive design skills**.

---

## 🧠 Difficulties & Challenges Faced

### 1️⃣ Building the Entire Layout Using Only CSS Grid

The biggest challenge was **resisting the natural urge to use Flexbox**. Many sections like:

* Navbar alignment
* Button centering
* Card layouts

are much easier with Flexbox, but here everything had to be achieved using:

* `grid-template-columns`
* `grid-auto-flow`
* `place-items` and `justify-items`

This required careful planning of grid structures at every level.

---

### 2️⃣ Hero Section Image Alignment (`.hero-image`)

This was the **most time-consuming and difficult part** of the entire project.

**Why it was difficult:**

* The hero image needed to feel *floating* and visually balanced
* It had to stay aligned with the text without overlapping or breaking layout
* Responsiveness had to be handled **without Flexbox**

I had to experiment multiple times with:

* Grid column ratios
* `place-items: center`
* Image max-width control

before achieving a stable and responsive result.

---

### 3️⃣ Responsive Design Using Grid + Media Queries Only

Handling responsiveness using only CSS Grid required:

* Rewriting `grid-template-columns` at different breakpoints
* Making sure text, cards, and images reflow naturally

Special care was taken so that:

* Desktop layout feels wide and premium
* Tablet layout remains balanced
* Mobile layout stacks cleanly without clutter

---

### 4️⃣ Using `clamp()` Correctly

Using `clamp()` effectively was challenging because:

* Too small values broke readability on large screens
* Too large values caused overflow on mobile

Multiple iterations were required to find values that worked well across devices.

---

### 5️⃣ Maintaining Visual Feel Without Frameworks

Without Tailwind, Bootstrap, or UI libraries, everything had to be:

* Manually styled
* Carefully spaced
* Consistently themed

This helped improve attention to detail but also increased development time.

---

## 🎯 What This Project Demonstrates

* Strong understanding of **CSS Grid**
* Ability to work under **strict constraints**
* Responsive design thinking
* Problem-solving without relying on shortcuts
* Clean and structured HTML/CSS

---

## 📝 Final Note

This project significantly improved my confidence in using **CSS Grid as a complete layout system** and strengthened my understanding of responsive design fundamentals.

It was challenging, but highly rewarding.
