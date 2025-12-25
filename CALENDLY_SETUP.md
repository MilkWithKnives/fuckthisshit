# Calendly Setup Instructions

This guide will help you set up Calendly integration for your photography website's booking pages.

## What is Calendly?

Calendly is a scheduling tool that allows clients to book appointments with you automatically. It integrates seamlessly with this website and syncs with your calendar.

## Step-by-Step Setup

### 1. Create a Calendly Account

1. Go to [calendly.com](https://calendly.com)
2. Click "Sign Up" in the top right
3. Sign up with your email (a free account is sufficient to start)
4. Complete the onboarding process:
   - Add your availability (when you're available for bookings)
   - Connect your calendar (Google Calendar, Outlook, etc.)
   - Set your timezone

### 2. Create Event Types

You need to create two event types - one for photography sessions and one for studio rentals.

#### Create Photography Session Event Type

1. In your Calendly dashboard, click "Event Types" in the left menu
2. Click "+ Create" or "+ New Event Type"
3. Choose "One-on-One" event type
4. Fill in the details:
   - **Event name**: `photography-session` (this is important - use lowercase with hyphens)
   - **Location**: Add your studio address or offer "In-person meeting" option
   - **Description**: Add details about what clients should prepare
   - **Event link**: Should be `calendly.com/your-username/photography-session`
   - **Duration**: Set options like 30 min, 1 hour, 2 hours (let clients choose)
   - **Availability**: Set when you're available for sessions
5. Customize booking page appearance (colors, logo)
6. Set up notifications (email confirmations, reminders)
7. Click "Save & Close"

#### Create Studio Rental Event Type

1. Click "+ Create" again for a new event type
2. Choose "One-on-One" event type
3. Fill in the details:
   - **Event name**: `studio-rental` (lowercase with hyphens)
   - **Location**: Your studio address
   - **Description**: Include rental terms, what's included
   - **Event link**: Should be `calendly.com/your-username/studio-rental`
   - **Duration**: Set options like 2 hours, 4 hours, 8 hours (Half day, Full day)
   - **Availability**: Set when studio is available for rental
4. Customize and save

### 3. Find Your Calendly Username

Your Calendly username is in your account URL:
- Go to your Calendly dashboard
- Click on "Event Types"
- Click on any event to view it
- Look at the URL: `calendly.com/YOUR-USERNAME/event-name`
- Your username is the part after `calendly.com/` and before the event name

Example: If your URL is `calendly.com/john-photographer/photography-session`, your username is `john-photographer`

### 4. Update the Website Files

Now you need to add your Calendly username to the website code.

#### Update Book Session Page

1. Open the file: `src/routes/book-session/+page.svelte`
2. Find line ~89 (search for "your-calendly-username")
3. Replace this:
```html
data-url="https://calendly.com/your-calendly-username/photography-session?hide_gdpr_banner=1"
```

With this (using YOUR username):
```html
data-url="https://calendly.com/john-photographer/photography-session?hide_gdpr_banner=1"
```

#### Update Studio Rental Page

1. Open the file: `src/routes/studio-rental/+page.svelte`
2. Find line ~128 (search for "your-calendly-username")
3. Replace this:
```html
data-url="https://calendly.com/your-calendly-username/studio-rental?hide_gdpr_banner=1"
```

With this (using YOUR username):
```html
data-url="https://calendly.com/john-photographer/studio-rental?hide_gdpr_banner=1"
```

### 5. Test Your Integration

1. Save the files
2. If your dev server is running, the page will automatically reload
3. Navigate to `/book-session` and `/studio-rental` pages
4. You should see your Calendly calendar embedded on the page
5. Try booking a test appointment to verify everything works

## Advanced Configuration

### Custom Event Names

If you used different event names in Calendly (not `photography-session` or `studio-rental`), update the URLs accordingly:

```html
data-url="https://calendly.com/YOUR-USERNAME/YOUR-EVENT-NAME?hide_gdpr_banner=1"
```

### Additional URL Parameters

You can add more parameters to customize the booking experience:

```html
data-url="https://calendly.com/YOUR-USERNAME/EVENT-NAME?hide_gdpr_banner=1&primary_color=d4af37&background_color=ffffff"
```

Available parameters:
- `hide_gdpr_banner=1` - Hides the GDPR consent banner
- `primary_color=d4af37` - Changes the primary color (hex code without #)
- `background_color=ffffff` - Changes background color
- `text_color=333333` - Changes text color
- `hide_event_type_details=1` - Hides event details

### Email Notifications

Configure these in your Calendly dashboard under "Notifications":
- Email confirmations to clients
- Email notifications to you
- SMS reminders (paid plans)
- Calendar invites

### Payment Integration (Paid Plans)

If you upgrade to a paid Calendly plan, you can:
- Accept payments at booking (Stripe, PayPal)
- Require deposits for bookings
- Set different prices for different durations

## Troubleshooting

### Calendar Not Showing

**Problem**: You see "Loading booking calendar..." but nothing appears.

**Solutions**:
1. Check that you replaced `your-calendly-username` with your actual username
2. Verify your event names match (lowercase, with hyphens)
3. Make sure your event types are set to "Active" in Calendly
4. Check browser console for errors (F12)
5. Try clearing your browser cache

### Wrong Calendar Showing

**Problem**: Wrong event type displays or booking link doesn't work.

**Solutions**:
1. Double-check the event name in your Calendly URL matches the code
2. Verify the complete URL: `https://calendly.com/username/event-name`
3. Make sure event is not paused or deleted in Calendly

### Styling Issues

**Problem**: Calendar looks off or colors don't match.

**Solutions**:
1. Use the `primary_color` parameter to match your site's accent color
2. The calendar inherits some styles from the site - this is normal
3. Calendly's appearance can be customized in your Calendly settings

## Free vs Paid Plans

### Free Plan Includes:
- Unlimited events
- 1 calendar connection
- Unlimited bookings
- Basic integrations
- Email notifications

### Paid Plans Add:
- Multiple calendar connections
- Payment collection
- Custom branding
- SMS notifications
- Advanced integrations
- Team features

For most photography businesses, the free plan is sufficient to start!

## Support

- **Calendly Help**: [help.calendly.com](https://help.calendly.com)
- **Calendly Community**: [community.calendly.com](https://community.calendly.com)

## Security & Privacy

- Calendly is GDPR compliant
- Client data is securely stored
- You control what information is collected
- Integrate with your privacy policy

---

Once configured, your booking system is fully automated! Clients can book sessions and studio rentals 24/7, and everything syncs to your calendar automatically.
