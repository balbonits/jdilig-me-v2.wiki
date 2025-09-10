# 🎨 CSS Design Patterns & Architecture

Comprehensive documentation of CSS design patterns, architectural strategies, and best practices used in the jdilig-me-v2 project.

## 🏗️ Architecture Overview

### **Hybrid Architecture: Tailwind CSS v4 + CSS Modules**

The project uses a sophisticated hybrid approach combining the utility-first benefits of Tailwind CSS with the component isolation of CSS Modules:

```
src/styles/
├── globals.css          # Global styles, Tailwind imports, theme tokens
├── tokens.css          # Design token definitions
└── components/
    └── ComponentName/
        └── style.module.css  # Component-scoped styles
```

### **Four-Layer CSS Hierarchy**

```css
/* 1. ROOT - Global foundation */
:root { 
  --primary-brand: #2563eb;
  --success-accent: #059669;
}

/* 2. COMPONENT - Reusable styles */
.component { 
  background: var(--card-bg-color-default);
  border-radius: 1rem;
}

/* 3. PAGE - Specific overrides (minimize) */
.pageSpecific { 
  margin-bottom: 3rem;
}

/* 4. THEME - Conditional overrides */
:global(.dark) .component { 
  background: var(--card-bg-color-dark);
}
```

---

## 🎯 Core Design Patterns

### **1. Unified Semi-Translucent Design Pattern**

**Philosophy**: All interactive elements share consistent visual language with glassmorphism effects.

**Implementation**:
```css
.card, .heroBanner, .modal {
  background: var(--component-bg-color-default);
  backdrop-filter: blur(10px);
  border: 1px solid var(--component-border-color);
  border-radius: 1rem;
  box-shadow: var(--component-shadow-default);
  transition: all 0.3s ease;
}

.component:hover {
  transform: translateY(-8px);
  box-shadow: var(--component-shadow-hover);
  background: var(--component-bg-color-hover);
}
```

**Benefits**:
- Consistent user experience across all components
- Professional depth with subtle transparency
- Unified hover behavior creates cohesive interaction patterns

### **2. Mobile-First Responsive Pattern**

**Philosophy**: Design for mobile first, enhance for larger screens.

**Breakpoint System**:
```css
/* Mobile: 320px+ (base - no media query needed) */
.component {
  padding: 1rem;
  font-size: 0.875rem;
}

/* Tablet: 768px+ */
@media (min-width: 768px) {
  .component {
    padding: 1.5rem;
    font-size: 1rem;
  }
}

/* Desktop: 1024px+ */
@media (min-width: 1024px) {
  .component {
    padding: 2rem;
    font-size: 1.125rem;
  }
}
```

**Rules**:
- ❌ **NEVER** use `max-width` queries or desktop-first approach
- ✅ **ALWAYS** start with mobile base styles
- ✅ **PROGRESSIVELY** enhance for larger screens

### **3. CSS Custom Properties (Variables) System**

**Three-Tier Theming Architecture**:

```css
/* Tier 1: Root defaults/fallbacks */
:root {
  --color-primary: #2563eb;
  --text-primary: #111827;
  --bg-primary: #ffffff;
}

/* Tier 2: Light mode overrides */
.light {
  --card-bg-color-default: rgba(255, 255, 255, 0.8);
  --border-color-light: rgba(0, 0, 0, 0.1);
}

/* Tier 3: Dark mode overrides */
.dark {
  --card-bg-color-default: rgba(30, 30, 30, 0.8);
  --border-color-light: rgba(255, 255, 255, 0.1);
}
```

**Variable Naming Convention**:
```
--{component}-{property}-{state}

Examples:
--card-bg-color-default
--card-bg-color-hover
--banner-border-color-hover
--button-text-color-disabled
```

### **4. Color System Pattern**

**Semantic Color Architecture**:

```css
/* Professional Recruiter-Focused Palette */
:root {
  /* Primary Professional Colors */
  --primary-brand: #2563eb;      /* Confidence & trust */
  --success-accent: #059669;     /* Success & growth */
  --expertise-highlight: #7c3aed; /* Innovation & expertise */
  --corporate-neutral: #64748b;   /* Stability & reliability */
  --warning-attention: #d97706;   /* Attention & energy */
  
  /* Professional Text Hierarchy */
  --text-primary: #111827;        /* High contrast for readability */
  --text-secondary: #374151;      /* Secondary with authority */
  --text-muted: #6b7280;         /* Professional subtle text */
  --text-light: #9ca3af;         /* Supporting information */
}
```

**7-Color Component Rotation System**:
```css
/* Automatic color cycling for components */
.colorBlue { background: var(--color-blue); }
.colorPurple { background: var(--color-purple); }
.colorTeal { background: var(--color-teal); }
.colorPink { background: var(--color-pink); }
.colorOrange { background: var(--color-orange); }
.colorGreen { background: var(--color-green); }
.colorRed { background: var(--color-red); }

/* Each with corresponding hover states */
.colorBlue:hover { background: var(--color-blue-hover); }
```

---

## 🧩 Component Design Patterns

### **1. Component Structure Pattern**

**Standard File Organization**:
```
ComponentName/
├── index.tsx              # Clean export
├── script.tsx            # Component logic
├── style.module.css      # Scoped styles
└── ComponentName.test.tsx # Tests
```

**CSS Module Structure**:
```css
/* Component base styles (mobile-first) */
.componentName {
  /* Base mobile styles */
}

/* Modifier classes */
.variant1 { /* ... */ }
.variant2 { /* ... */ }

/* State classes */
.hover:hover { /* ... */ }
.active { /* ... */ }
.disabled { /* ... */ }

/* Responsive enhancements */
@media (min-width: 768px) {
  .componentName { /* Tablet styles */ }
}

@media (min-width: 1024px) {
  .componentName { /* Desktop styles */ }
}
```

### **2. Card Component Pattern**

**Base Card Implementation**:
```css
.card {
  /* Unified semi-translucent design */
  background: var(--card-bg-color-default);
  backdrop-filter: blur(10px);
  border: 1px solid var(--card-border-color-default);
  border-radius: 1rem;
  
  /* Layout & spacing */
  padding: 1.5rem;
  min-height: 140px;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  
  /* Interaction */
  transition: all 0.3s ease;
  box-shadow: var(--card-shadow-default);
}

.hover:hover {
  transform: translateY(-8px);
  box-shadow: var(--card-shadow-hover);
  background: var(--card-bg-color-hover);
}
```

**Benefits**:
- Consistent visual hierarchy
- Predictable interaction patterns
- Scalable color system
- Responsive padding adjustments

### **3. Layout Component Pattern**

**Grid System**:
```css
.grid {
  display: grid;
  gap: var(--grid-gap, 1rem);
  grid-template-columns: repeat(auto-fit, minmax(var(--grid-min-width, 300px), 1fr));
}

/* Responsive grid adjustments */
@media (min-width: 768px) {
  .grid {
    gap: var(--grid-gap-tablet, 1.5rem);
    grid-template-columns: repeat(auto-fit, minmax(var(--grid-min-width-tablet, 320px), 1fr));
  }
}
```

**Section Container Pattern**:
```css
.sectionContainer {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

@media (min-width: 768px) {
  .sectionContainer {
    padding: 3rem 2rem;
  }
}

@media (min-width: 1024px) {
  .sectionContainer {
    padding: 4rem 2rem;
  }
}
```

---

## 🎭 Animation & Interaction Patterns

### **1. Hover Animation System**

**Standard Hover Pattern**:
```css
.interactive {
  transition: all 0.3s ease;
  cursor: pointer;
}

.interactive:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-hover);
}

/* Focus states for accessibility */
.interactive:focus {
  outline: 2px solid var(--primary-brand);
  outline-offset: 2px;
}
```

**Staggered Animation Pattern**:
```css
.staggered:nth-child(1) { animation-delay: 0.1s; }
.staggered:nth-child(2) { animation-delay: 0.2s; }
.staggered:nth-child(3) { animation-delay: 0.3s; }
.staggered:nth-child(4) { animation-delay: 0.4s; }
```

### **2. Modal & Overlay Pattern**

**Modal Animation System**:
```css
.modalOverlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(8px);
  z-index: 1000;
  
  /* Animation */
  opacity: 0;
  animation: fadeIn 0.3s ease forwards;
}

.modalContent {
  transform: translateY(100px) scale(0.95);
  animation: slideUp 0.3s ease forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}

@keyframes slideUp {
  to {
    transform: translateY(0) scale(1);
  }
}
```

---

## 🔧 Utility Patterns

### **1. Spacing System**

**Consistent Spacing Scale**:
```css
:root {
  --space-xs: 0.5rem;   /* 8px */
  --space-sm: 1rem;     /* 16px */
  --space-md: 1.5rem;   /* 24px */
  --space-lg: 2rem;     /* 32px */
  --space-xl: 3rem;     /* 48px */
  --space-2xl: 4rem;    /* 64px */
}

/* Usage in components */
.component {
  padding: var(--space-md);
  margin-bottom: var(--space-lg);
}
```

### **2. Typography Pattern**

**Responsive Typography System**:
```css
.heading1 {
  font-size: clamp(2rem, 4vw, 3.5rem);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
}

.body {
  font-size: clamp(0.875rem, 2vw, 1rem);
  line-height: 1.6;
  color: var(--text-secondary);
}
```

### **3. Accessibility Pattern**

**Focus Management**:
```css
/* Visible focus indicators */
.interactive:focus-visible {
  outline: 2px solid var(--primary-brand);
  outline-offset: 2px;
  border-radius: 0.25rem;
}

/* Skip to main content */
.skipLink {
  position: absolute;
  top: -40px;
  left: 6px;
  background: var(--primary-brand);
  color: white;
  padding: 8px;
  text-decoration: none;
  border-radius: 4px;
}

.skipLink:focus {
  top: 6px;
}
```

---

## 📱 Responsive Design Strategies

### **1. Container Query Pattern**

**Component-Based Responsiveness**:
```css
.card {
  container-type: inline-size;
}

/* Component responds to its container, not viewport */
@container (min-width: 300px) {
  .cardContent {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 1rem;
  }
}
```

### **2. Fluid Typography & Spacing**

**Clamp-Based Scaling**:
```css
.fluidText {
  font-size: clamp(1rem, 2.5vw, 1.25rem);
  margin-bottom: clamp(1rem, 3vw, 2rem);
}
```

### **3. Image Optimization Pattern**

**Responsive Images with Art Direction**:
```css
.responsiveImage {
  width: 100%;
  height: auto;
  object-fit: cover;
  border-radius: 0.5rem;
}

/* Different aspect ratios for different breakpoints */
@media (max-width: 767px) {
  .responsiveImage {
    aspect-ratio: 16/9;
  }
}

@media (min-width: 768px) {
  .responsiveImage {
    aspect-ratio: 4/3;
  }
}
```

---

## 🧪 Testing & Quality Assurance

### **1. CSS Testing Strategy**

**Visual Regression Testing**:
- Playwright E2E tests with screenshot comparisons
- Component library testing across multiple viewports
- Cross-browser compatibility testing

**CSS Lint Rules**:
```css
/* Enforced patterns */
/* ✅ Use CSS custom properties */
.good { color: var(--text-primary); }

/* ❌ Avoid magic numbers */
.bad { color: #333333; }

/* ✅ Mobile-first media queries */
@media (min-width: 768px) { /* good */ }

/* ❌ Desktop-first approach */
@media (max-width: 767px) { /* bad */ }
```

### **2. Performance Optimization**

**CSS Optimization Strategies**:
- CSS Modules for automatic tree-shaking
- Critical CSS inlining for above-the-fold content
- CSS custom properties for runtime theme switching
- Minimal specificity to reduce cascade complexity

---

## 🎯 Best Practices Summary

### **✅ DO**
- Start with mobile-first design
- Use CSS custom properties for theming
- Maintain consistent naming conventions
- Implement semantic color systems
- Use container queries for component responsiveness
- Test across multiple browsers and devices
- Implement proper focus management
- Use CSS Modules for component isolation

### **❌ DON'T**
- Use `max-width` media queries (desktop-first)
- Hardcode color values (use variables)
- Create overly specific selectors
- Ignore accessibility focus states
- Mix different spacing scales
- Use inline styles for component styling
- Create magic numbers without documentation
- Skip responsive testing

---

## 🔗 Related Resources

- **[Architecture & Technical](https://github.com/balbonits/jdilig-me-v2/wiki/Architecture-Technical)** - Technical system architecture
- **[User & Developer Guides](https://github.com/balbonits/jdilig-me-v2/wiki/User-Developer-Guides)** - Development workflows
- **[License](https://github.com/balbonits/jdilig-me-v2/wiki/License)** - MIT License and usage guidelines

---

*This CSS architecture enables scalable, maintainable, and accessible styling while providing a consistent professional appearance across all components and pages.*

[← Back to Home](https://github.com/balbonits/jdilig-me-v2/wiki)