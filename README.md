# Test Drive Marketplace - Mobile App Wireframes

A complete set of mobile-first HTML wireframes for a test drive marketplace MVP where people can list their cars and test drivers can book test drives.

## 🚀 Quick Start

1. Open `index.html` in your web browser to access the navigation hub
2. Click on any screen to explore the user flow
3. All pages are interconnected and can be navigated without any backend

## 📱 Screen Overview

### 1. Authentication Flow

- **splash.html** - Welcome screen with app logo and tagline
- **login.html** - Login with email/phone, social auth options
- **signup.html** - Registration with buyer/owner role selection

### 2. Buyer Journey

- **home.html** - Browse and search available cars
- **car-details.html** - Detailed car information with specs and owner contact
- **booking.html** - Book a test drive with date/time selection
- **booking-confirmation.html** - Booking success confirmation
- **my-bookings.html** - View upcoming and past bookings

### 3. Owner Journey

- **my-cars.html** - Manage listed cars with statistics
- **add-car.html** - Add new car listing with photos and details
- **booking-requests.html** - Manage pending, approved, and past booking requests

### 4. Profile & Settings

- **profile.html** - User profile with stats and navigation menu
- **settings.html** - App settings, notifications, privacy, and preferences

### 5. Empty & Error States

- **empty-search.html** - No search results found
- **empty-bookings.html** - No bookings yet
- **empty-cars.html** - No cars listed
- **error-network.html** - Network connection error
- **loading.html** - Loading state with skeleton placeholders

## 🎨 Design Features

### Mobile-First Design

- Optimized for mobile screens (max-width: 428px)
- Responsive layout that works on all devices
- Touch-friendly buttons and interactive elements

### UI Components

- Bottom navigation bar for easy access to main sections
- Tab navigation for categorized content
- Card-based layouts for content display
- Form elements with proper validation states
- Status badges for booking states
- Empty states with helpful call-to-actions
- Error states with troubleshooting tips
- Loading states with skeleton screens

### Visual Design

- Clean, modern interface
- Consistent color scheme (primary blue, success green, danger red)
- Emoji icons as image placeholders
- Proper spacing and typography
- Smooth transitions and hover effects
- Professional shadows and rounded corners

## 🔧 Technical Details

### Files Structure

```
wireframe/
├── index.html                  # Navigation hub
├── styles.css                  # Shared stylesheet
├── splash.html                 # Authentication
├── login.html
├── signup.html
├── home.html                   # Buyer journey
├── car-details.html
├── booking.html
├── booking-confirmation.html
├── my-bookings.html
├── my-cars.html                # Owner journey
├── add-car.html
├── booking-requests.html
├── profile.html                # Profile & Settings
├── settings.html
├── empty-search.html           # Empty/Error states
├── empty-bookings.html
├── empty-cars.html
├── error-network.html
└── loading.html
```

### Key CSS Features

- CSS variables for consistent theming
- Flexbox and Grid layouts
- Mobile-first media queries
- Animation keyframes for loading states
- Reusable component classes

### Navigation Flow

```
Splash → Login/Signup → Home (Buyer) or Add Car (Owner)
                         ↓
                    Bottom Nav:
                    - Home (Browse Cars)
                    - Bookings
                    - My Cars
                    - Profile
```

## 💡 Features Implemented

### For Test Drivers (Buyers)

✓ Browse and search cars by brand, model  
✓ Filter cars by specifications  
✓ View detailed car information  
✓ Contact car owners via WhatsApp  
✓ Book test drives with date/time selection  
✓ Track booking status (pending, approved, completed)  
✓ View booking history  
✓ Rate and review completed test drives

### For Car Owners

✓ List multiple cars with photos and details  
✓ Set pricing per hour  
✓ Define availability schedule  
✓ Receive booking requests  
✓ Approve or decline bookings  
✓ Contact customers  
✓ View earnings and statistics  
✓ Manage active/inactive listings

### General Features

✓ User profile management  
✓ Notification settings  
✓ Privacy and security settings  
✓ Help and support  
✓ Multi-language support (placeholder)  
✓ Dark mode toggle (placeholder)

## 🎯 Use Cases

This wireframe set is perfect for:

- **Product demos** - Showcase the concept to stakeholders
- **User testing** - Validate user flows and interactions
- **Developer handoff** - Provide visual reference for development
- **Investor presentations** - Demonstrate the MVP concept
- **Design iterations** - Quickly modify and test new ideas

## 📝 Notes

- No backend or database required - all interactions are simulated with page navigation
- Images are represented with emoji placeholders for easy identification
- Forms don't perform actual validation (wireframe purpose)
- All prices shown in USD for demonstration
- Example data is used throughout for realistic preview

## 🚀 Future Enhancements

Potential features for post-MVP:

- Real-time chat between owners and buyers
- Calendar integration for availability
- Payment gateway integration
- GPS navigation to car location
- Insurance verification
- Photo verification for cars
- Video test drive option
- Reviews and rating system with photos
- Referral program
- Push notifications
- Analytics dashboard for owners

## 🛠️ Customization

To customize the wireframes:

1. **Colors** - Edit CSS variables in `styles.css`:

   ```css
   :root {
     --primary-color: #2563eb;
     --secondary-color: #10b981;
     --danger-color: #ef4444;
   }
   ```

2. **Layout** - Modify the max-width for different screen sizes:

   ```css
   body {
     max-width: 428px; /* Change this value */
   }
   ```

3. **Content** - Update HTML content in individual pages

## 📄 License

This wireframe set is created for demonstration purposes.

---

**Created with ❤️ for Test Drive Marketplace MVP**
