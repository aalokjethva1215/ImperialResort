# ImperialResort Hotel Website

A modern, responsive hotel website with both client-facing pages and admin management system.

## Project Structure

```
new-hotel-website/
├── index.html                 # Homepage
├── css/
│   └── style.css             # Main stylesheet
├── js/                       # JavaScript files (future use)
├── img/                      # Images (future use)
├── client/                   # Client-facing pages
│   ├── rooms.html           # Room listings
│   ├── booking.html         # Booking form (Form 1)
│   ├── gallery.html         # Photo gallery
│   ├── about.html           # About us page
│   └── contact.html         # Contact form (Form 2)
├── admin/                    # Admin management system
│   ├── login.html           # Admin login (Form 3)
│   ├── dashboard.html       # Admin dashboard
│   ├── bookings.html        # Booking management
│   ├── rooms.html           # Room management
│   └── guests.html          # Guest management
└── README.md                # This file
```

## Features

### Client Side (5 pages)
1. **Homepage** (`index.html`)
   - Hero section with hotel branding
   - Feature highlights
   - Quick booking form
   - Modern responsive design

2. **Rooms** (`client/rooms.html`)
   - 6 different room types with pricing
   - High-quality images from Unsplash
   - Room amenities and features
   - Direct booking links

3. **Gallery** (`client/gallery.html`)
   - Filterable photo gallery
   - Categories: Rooms, Dining, Amenities, Exterior
   - Image lightbox functionality
   - Virtual tour section

4. **About Us** (`client/about.html`)
   - Hotel story and history
   - Mission, vision, and values
   - Leadership team profiles
   - Awards and sustainability initiatives

5. **Contact** (`client/contact.html`)
   - Contact information and hours
   - Contact form with validation
   - FAQ section
   - Map placeholder

### Admin Side (4 pages)
1. **Login** (`admin/login.html`)
   - Secure login form
   - Demo credentials provided
   - Password visibility toggle
   - Session management

2. **Dashboard** (`admin/dashboard.html`)
   - Key performance metrics
   - Recent bookings overview
   - Quick actions panel
   - Real-time alerts

3. **Booking Management** (`admin/bookings.html`)
   - Complete booking overview
   - Advanced filtering options
   - Status management
   - Booking statistics

4. **Room Management** (`admin/rooms.html`)
   - Visual room status grid
   - Floor-by-floor overview
   - Maintenance scheduling
   - Room details table

5. **Guest Management** (`admin/guests.html`)
   - Guest database
   - VIP member tracking
   - Search and filter functionality
   - Guest profile management

## Forms Included

### Form 1: Booking Form (`client/booking.html`)
- Guest information collection
- Stay details (dates, room type, guests)
- Additional services selection
- Special requests
- Real-time price calculation
- Form validation

### Form 2: Contact Form (`client/contact.html`)
- Contact information
- Subject categorization
- Message textarea
- Preferred contact method
- Newsletter subscription option
- Form validation

### Form 3: Admin Login (`admin/login.html`)
- Username/password authentication
- Remember me option
- Password visibility toggle
- Demo credentials: admin/admin123

## Design Features

- **Consistent Theme**: Modern hotel aesthetic with elegant color scheme
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Professional Typography**: Clean, readable fonts
- **Color Scheme**: 
  - Primary: #e74c3c (Red)
  - Secondary: #2c3e50 (Dark Blue)
  - Admin: #8e44ad (Purple)
- **Icons**: Font Awesome for consistent iconography
- **Images**: High-quality stock photos from Unsplash

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Grid and Flexbox
- **JavaScript**: Interactive functionality
- **Font Awesome**: Icon library
- **Unsplash**: Stock photography

## Demo Credentials

### Admin Access
- **Username**: admin
- **Password**: admin123

## Getting Started

1. Open `index.html` in a web browser to view the client site
2. Navigate to `admin/login.html` for admin access
3. Use the demo credentials to explore admin features

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Future Enhancements

- Backend integration for form processing
- Database connectivity
- Payment gateway integration
- Real-time booking system
- Email notifications
- Advanced reporting features

## License

This project is created for demonstration purposes. The hotel website has been rebranded from LuxuryStay to ImperialResort with an improved gallery design featuring modern filter buttons.
