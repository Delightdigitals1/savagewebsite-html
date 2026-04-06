# Savage Aesthetics — Med Spa Website

## 🏢 About
**Savage Aesthetics** is a premier luxury medical spa located at 611 North Main Street, Lafayette, GA 30728. This website serves as their complete digital presence, featuring all services, booking capabilities, product gallery, photo gallery, and HIPAA-compliant communication forms.

---

## ✅ Completed Features

### Core Pages
- **`index.html`** — Full homepage with animated hero, services grid, gallery preview, product preview, testimonials, contact preview, and CTA sections
- **`gallery.html`** — Filterable photo gallery (All, Treatments, Results, Products, Clinic) with lightbox viewer
- **`products.html`** — Medical-grade skincare product gallery (5 products + bundle) with ordering information
- **`contact.html`** — Full booking/contact hub with 3 tabbed forms (Appointment, Message, Telehealth)
- **`privacy.html`** — Full HIPAA Notice of Privacy Practices, Privacy Policy, Telehealth Privacy, and Terms of Service

### Service Pages (each in `/services/` folder)
- **`botox-dysport.html`** — Botox & Dysport injections
- **`microneedling.html`** — Collagen Pin Microneedling
- **`chemical-peels.html`** — Chemical Peels (VI Peel)
- **`dermal-fillers.html`** — Dermal Fillers
- **`wellness-injections.html`** — Wellness Injections (B12, Glutathione, Lipo-MIC, etc.)
- **`weight-loss.html`** — Medical Weight Loss (GLP-1, Semaglutide, Tirzepatide)
- **`telehealth.html`** — Telehealth Services

### Design & UX
- **Color Scheme:** Radiant Gold (#C9A84C), Emerald Green (#1A5E45), Black (#0A0A0A), Warm Neutral (#FAF7F2)
- **Fonts:** Playfair Display (serif/headings) + Montserrat (sans/body)
- **Mobile Responsive:** Full hamburger menu, mobile-first layouts
- **Scroll Animations:** Fade-in on scroll for all content sections
- **Page Loader:** Animated logo loader on every page
- **Lightbox Gallery:** Click-to-expand gallery images
- **FAQ Accordions:** On all service pages and contact page
- **Floating CTA Buttons:** Book Now, Text Us, Call on every page
- **Counter Animations:** Hero stat numbers count up on load

### Branding
- **Logos Used:** Dark version (CKdh7LuX) — black background with gold glitter circle, prominently placed in hero and navigation
- **Hero Images:** Clinic/syringe scene (9MX0unEn) as hero background with branded logo overlay
- **Product Images:** Full product collection (kPTOvrzd) used on homepage and products page

### Communication Options
- Call: (706) 638-4990
- Text: (423) 509-4547
- Email: devanpeek@outlook.com
- HIPAA-Compliant Forms: Appointment Request, General Contact, Telehealth Request
- Social icons: Facebook, Instagram, TikTok, Google

### SEO & Accessibility
- Full `<meta>` tags on every page (title, description, keywords, OG tags)
- Schema.org `MedSpa` structured data on homepage
- Semantic HTML5 structure
- ARIA labels on interactive elements
- Alt text on all images
- Breadcrumb navigation on all inner pages

---

## 📂 File Structure

```
index.html                    ← Main homepage
gallery.html                  ← Photo gallery
products.html                 ← Skincare products
contact.html                  ← Contact & booking forms
privacy.html                  ← HIPAA/Privacy policy

services/
  botox-dysport.html
  microneedling.html
  chemical-peels.html
  dermal-fillers.html
  wellness-injections.html
  weight-loss.html
  telehealth.html

css/
  style.css                   ← Master stylesheet (all styles)

js/
  main.js                     ← Main JavaScript (nav, animations, forms, FAQ)
```

---

## 🌐 Entry Points & URL Structure

| Page | Path | Description |
|------|------|-------------|
| Home | `/index.html` | Main landing page |
| Gallery | `/gallery.html` | Photo gallery |
| Skincare | `/products.html` | Product gallery |
| Contact/Book | `/contact.html` | Forms & contact info |
| Privacy/HIPAA | `/privacy.html` | Legal & privacy policy |
| Botox/Dysport | `/services/botox-dysport.html` | Service page |
| Microneedling | `/services/microneedling.html` | Service page |
| Chemical Peels | `/services/chemical-peels.html` | Service page |
| Dermal Fillers | `/services/dermal-fillers.html` | Service page |
| Wellness Injections | `/services/wellness-injections.html` | Service page |
| Medical Weight Loss | `/services/weight-loss.html` | Service page |
| Telehealth | `/services/telehealth.html` | Service page |

---

## 🚧 Features Not Yet Implemented (Recommended Next Steps)

1. **Online Booking Calendar** — Integrate a real-time booking system (e.g., Acuity Scheduling, Jane App, or Boulevard) for live appointment scheduling
2. **Before & After Gallery** — A dedicated before/after photo section (requires patient consent forms and real photos)
3. **Real Social Media Integration** — Link actual Instagram/Facebook/TikTok profiles; embed Instagram feed
4. **Patient Portal** — Secure patient portal for records, forms, and communication
5. **Reviews Integration** — Pull real Google reviews dynamically
6. **Email Form Backend** — Connect contact/booking forms to a real email service (e.g., Formspree, EmailJS, or custom backend)
7. **Analytics** — Add Google Analytics / Google Search Console tracking code
8. **Blog/Educational Content** — Treatment education articles for SEO
9. **Financing/Payment** — CareCredit or Cherry financing widget integration
10. **Custom Domain** — Set up custom domain (e.g., savageaestheticsga.com)

---

## 📞 Business Information

| Field | Value |
|-------|-------|
| Business Name | Savage Aesthetics |
| Address | 611 North Main Street, Lafayette, GA 30728 |
| Call | (706) 638-4990 |
| Text | (423) 509-4547 |
| Email | devanpeek@outlook.com |

---

## 🔐 HIPAA Compliance

All contact forms include:
- HIPAA Privacy Notice display
- Required consent acknowledgment checkboxes
- Encrypted form submission (HTTPS when deployed)
- Full HIPAA Notice of Privacy Practices on `/privacy.html`
- Separate telehealth consent language
- No PHI stored in frontend code

---

*Built with HTML5, CSS3 (Custom Properties + Flexbox/Grid), Vanilla JavaScript. Fonts: Google Fonts (Playfair Display + Montserrat). Icons: Font Awesome 6. No frameworks used — lightweight and fast.*
