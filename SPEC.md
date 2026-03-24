# FoodieHub - Premium Restaurant E-Commerce Website

## 1. Concept & Vision

A sleek, modern restaurant ordering platform that combines premium aesthetics with seamless functionality. The experience should feel luxurious yet approachable—like stepping into a high-end fast-casual restaurant. The 3D animated hero creates an immediate "wow" factor, while the dark theme with vibrant accents communicates sophistication and appetite appeal.

## 2. Design Language

### Aesthetic Direction
Dark luxury with warm food-centric accents. Think premium steakhouse meets modern tech startup—sophisticated dark backgrounds that make food photography pop, with warm orange/amber highlights that evoke freshness and appetite.

### Color Palette
```
--bg-primary: #0a0a0f (Deep black)
--bg-secondary: #141419 (Card backgrounds)
--bg-tertiary: #1e1e26 (Hover states)
--accent-primary: #ff6b35 (Vibrant orange - CTAs, highlights)
--accent-secondary: #f7931e (Amber - secondary actions)
--accent-glow: rgba(255, 107, 53, 0.4) (Glow effects)
--text-primary: #ffffff (Headlines)
--text-secondary: #b0b0b8 (Body text)
--text-muted: #6b6b75 (Subtle text)
--success: #22c55e (Confirmations)
--border: #2a2a35 (Dividers)
```

### Typography
- **Headlines**: Poppins (700, 600) - Modern, bold, friendly
- **Body**: Inter (400, 500) - Clean, highly readable
- **Fallbacks**: system-ui, sans-serif

### Spatial System
- Base unit: 4px
- Section padding: 80px vertical (desktop), 48px (mobile)
- Card padding: 24px
- Gap between elements: 16px standard, 24px for larger groupings
- Border radius: 12px for cards, 8px for buttons, 9999px for pills

### Motion Philosophy
- **Page transitions**: Smooth fade (300ms ease-out)
- **Hover effects**: Scale 1.02-1.05, 200ms ease
- **Button interactions**: Scale 0.98 on press, lift shadow on hover
- **Scroll animations**: Subtle fade-up, staggered 100ms
- **3D hero**: Continuous slow rotation, floating effect with GSAP
- **Cart sidebar**: Slide from right, 400ms ease-out

### Visual Assets
- **Icons**: Lucide icons via CDN (consistent stroke width)
- **Food images**: Unsplash high-quality food photography
- **3D model**: Procedurally generated burger/pizza using Three.js primitives
- **Decorative**: Subtle gradient overlays, glow effects on accent elements

## 3. Layout & Structure

### Page Structure

**Homepage**
1. Navigation bar (sticky, glass-morphism)
2. 3D Hero section (full viewport height)
3. Featured categories (Pizza, Burgers, Drinks)
4. Popular dishes grid
5. Why choose us (benefits)
6. Contact section with map
7. Footer

**Menu Page**
1. Navigation
2. Category tabs (sticky below nav)
3. Food grid (responsive)
4. Floating WhatsApp button

**Cart Page/Sidebar**
1. Cart items list with quantities
2. Price summary
3. Proceed to checkout button
4. Clear cart option

**Checkout Page**
1. Order summary
2. Customer form (name, phone, address)
3. WhatsApp order button
4. Back to menu link

### Responsive Strategy
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Cart becomes full-screen modal on mobile
- 3D hero simplified on mobile (reduced particles)
- Touch-friendly tap targets (min 44px)

## 4. Features & Interactions

### Navigation
- Sticky header with blur backdrop
- Logo on left, nav links center, cart icon right
- Active state indicator on current page
- Mobile: hamburger menu with slide-in drawer

### 3D Hero Section
- Three.js canvas with burger model (geometric primitives)
- GSAP timeline: continuous Y-axis rotation + floating animation
- Particle system: subtle floating food particles
- Lighting: warm spotlights + ambient glow
- Mouse parallax effect on camera
- Fallback: static image for low-performance devices

### Menu System
- Category tabs: Pizza, Burgers, Drinks
- Each item card shows: image, name, description, price
- Hover: image scale + shadow lift
- Add to cart button with + icon
- Loading state: skeleton cards

### Cart Functionality
- Add item: fly-to-cart animation, cart badge updates
- Quantity controls: +/- buttons with debounce
- Remove item: swipe or X button, confirm animation
- Persist to localStorage
- Real-time total calculation
- Empty state: illustration + "Your cart is empty"

### Checkout
- Form validation (required fields, phone format)
- WhatsApp integration:
  - Format order as readable message
  - Pre-fill phone number
  - Open WhatsApp with complete order
- Success state: confirmation message

### WhatsApp Floating Button
- Fixed position: bottom-right
- Pulse animation on load
- Hover: scale + tooltip "Chat with us"
- Opens WhatsApp with restaurant number

### Contact Section
- Business hours display
- Phone number (clickable)
- Address
- Embedded Google Maps (iframe)

## 5. Component Inventory

### NavBar
- States: default, scrolled (more blur), mobile-open
- Logo: text-based "FoodieHub" with accent color dot
- Links: Home, Menu, Contact (underline on hover/active)
- Cart icon with badge (animated on update)

### HeroSection
- Full viewport canvas for 3D
- Overlay with text content
- CTA button with glow effect
- Scroll indicator at bottom

### FoodCard
- States: default, hover (elevated), loading (skeleton)
- Image with lazy loading + blur-up placeholder
- Badge for "Popular" items
- Price with currency symbol
- Add button: default, hover, active, disabled (in cart)

### CategoryTab
- States: default, active (underline + bold)
- Icon + label
- Smooth transition on switch

### CartItem
- Thumbnail, name, price, quantity controls
- Remove button (appears on hover desktop)
- Swipe to delete on mobile

### QuantityControl
- Minus, number display, plus buttons
- Disabled minus at 1
- Disabled plus at max (10)

### Button
- Variants: primary (filled), secondary (outline), ghost
- States: default, hover, active, disabled, loading
- Sizes: sm, md, lg

### Input
- States: default, focus, error, disabled
- Label above
- Error message below
- Focus ring in accent color

### WhatsAppButton
- Fixed position
- Icon + optional label
- Pulse animation
- Tooltip on hover

### Footer
- Logo + tagline
- Quick links
- Contact info
- Social icons
- Copyright

## 6. Technical Approach

### Stack
- **HTML5**: Semantic structure
- **Tailwind CSS**: Via CDN (play mode for customization)
- **Vanilla JavaScript**: ES6+ modules
- **Three.js**: 3D graphics
- **GSAP**: Animations
- **LocalStorage**: Cart persistence

### Architecture
```
index.html          - Main entry point with all sections
├── <style>         - Custom CSS (Tailwind + custom)
├── <body>          - All page sections with IDs
└── <script>        - Main application logic
```

### Data Model
```javascript
// Menu Item
{
  id: string,
  name: string,
  description: string,
  price: number,
  category: 'pizza' | 'burgers' | 'drinks',
  image: string,
  popular: boolean
}

// Cart Item
{
  item: MenuItem,
  quantity: number
}

// Order
{
  items: CartItem[],
  customer: {
    name: string,
    phone: string,
    address: string
  },
  total: number
}
```

### Key Implementation Details
- SPA-style navigation using hash routing
- Event delegation for dynamic content
- Debounced cart updates
- Intersection Observer for scroll animations
- RequestAnimationFrame for 3D loop
- Responsive images with srcset consideration
- Accessibility: focus management, ARIA labels, keyboard navigation

### Performance Optimizations
- Lazy load images below fold
- Reduce 3D complexity on mobile
- Throttle scroll handlers
- Use CSS transforms for animations (GPU accelerated)
- Minimize DOM reflows
- Cache DOM queries
