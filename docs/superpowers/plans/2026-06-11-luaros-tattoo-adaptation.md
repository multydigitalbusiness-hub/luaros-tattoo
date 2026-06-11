# Luaros Tattoo Adaptation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Adapt the existing digital card to the "Luaros Tattoo" studio with dark gold styling, custom generated image assets, updated links, and interactive sections.

**Architecture:** A single-page mobile-optimized glassmorphic card utilizing CSS variables for theme modification, responsive layouts, FontAwesome icons, dynamic vCard download generation, and a custom CSS accordion/details element for clean text presentation.

**Tech Stack:** HTML5, CSS3 (Vanilla CSS variables & Grid/Flexbox), FontAwesome, Javascript (ES6).

---

### Task 1: Generate Premium Image Assets

**Files:**
- Create: `/home/severo/Documentos/Documentos Multy Digital/Clientes Multy Digital/Cartões digitais Publicados/Luaros tatoo/profile.png`
- Create: `/home/severo/Documentos/Documentos Multy Digital/Clientes Multy Digital/Cartões digitais Publicados/Luaros tatoo/background.png`
- Create: `/home/severo/Documentos/Documentos Multy Digital/Clientes Multy Digital/Cartões digitais Publicados/Luaros tatoo/service.png`

- [ ] **Step 1: Generate profile.png logo**
  Generate a professional circular tattoo studio logo with a golden tattoo machine or artistic tattoo-related design, black/dark background, elegant vector-style.
  
- [ ] **Step 2: Generate background.png wallpaper**
  Generate a high-quality blurred background of a luxury modern tattoo studio, warm dim lighting, gold highlights, dark atmospheric texture.
  
- [ ] **Step 3: Generate service.png banner**
  Generate a high-quality close-up of a tattoo session showing a clean workspace with golden accents, a hand holding a tattoo machine doing detailed work, focused lighting.

---

### Task 2: Adapt HTML Content and Dark Gold Styling

**Files:**
- Modify: `/home/severo/Documentos/Documentos Multy Digital/Clientes Multy Digital/Cartões digitais Publicados/Luaros tatoo/index.html`

- [ ] **Step 1: Update metadata and theme variables**
  Update head tags (title, description, og:meta, theme colors) and configure deep charcoal and champagne gold colors in `:root` variables:
  ```css
  :root {
    --primary: #c5a880; /* Dourado champanhe suave */
    --accent: #d4af37; /* Dourado metálico */
    --accent-glow: rgba(212, 175, 55, 0.4);
    --dark-bg: #0b0c10; /* Preto fosco profundo */
    --glass-bg: rgba(20, 20, 20, 0.75);
    --glass-border: rgba(197, 168, 128, 0.2);
    --glass-highlight: rgba(255, 255, 255, 0.05);
    --text-main: #f5f5f7;
    --text-muted: #a0a5b5;
  }
  ```

- [ ] **Step 2: Update Profile and CTA Links**
  Modify body elements to display "LUAROS TATTOO" instead of "ITEC". Change Google Review URL, WhatsApp phone number `(61) 99563-8366` (`5561995638366`), Instagram, and Location.
  
- [ ] **Step 3: Add Accordion / Details sections**
  Add interactive style lists under the description for "Nossos Estilos" (Traço Fino, Pontilhismo, Realismo, Coberturas) and "Biossegurança & Piercing".
  
- [ ] **Step 4: Update JavaScript vCard payload**
  Modify the `downloadVCard` function to download a `.vcf` file containing Luaros Tattoo details (Phone, Org, URL).

---

### Task 3: Manual Verification

**Files:**
- Test: `/home/severo/Documentos/Documentos Multy Digital/Clientes Multy Digital/Cartões digitais Publicados/Luaros tatoo/index.html`

- [ ] **Step 1: Verify links and functionality**
  Open the file locally or inspect the output to ensure:
  - Google Review button directs to: `https://g.page/r/CSyG8x0dPHjuEAE/review`
  - WhatsApp button directs to: `https://wa.me/5561995638366`
  - vCard generated has FN: `Luaros Tattoo` and correct TEL.
