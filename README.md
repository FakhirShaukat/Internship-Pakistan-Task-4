# EventSphere - Modern Event Discovery Platform

EventSphere is a responsive, modern website built with React and Tailwind CSS that allows users to discover and explore upcoming events. The platform features a beautiful glassmorphism design with smooth animations and a fully responsive layout.

## 🚀 Features

### Core Functionality
- **Homepage**: Hero section with search functionality and featured events
- **Event Discovery**: Browse and filter events by category, date, and price
- **Event Details**: Comprehensive event pages with RSVP functionality
- **Contact Form**: Interactive contact page with FAQ section
- **Responsive Design**: Optimized for mobile, tablet, and desktop

### Design Features
- **Modern UI/UX**: Glassmorphism and neumorphism design elements
- **Smooth Animations**: Fade-in, slide-up, and floating animations
- **Interactive Elements**: Hover effects and smooth transitions
- **Beautiful Typography**: Inter font family with gradient text effects
- **Custom Scrollbar**: Styled scrollbar for better visual appeal

### Technical Features
- **React Router**: Client-side routing for seamless navigation
- **Component Architecture**: Modular and reusable components
- **Responsive Grid**: CSS Grid and Flexbox for perfect layouts
- **Search & Filter**: Real-time event filtering and search
- **Form Handling**: Contact form and RSVP functionality

## 📋 Sample Events

The website includes 6 diverse sample events:

1. **TechFest 2025** - Technology conference in San Francisco
2. **Music Vibes Night** - Live concert at Madison Square Garden
3. **Art & Design Expo 2025** - Creative showcase in Los Angeles
4. **Food & Wine Festival** - Culinary experience in Napa Valley
5. **Startup Pitch Competition** - Entrepreneurship event in Silicon Valley
6. **Fitness & Wellness Retreat** - Health and wellness retreat at Lake Tahoe

## 🛠️ Technology Stack

- **Frontend**: React 18.2.0
- **Build Tool**: Vite 4.5.0
- **Styling**: Tailwind CSS 3.3.5
- **Routing**: React Router DOM 6.20.1
- **Icons**: Heroicons (SVG)
- **Fonts**: Google Fonts (Inter)

## 📦 Installation & Setup

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation Steps

1. **Clone or download the project**
   ```bash
   # If you have the project files, navigate to the directory
   cd EventWebsite
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to view the website

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 🎨 Design System

### Color Palette
- **Primary Gradient**: Purple to Blue (`#667eea` to `#764ba2`)
- **Glass Effect**: Semi-transparent white with backdrop blur
- **Text Colors**: White, gray variations for hierarchy
- **Accent Colors**: Category-specific colors for event types

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 300, 400, 500, 600, 700, 800
- **Gradient Text**: Applied to headings and brand elements

### Components
- **Glass Effect**: Semi-transparent backgrounds with blur
- **Neumorphism**: Subtle shadow effects for depth
- **Card Hover**: Transform and shadow animations
- **Button Styles**: Gradient backgrounds with hover effects

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🗂️ Project Structure

```
EventWebsite/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── EventCard.jsx
│   │   └── Footer.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Events.jsx
│   │   ├── EventDetail.jsx
│   │   └── Contact.jsx
│   ├── data/
│   │   └── events.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## 🎯 Key Components

### Navbar
- Responsive navigation with mobile menu
- Active state indicators
- Glass effect styling

### EventCard
- Event information display
- Category and price badges
- Hover animations
- Learn More button

### Home Page
- Hero section with search
- Featured events grid
- Statistics section
- Floating background elements

### Events Page
- Advanced filtering (search, category, sort)
- Responsive grid layout
- Empty state handling
- Category pills

### Event Detail Page
- Comprehensive event information
- RSVP modal with form
- Location section (map placeholder)
- Social sharing buttons

### Contact Page
- Contact form with validation
- Contact information display
- FAQ section
- Newsletter signup

## 🎨 Custom CSS Classes

### Glass Effects
- `.glass-effect`: Semi-transparent background with blur
- `.glass-effect-dark`: Darker glass variant

### Animations
- `.animate-fade-in`: Fade in animation
- `.animate-slide-up`: Slide up animation
- `.animate-float`: Floating animation

### Interactive Elements
- `.card-hover`: Hover transform and shadow
- `.gradient-text`: Gradient text effect

## 🚀 Deployment

The project can be deployed to any static hosting service:

1. **Build the project**: `npm run build`
2. **Upload the `dist` folder** to your hosting service
3. **Configure routing** for single-page application (SPA)

### Recommended Hosting Services
- Vercel
- Netlify
- GitHub Pages
- Firebase Hosting

## 🔧 Customization

### Adding New Events
Edit `src/data/events.js` to add or modify events:

```javascript
{
  id: 7,
  title: "Your Event Title",
  date: "2025-12-01",
  time: "10:00 AM - 06:00 PM",
  venue: "Your Venue",
  address: "Your Address",
  description: "Short description",
  fullDescription: "Full detailed description",
  image: "https://your-image-url.com",
  category: "Your Category",
  price: "$50",
  capacity: 500,
  organizer: "Your Organization",
  tags: ["tag1", "tag2", "tag3"]
}
```

### Styling Customization
- Modify `tailwind.config.js` for theme customization
- Update `src/index.css` for custom CSS classes
- Adjust color schemes in the config file

## 📄 License

This project is created for educational and portfolio purposes. Feel free to use and modify as needed.

## 🤝 Contributing

1. Fork the project
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📞 Support

For support or questions, please contact:
- Email: hello@eventsphere.com
- Phone: +1 (555) 123-4567

---

**EventSphere** - Discover Your Next Unforgettable Experience! 🎉

