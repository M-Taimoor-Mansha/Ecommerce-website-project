# ShoPperZ | Responsive E-Commerce Website

A modern, responsive e-commerce storefront built with **HTML5, CSS3, and Vanilla JavaScript (ES6+)**. ShoPperZ demonstrates a contemporary online shopping interface with a promotional image slider, product catalogue, product cards, interactive cart counter, mobile navigation, and responsive layouts.

The project focuses on front-end development, visual presentation, responsive design, and basic browser-side interactions. It runs as a static website and does not require a backend, database, build process, or package installation.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Website Sections](#website-sections)
- [Product Catalogue](#product-catalogue)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [How It Works](#how-it-works)
- [Responsive Design](#responsive-design)
- [Design System](#design-system)
- [Customization](#customization)
- [Adding Products](#adding-products)
- [External Resources](#external-resources)
- [Deployment](#deployment)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Potential Improvements](#potential-improvements)
- [Credits and Attribution](#credits-and-attribution)
- [Disclaimer](#disclaimer)
- [Author](#author)
- [License](#license)

---

## Project Overview

**ShoPperZ** is a front-end e-commerce website concept designed to showcase a clean and engaging online shopping experience. Its catalogue combines fashion, electronics, home essentials, accessories, and other everyday products in a single storefront.

The interface uses a dark visual theme with warm amber accents, modern typography, product imagery, promotional badges, and animated interactions. The layout adapts to desktop, tablet, and mobile screen sizes.

The project demonstrates:

- Structuring an e-commerce storefront with semantic HTML.
- Building responsive layouts using CSS Grid and Flexbox.
- Creating reusable product-card patterns.
- Implementing browser-side interactions with JavaScript.
- Building a timed promotional image slider.
- Updating a shopping-cart item counter.
- Creating a mobile navigation overlay.
- Organizing a simple static front-end project.

### Project details

| Property | Details |
|---|---|
| Project name | ShoPperZ |
| Project type | E-commerce storefront UI |
| Architecture | Static, client-side website |
| Front end | HTML5, CSS3, Vanilla JavaScript |
| Product catalogue | 17 sample products |
| Currency displayed | USD ($) |
| Main theme | Dark interface with amber accents |
| Backend | Not implemented |
| Database | Not implemented |
| Build system | Not required |

---

## Features

### 1. Modern storefront header

- ShoPperZ brand logo.
- Desktop navigation menu.
- Navigation links for Home, Shop, Our Products, Contact Us, and About Us.
- Product search input in the header.
- Shopping-cart icon.
- Live cart item-count badge.
- Hamburger menu for smaller screens.
- Sticky navigation header.
- Semi-transparent background with a backdrop blur effect.

### 2. Promotional image slider

A large promotional banner introduces the storefront and highlights different product collections.

Features include:

- Five promotional images.
- Automatic slide transitions.
- Five navigation dots.
- Active-dot indication.
- Manual slide selection using the dots.
- Animated promotional text.
- Gradient overlay for text readability.
- Explore Now call-to-action linking to the product section.

The slider is implemented using CSS keyframe animation and JavaScript-controlled navigation.

### 3. Product catalogue

The main shopping section displays 17 sample products in a responsive product grid.

Each product card contains:

- Product image.
- Product name.
- Short product description.
- Displayed price in US dollars.
- Add-to-cart button.
- Optional promotional badge.

Product cards include hover animations, image zoom effects, shadow transitions, and highlighted borders.

### 4. Product promotional badges

Products can display promotional labels to make selected items stand out.

The current badge types are:

| Badge | Purpose |
|---|---|
| HOT | Highlights selected popular products |
| NEW | Identifies products presented as new |
| SALE | Highlights promotional or discounted products |

These are visual labels. The project does not implement an inventory or discount calculation system.

### 5. Interactive shopping-cart counter

The shopping-cart interface includes:

- Cart icon in the header.
- Initial item count of zero.
- Add-to-cart buttons on product cards.
- Counter increment when an Add to Cart button is selected.
- Animated cart badge feedback.
- Visual feedback animation on the selected product card.

The counter represents the number of Add to Cart clicks during the current page session. It does not currently maintain individual product quantities or calculate a shopping-cart total.

### 6. Responsive mobile navigation

The mobile menu provides a full-screen navigation overlay.

Features include:

- Hamburger menu button.
- Full-screen dark overlay.
- Centered navigation links.
- Close button.
- Animated visual styling.
- Responsive visibility based on screen width.

### 7. Search interface

The header includes a product search input with a search icon and placeholder text.

The input is currently a visual interface element. Search filtering and live product-search functionality have not been implemented in the current JavaScript.

### 8. Product-focused design

The product cards use:

- Square product-image containers.
- Consistent card spacing.
- Product names and descriptions.
- Clearly highlighted prices.
- Dedicated add-to-cart buttons.
- HOT, NEW, and SALE labels.
- Hover elevation and image scaling.

### 9. Social media and footer

The footer includes:

- ShoPperZ brand identity.
- Brand tagline.
- Social media icon links.
- Products section.
- Services section.
- Company section.
- Get Help section.
- Copyright-style footer text.

The footer links are currently presentation elements and are not connected to separate information pages or business services.

---

## Website Sections

### Header

The header is positioned at the top of the viewport and remains visible while scrolling.

It contains the brand, search input, desktop navigation, cart counter, and mobile menu control.

### Hero section

The hero section displays five promotional images in an automatically animated slider.

Its content includes:

- New Season. New Deals.
- Shop the Latest Trends.
- Explore Now button.
- Slider navigation dots.

### Products section

The main product area displays the complete sample catalogue in a responsive CSS Grid layout.

The section includes a heading, supporting subtitle, product imagery, descriptions, prices, and add-to-cart controls.

### Footer

The footer provides brand information, social media icons, grouped navigation labels, and copyright text.

---

## Product Catalogue

The current catalogue contains 17 sample products across fashion, electronics, home appliances, furniture, and lifestyle categories.

| # | Product | Displayed Price |
|---:|---|---:|
| 1 | Shoes | $5.00 |
| 2 | Men's T-Shirt | $6.34 |
| 3 | Jeans | $9.00 |
| 4 | Watch | $9.10 |
| 5 | Smart Phone | $20.00 |
| 6 | Television | $18.00 |
| 7 | Hoodies | $6.70 |
| 8 | Dinner Set | $10.00 |
| 9 | Blankets | $9.90 |
| 10 | Laptop | $99.00 |
| 11 | Microwave | $30.00 |
| 12 | Coffee Maker | $29.70 |
| 13 | Bed | $100.00 |
| 14 | Air Conditioner | $78.00 |
| 15 | Book | $9.00 |
| 16 | Bag | $36.50 |
| 17 | Sarees | $25.60 |
| 18 | Washing Machine | $56.00 |

**Catalogue note:** The source contains 18 product cards. Prices and descriptions are sample presentation data, not live product offers.

---

## Technology Stack

| Technology / Library | Purpose |
|---|---|
| HTML5 | Semantic page structure and content |
| CSS3 | Styling, responsive layouts, transitions, and animations |
| JavaScript (ES6+) | Cart counter, slider navigation, and mobile menu interactions |
| CSS Grid | Responsive product catalogue layout |
| Flexbox | Header, cards, footer, and component alignment |
| CSS Custom Properties | Centralized design tokens and theme values |
| CSS Keyframes | Automatic promotional slider and entrance animations |
| Web Animations API | Cart badge and product-card feedback animations |
| Google Fonts | Outfit typography |
| Ionicons 4.5.10 | Navigation, shopping-cart, search, and social icons |
| Pexels | Remote promotional and product imagery |

### Frameworks and build tools

The current project uses plain HTML, CSS, and JavaScript.

It does not require:

- React
- Vue
- Angular
- Bootstrap
- Tailwind CSS
- Node.js
- npm
- Vite
- Webpack

Ionicons and Google Fonts are loaded externally through CDN and Google Fonts resources.

---

## Project Structure

The repository uses a simple static-file structure:

```text
Ecommerce-website-project/
│
├── index.html       # Main storefront HTML
├── styles.css       # Theme, layout, animations, and responsive styling
├── script.js        # Slider, cart counter, and mobile navigation logic
└── README.md        # Project documentation
```

### Source file responsibilities

| File | Description |
|---|---|
| `index.html` | Defines the page metadata, header, navigation, promotional slider, product catalogue, footer, and external resources. |
| `styles.css` | Defines the dark theme, amber accent colors, typography, layout, product cards, animations, and responsive breakpoints. |
| `script.js` | Implements the mobile menu, cart counter, cart feedback animations, slider-dot updates, and manual slider navigation. |
| `README.md` | Provides project information, setup instructions, feature documentation, and limitations. |

---

## Getting Started

### Requirements

- A modern web browser.
- An internet connection for Google Fonts, Ionicons, and remote product images.
- Git, if you want to clone the repository.
- A local development server is recommended.

There are no package installations, environment variables, API keys, or database setup steps.

### 1. Clone the repository

```bash
git clone https://github.com/M-Taimoor-Mansha/Ecommerce-website-project.git
```

### 2. Open the project directory

```bash
cd Ecommerce-website-project
```

### 3. Run the website

**Option A: Visual Studio Code Live Server**

1. Open the cloned project folder in Visual Studio Code.
2. Install the Live Server extension if necessary.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

**Option B: Python HTTP server**

If Python is installed, run:

```bash
python -m http.server 5500
```

Open the following address in your browser:

```text
http://localhost:5500
```

**Option C: Open directly**

You can open `index.html` directly in a modern browser. Using a local development server is recommended.

---

## How to Use

| Action | Instructions |
|---|---|
| Open the storefront | Load `index.html` in your browser. |
| Browse products | Scroll to the Our Products section. |
| Explore promotional slides | Wait for automatic transitions or select a slider dot. |
| Explore the catalogue | Select Explore Now in the hero section. |
| Add an item | Select the cart button on a product card. |
| View the cart count | Check the number displayed on the header cart icon. |
| Open mobile navigation | Select the hamburger icon on smaller screens. |
| Close mobile navigation | Select the close icon. |
| Visit footer sections | Scroll to the bottom of the page. |

---

## How It Works

### 1. HTML structure

The main document is organized into semantic sections:

- Header and navigation.
- Promotional hero slider.
- Product catalogue.
- Footer.

Product cards are written directly in the HTML. Each card has a unique element ID and contains its own image, product name, description, price, and Add to Cart button.

### 2. CSS styling

The stylesheet controls the overall visual presentation.

CSS custom properties are declared in the `:root` selector and reused throughout the stylesheet.

CSS Grid automatically adjusts the number of product columns according to the available viewport width.

CSS transitions and keyframes provide the hover effects, promotional slider movement, and other visual animations.

### 3. Mobile menu logic

The JavaScript selects the hamburger button, close button, and mobile menu.

- Selecting the hamburger button makes the menu visible.
- Selecting the close button hides the menu.

The menu visibility is controlled through inline CSS style changes.

### 4. Cart counter logic

The cart counter begins at zero:

```javascript
let cartCount = 0;
```

Each product Add to Cart button has a click event listener.

When selected:

1. The counter increases by one.
2. The cart badge text updates.
3. A short pulse animation runs on the cart badge.
4. The selected product card receives temporary visual feedback.

The current implementation counts button clicks rather than tracking actual cart line items.

### 5. Promotional slider logic

The hero slider contains five images.

CSS keyframes automatically move the slider through its five positions over a 15-second animation cycle.

JavaScript calculates the approximate interval for each slide and updates the active navigation dot.

Selecting a dot:

1. Reads its `data-index`.
2. Updates the current slide index.
3. Updates the active dot.
4. Temporarily disables the CSS animation.
5. Moves the slider to the selected image.
6. Restores the CSS animation after three seconds.

---

## Responsive Design

The layout uses CSS media queries to adapt to different devices.

| Screen size | Behavior |
|---|---|
| Above 1024px | Full desktop navigation and larger product layout |
| 1024px and below | Desktop navigation is hidden, mobile menu control appears, spacing is reduced |
| 640px and below | Compact header, smaller hero text, adjusted product grid, and mobile-friendly spacing |
| 420px and below | Header search is hidden and product cards use a two-column layout |

Other responsive techniques include:

- Flexible header spacing.
- CSS Grid with automatic column sizing.
- Flexible product cards.
- Responsive typography.
- Viewport-relative hero dimensions.
- Mobile-specific padding and spacing.

---

## Design System

ShoPperZ uses a dark interface with warm amber as its primary accent.

### Color palette

| Token | Value | Usage |
|---|---|---|
| Primary background | `#0a0a0f` | Main page background |
| Secondary background | `#111118` | Sections and footer |
| Card background | `#16161f` | Product cards and controls |
| Card hover | `#1e1e2a` | Hovered product cards |
| Primary accent | `#f5a623` | Prices, buttons, and highlights |
| Dark accent | `#c8821a` | Accent variation |
| Primary text | `#f0f0f5` | Main text |
| Muted text | `#8888a0` | Supporting text |
| Dim text | `#555568` | Secondary labels |

### Typography

The primary typeface is **Outfit**, loaded from Google Fonts with multiple font weights.

### Visual characteristics

- Dark premium storefront aesthetic.
- Amber highlights and interactive controls.
- Rounded product cards.
- Glass-like header background.
- Subtle shadows and glow effects.
- Image zoom on hover.
- Animated promotional content.
- Responsive product grid.

---

## Customization

### Change the color theme

Open `styles.css` and locate the `:root` variables near the beginning of the file.

For example:

```css
:root {
  --bg-primary: #0a0a0f;
  --bg-secondary: #111118;
  --bg-card: #16161f;
  --bg-card-hover: #1e1e2a;
  --accent: #f5a623;
  --accent-dark: #c8821a;
  --text-primary: #f0f0f5;
  --text-muted: #8888a0;
}
```

Change these values to customize the appearance.

### Change the brand name

Search for `ShoPperZ` in `index.html` and replace it with your preferred brand name.

### Change the promotional slider images

Find the `.img-slider` element in `index.html`.

Replace the existing image URLs with your own images. If you change the number of slides, also update the navigation dots and check the JavaScript slide-count logic.

### Change the promotional text

Update the following elements in `index.html`:

- `.hero-tagline`
- `.hero-title`
- `.hero-cta`

### Change the typography

The Outfit font is loaded in the document head of `index.html` and also referenced by the stylesheet. Update the font resource and `font-family` declarations if you want a different typeface.

---

## Adding Products

Products are currently written directly inside the `.container` element in `index.html`.

To add a product:

1. Open `index.html`.
2. Locate the Products Section.
3. Copy an existing `article.items` product card.
4. Give it a unique ID.
5. Replace its image and alternative text.
6. Update the product name and description.
7. Set the displayed price.
8. Add an optional HOT, NEW, or SALE badge.
9. Save and refresh the page.

Example product-card structure:

```html
<article class="items" id="product-example">
  <div class="img-wrap">
    <img
      src="https://example.com/product-image.jpg"
      alt="Example Product"
    >
    <span class="badge new">NEW</span>
  </div>

  <div class="card-body">
    <div class="name">EXAMPLE PRODUCT</div>
    <div class="info">A short product description.</div>

    <div class="card-footer">
      <div class="price">$25.00</div>

      <button
        class="add-btn"
        aria-label="Add Example Product to cart"
      >
        <ion-icon name="cart"></ion-icon>
      </button>
    </div>
  </div>
</article>
```

The JavaScript attaches click listeners to all elements with the `.add-btn` class when the page initializes. Add new product cards in the HTML before the script runs so their buttons receive the event listeners.

---

## External Resources

The project uses the following external services and resources:

| Resource | Purpose |
|---|---|
| Google Fonts | Outfit font family |
| Ionicons 4.5.10 | Interface and social media icons |
| Pexels | Promotional and product photography |
| unpkg CDN | Ionicons stylesheet and JavaScript distribution |

The images are referenced through remote Pexels image URLs. They are not stored locally in the repository.

The website therefore requires internet access for these external resources to load correctly.

---

## Deployment

ShoPperZ is a static website and can be deployed to any hosting platform that serves HTML, CSS, and JavaScript files.

### GitHub Pages

1. Open the repository on GitHub.
2. Navigate to **Settings**.
3. Select **Pages**.
4. Choose the `main` branch as the deployment source.
5. Select the repository root directory.
6. Save the settings.
7. Wait for GitHub Pages to publish the website.

### Vercel

1. Sign in to Vercel.
2. Import the GitHub repository.
3. Select the repository root as the project directory.
4. Leave the build command empty.
5. Deploy the project as a static site.

### Netlify

1. Import the GitHub repository into Netlify.
2. Set the publish directory to the repository root.
3. Leave the build command empty.
4. Deploy the site.

For all deployment options, make sure the following files are included in the published root:

- `index.html`
- `styles.css`
- `script.js`

No server-side runtime or build output directory is required.

---

## Current Scope and Limitations

ShoPperZ is currently a front-end storefront demonstration. The following distinctions are important:

| Feature | Current implementation |
|---|---|
| Product catalogue | 18 static product cards |
| Product images | Remote image URLs |
| Product prices | Hardcoded sample values |
| Add to Cart | Increments a page-session counter |
| Cart item details | Not implemented |
| Cart total | Not implemented |
| Cart persistence | Not implemented |
| Product search | Input interface only, no filtering logic |
| Product categories | Products are displayed in one grid |
| Product details page | Not implemented |
| Checkout | Not implemented |
| Payment gateway | Not implemented |
| User registration | Not implemented |
| User login | Not implemented |
| Backend API | Not implemented |
| Database | Not implemented |
| Inventory management | Not implemented |
| Order management | Not implemented |
| Admin dashboard | Not implemented |

Additional notes:

- Refreshing the page resets the cart counter to zero.
- The cart icon does not currently open a cart drawer or cart page.
- Product navigation and footer links are mostly placeholder links.
- Promotional badges do not represent live stock or discount information.
- Product images and font resources depend on third-party availability.
- The copyright year range is static text in the HTML.

The application should not be treated as a production-ready online store or used to process real customer orders in its current form.

---

## Troubleshooting

### The website opens without styling

Check that `styles.css` is in the same directory as `index.html` and that the stylesheet reference is correct:

```html
<link rel="stylesheet" href="./styles.css">
```

### Product images are not loading

- Check your internet connection.
- Open the image URL directly in your browser.
- Confirm that the external image resource is still available.
- Replace unavailable URLs with working image URLs.

### Icons are missing

The project loads Ionicons through unpkg. Check whether the CDN is accessible and verify that the Ionicons stylesheet and script are loading.

### Add to Cart buttons are not updating the badge

- Confirm that `script.js` is loaded at the bottom of `index.html`.
- Check the browser developer console for JavaScript errors.
- Confirm that product buttons use the `.add-btn` class.
- Confirm that the cart badge uses the `.cart-badge` class.

### Mobile navigation is not opening

Check that the IDs used in the HTML match the JavaScript selectors:

- `ham-btn`
- `close-btn`
- `mobile-menu`

### Slider dots are not working

Confirm that each dot has a valid `data-index` corresponding to one of the five slider images.

---

## Potential Improvements

The following enhancements could turn the current storefront demonstration into a more complete e-commerce application:

### Shopping experience

- Functional product search and filtering.
- Product categories and sorting.
- Individual product detail pages.
- Product quantity controls.
- A complete cart drawer or cart page.
- Subtotal, shipping, tax, and total calculations.
- Persistent cart storage.
- Wishlist functionality.

### Customer functionality

- User registration and authentication.
- Customer profiles and addresses.
- Order history.
- Order tracking.
- Saved payment methods through a secure payment provider.

### Commerce and backend

- Product database and inventory management.
- Backend API.
- Secure checkout.
- Payment gateway integration.
- Order processing and confirmation.
- Admin dashboard.
- Product and order management.
- Stock availability and discount validation.

### Quality and accessibility

- Improved keyboard navigation.
- Accessible labels and focus management.
- Automated browser testing.
- Image optimization and local asset management.
- Loading and error states.
- Performance and SEO improvements.

These are proposed future enhancements, not existing features.

---

## Credits and Attribution

- **Project name:** ShoPperZ.
- **Typography:** Outfit from Google Fonts.
- **Icons:** Ionicons.
- **Photography:** Pexels image resources.
- **Core implementation:** HTML5, CSS3, and Vanilla JavaScript.

Third-party assets, libraries, and services remain subject to their respective licenses and terms of use.

## Disclaimer

ShoPperZ is an independent front-end e-commerce demonstration project created for educational and portfolio purposes.

It is not connected to a real retail business and does not currently sell products, accept payments, process orders, or manage customer accounts. Product names, prices, descriptions, and promotional labels are illustrative sample content.

## Author

**Muhammad Taimoor Mansha**

- GitHub: [@M-Taimoor-Mansha](https://github.com/M-Taimoor-Mansha)
- LinkedIn: [Muhammad Taimoor Mansha](https://linkedin.com/in/muhammad-taimoor-mansha-a09455228)
- Portfolio: [Personal Portfolio](https://m-taimoor-mansha.github.io/Portfolio/)

## License

No explicit license file was verified in the repository during this review. Unless a license is added, the project should be treated as having all rights reserved by its copyright holder. Do not assume the source code or third-party assets are available for unrestricted reuse or redistribution.
