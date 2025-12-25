# PhotoStudio - Professional Photography Website

A full-scale, responsive photography business website built with SvelteKit, featuring portfolio showcase, studio session booking, and studio rental with Calendly integration.

## Features

- 🎨 **Modern, Professional Design** - Clean and elegant interface optimized for photography business
- 📱 **Mobile-First Responsive** - Fully responsive design that works perfectly on all devices
- 🖼️ **Portfolio Gallery** - Filterable image gallery to showcase your photography work
- 📅 **Calendly Integration** - Built-in booking system for sessions and studio rentals
- ♿ **Accessible** - WCAG compliant with proper ARIA labels and semantic HTML
- 🚀 **SEO Optimized** - Meta tags, Open Graph, and semantic markup for better search rankings
- ⚡ **Fast Performance** - Built with SvelteKit for optimal performance

## Pages

1. **Home** - Hero section with services overview and call-to-actions
2. **Portfolio** - Filterable gallery showcasing photography work (Portraits, Events, Commercial)
3. **About** - Business information, values, and studio features
4. **Book Session** - Session packages with integrated Calendly booking
5. **Studio Rental** - Rental packages with integrated Calendly booking

## Setup Instructions

### Prerequisites

- Node.js 18+ and npm

### Installation

1. Clone the repository
```bash
git clone https://github.com/MilkWithKnives/fuckthisshit.git
cd fuckthisshit
```

2. Install dependencies
```bash
npm install
```

3. **Configure Calendly Integration** (IMPORTANT)

To get your booking calendars working, you need to set up your Calendly account:

#### Step 1: Create a Calendly Account
- Go to [calendly.com](https://calendly.com) and sign up for a free account
- Complete your profile setup

#### Step 2: Create Event Types
Create two event types in your Calendly dashboard:
- **Photography Session** - For general photo sessions
- **Studio Rental** - For studio space rentals

#### Step 3: Get Your Calendly Username
- Your Calendly username is in your account settings
- It's also visible in your event URLs: `calendly.com/YOUR-USERNAME/event-name`

#### Step 4: Update the Website
Replace `your-calendly-username` with your actual username in these files:

**File: `src/routes/book-session/+page.svelte`** (Line ~89)
```svelte
<div 
  class="calendly-inline-widget" 
  data-url="https://calendly.com/YOUR-USERNAME/photography-session?hide_gdpr_banner=1" 
  style="min-width:320px;height:700px;"
></div>
```

**File: `src/routes/studio-rental/+page.svelte`** (Line ~128)
```svelte
<div 
  class="calendly-inline-widget" 
  data-url="https://calendly.com/YOUR-USERNAME/studio-rental?hide_gdpr_banner=1" 
  style="min-width:320px;height:700px;"
></div>
```

Replace `YOUR-USERNAME` with your actual Calendly username and adjust the event type names to match what you created in Calendly.

### Development

Run the development server:
```bash
npm run dev
```

Visit `http://localhost:5173` in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Customization

### Branding
- Update the logo text in `src/routes/+layout.svelte`
- Change colors in `src/routes/styles.css` (CSS variables at the top)
- Replace contact information in the footer

### Content
- **Portfolio Images**: Replace placeholder images in `src/routes/portfolio/+page.svelte`
- **Services**: Update service descriptions in `src/routes/+page.svelte`
- **About Page**: Customize business information in `src/routes/about/+page.svelte`
- **Pricing**: Update package prices in booking pages

### SEO
- Update meta tags in each page's `<svelte:head>` section
- Replace placeholder URLs in `src/app.html`
- Add your actual domain name for canonical URLs

## Mobile-First Design

This website is built with a mobile-first approach:
- Base styles optimized for mobile devices (320px+)
- Tablet optimizations at 768px+
- Desktop enhancements at 1024px+
- Large desktop improvements at 1440px+

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - see LICENSE file for details

## Support

For issues or questions, please open an issue on GitHub.

---

Built with ❤️ using [SvelteKit](https://kit.svelte.dev/)
