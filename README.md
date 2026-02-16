# Tea Cozy - Development Log

## Project Overview
A website for Tea Cozy business with logo, navigation, mission banner, featured tea products, locations, and footer.

---

## Project Structure
```
Tea Cozy/
├── index.html
├── style.css
├── README.md
└── resources/
    ├── img-tea-cozy-logo.png
    ├── img-tea-cozy-redline.jpg
    ├── img-mission-background.jpg
    ├── img-locations-background.jpg
    ├── img-berryblitz.jpg
    ├── img-spiced-rum.jpg
    ├── img-donut.jpg
    ├── img-myrtle-ave.jpg
    └── img-bedford-bizarre.jpg
```

---

## Development Steps

### Step 1: Project Setup
- Created empty `style.css` file for styling
- Set up basic HTML structure in `index.html`

### Step 2: Header with Logo and Navigation
**Goal:** Fixed header with logo (left) and nav links (right)

**HTML:**
```html
<header>
  <img src="resources/img-tea-cozy-logo.png" alt="Tea Cozy Logo">
  <nav>
    <a href="#mission">Mission</a>
    <a href="#featured-tea">Featured Tea</a>
    <a href="#locations">Locations</a>
  </nav>
</header>
```

**CSS:**
```css
header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  padding: 10px 20px;
  background-color: black;
  border-bottom: 1px solid seashell;
  z-index: 1000;
}

header img {
  height: 50px;
}

nav {
  margin-left: auto;
  display: flex;
  gap: 15px;
}

nav a {
  color: seashell;
  text-decoration: underline;
  font-size: 22px;
  opacity: 0.9;
}
```

**Key Concepts:**
- `position: fixed` - Header stays at top when scrolling
- `display: flex` - Aligns logo and nav in a row
- `margin-left: auto` on nav - Pushes nav to the right
- `gap` - Spacing between nav links

---

### Step 3: Mission Banner
**Goal:** 700px tall banner with background image and centered text overlay

**HTML:**
```html
<section id="mission">
  <div class="banner">
    <div class="banner-text">
      <h2>Our Mission</h2>
      <h4>Handpicked, Artisanally Curated, Free Range, Sustainable, Small Batch, Fair Trade, Organic Tea</h4>
    </div>
  </div>
</section>
```

**CSS:**
```css
.banner {
  background-image: url('resources/img-mission-background.jpg');
  background-size: cover;
  background-position: center;
  height: 700px;
  display: flex;
  justify-content: center;
  align-items: center;
  border: 1px solid black;
  margin: 0 20px;
}

.banner-text {
  background-color: black;
  opacity: 0.9;
  width: 100%;
  padding: 20px 40px;
  text-align: center;
}

.banner-text h2,
.banner-text h4 {
  color: seashell;
  font-size: 22px;
}
```

**Key Concepts:**
- `background-size: cover` - Image covers entire section
- `display: flex` + `justify-content/align-items: center` - Centers content
- `opacity: 0.9` - Semi-transparent black banner

---

### Step 4: Featured Tea Section
**Goal:** Grid of 5 tea products with images and names

**HTML:**
```html
<section id="featured-tea">
  <h2>Tea of the Month</h2>
  <h4>What's Steeping at The Tea Cozy?</h4>
  <div class="product-grid">
    <div class="product-card">
      <img src="resources/img-berryblitz.jpg" alt="Fall Berry Blitz Tea">
      <h3>Fall Berry Blitz Tea</h3>
    </div>
    <!-- 4 more product cards -->
  </div>
</section>
```

**CSS:**
```css
#featured-tea {
  padding: 60px 20px;
  text-align: center;
}

.product-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  max-width: 1000px;
  margin: 0 auto;
}

.product-card {
  width: 300px;
}

.product-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.product-card h3 {
  color: seashell;
  font-size: 22px;
  margin-top: 10px;
}
```

**Key Concepts:**
- `flex-wrap: wrap` - Items wrap to next line
- `justify-content: center` - Centers items horizontally
- `object-fit: cover` - Images fill space without stretching
- `margin: 0 auto` - Centers the grid container

---

### Step 5: Locations Section
**Goal:** 3 location cards over background image

**HTML:**
```html
<section id="locations">
  <h2>Locations</h2>
  <div class="locations-container">
    <div class="location-card">
      <h3>Downtown</h3>
      <p>384 West 4th St</p>
      <p>Suite 108</p>
      <p>Portland, Maine</p>
    </div>
    <!-- 2 more location cards -->
  </div>
</section>
```

**CSS:**
```css
#locations {
  background-image: url('resources/img-locations-background.jpg');
  background-size: cover;
  background-position: center;
  padding: 60px 20px;
  text-align: center;
  margin: 0 20px;
}

.locations-container {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

.location-card {
  background-color: black;
  padding: 20px;
  width: 300px;
}

.location-card h3,
.location-card p {
  color: seashell;
  font-size: 22px;
}
```

**Key Concepts:**
- Same flexbox pattern as product grid
- Black card backgrounds for contrast over background image

---

### Step 6: Footer
**Goal:** Contact info and copyright

**HTML:**
```html
<footer>
  <h2>The Tea Cozy</h2>
  <h5>contact@theteacozy.com</h5>
  <h5>917-555-8904</h5>
  <p>copyright The Tea Cozy 2017</p>
</footer>
```

**CSS:**
```css
footer {
  background-color: black;
  padding: 20px;
  text-align: center;
  border-top: 1px solid seashell;
  margin: 0 20px;
}

footer h2,
footer h5 {
  color: seashell;
  font-size: 22px;
}

footer p {
  color: seashell;
  font-size: 14px;
  text-align: left;
  margin-top: 20px;
}
```

---

## Design Specifications (from redline)

| Element | Value |
|---------|-------|
| Font-family | Helvetica |
| Font-size | 22px |
| Text color | seashell |
| Background | black |
| Opacity | 0.9 |
| Section spacing | 20px from edges |
| Banner height | 700px |
| Product grid max-width | 1000px |
| Product image height | 200px |

---

## How to Run
1. Open `index.html` in a web browser
2. Navigate using the header links

---

## Completed Features
- ✅ Fixed header with logo and navigation
- ✅ Mission banner with background image and text overlay
- ✅ Featured tea product grid (5 items)
- ✅ Locations section with 3 cards
- ✅ Footer with contact info and copyright
- ✅ Consistent 20px edge spacing throughout
- ✅ Responsive flexbox layouts
