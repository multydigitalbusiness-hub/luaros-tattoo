# Design Spec: Luaros Tattoo Digital Business Card

Adapt the single-page glassmorphic digital business card for the tattoo studio "Luaros Tattoo" based in Vale do Amanhecer, Planaltina.

## 1. Project Requirements & Context

### Studio Information
- **Name**: Luaros Tattoo
- **Slogan / Subtitle**: Tatuagem & Body Piercing
- **Description**: 
  "Procurando o melhor estúdio de tatuagem em Planaltina? Na Luaros Tattoo você conta com um tatuador qualificado e experiente para transformar suas ideias em arte na pele. O estúdio é especialista em diversos estilos de tatuagem, com destaque para traço fino (fineline), pontilhismo, realismo e cobertura de tatuagens antigas (cover-up).
  
  Além do trabalho artístico e autoral na pele, o espaço oferece serviços de aplicação de body piercing com joias de alta qualidade. Aqui a biossegurança é prioridade absoluta, utilizando materiais 100% descartáveis e esterilizados para o seu total conforto e segurança.
  
  Venha nos visitar, conhecer o estúdio e fazer um orçamento personalizado aqui no Vale do Amanhecer!"
- **Phone / WhatsApp**: `(61) 99563-8366` (URL encoded phone number for WhatsApp links: `5561995638366`)
- **Instagram**: `https://www.instagram.com/luarostattoo/`
- **Google Review**: `https://g.page/r/CSyG8x0dPHjuEAE/review`
- **Location**: Vale do Amanhecer, Planaltina - DF (Link to Google Maps or coordinate location)

### Theme & Colors (Dark Gold / Premium)
- **Background**: Solid deep charcoal/black background with a blurred luxury tattoo studio wallpaper.
- **Primary Color**: `#c5a880` (Champagne/Luxury Soft Gold) / `#d4af37` (Metallic Gold)
- **Accent Color**: `#aa7c11` (Deep Gold gradient accent) / `#ffffff` (White text)
- **Card Background**: Semi-transparent dark glass (`rgba(15, 15, 15, 0.7)`) with fine golden border and subtle backdrop-blur.

---

## 2. Page Structure & Components

### Background Layer
- Background image: `background.png` containing a premium blurred tattoo studio aesthetic.
- Dark overlay gradient to ensure high readability.

### Glassmorphic Card Container (`.glass-card`)
- Width optimized for mobile screens (max 420px).
- Dynamic 3D interactive tilt effect on mouse movement / touch.
- Subtle gold border highlights.

### Card Sections
1. **Header / Profile**:
   - Circular image container with high-priority logo (`profile.png`).
   - Profile image with gold border ring.
   - Title: **LUAROS TATTOO** with bold typography.
   - Subtitle: **Tatuagem & Body Piercing** in gold.
   - Dynamic pulsing status badge: "Disponível para Orçamentos".
2. **Interactive Accordion / Info Section**:
   - Clean interactive tabs or accordion to view:
     - **Sobre Nós** (Introduction & location).
     - **Especialidades** (Fineline, Pontilhismo, Realismo, Cover-up).
     - **Biossegurança** (Materials 100% disposable & sterilized).
3. **Primary CTA Button**:
   - Golden gradient button: **"AVALIE NO GOOGLE"** linking to the review page.
4. **Action Grid (4 Quick Buttons)**:
   - **WhatsApp**: Link with custom message `https://wa.me/5561995638366?text=Olá,%20gostaria%20de%20fazer%20um%20orçamento%20de%20tatuagem!`
   - **Salvar Contato**: Download vCard `Luaros_Tattoo.vcf`.
   - **Instagram**: Link to Instagram profile `https://www.instagram.com/luarostattoo/`.
   - **Localização**: Direct link to Vale do Amanhecer Google Maps search.
5. **Featured Service Section**:
   - Premium image `service.png` showcasing tattoo art.
   - Clickable card linking directly to WhatsApp.
6. **Footer**:
   - Instagram social icon linking to the official profile.
   - Copyright notice: "© Luaros Tattoo".
   - Developer credit for Multy Digital.

---

## 3. Verification Plan

### Manual Verification Checklist
- Check layout responsiveness on mobile viewports.
- Confirm WhatsApp link opens correct number with pre-filled text.
- Verify Google review button opens correct review URL.
- Test download of the vCard file and verify contact information.
- Verify 3D tilt interaction is smooth and doesn't affect page scrolling.
