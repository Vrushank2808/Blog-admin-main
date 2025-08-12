# Blog Admin Panel

A modern, custom-built blog administration system with clean, responsive design and smooth interactions.

## Features

- **Custom CSS Framework**: Built from scratch with modern design principles
- **Vanilla JavaScript**: No external JavaScript libraries, everything is custom
- **Iconify Integration**: Beautiful icons using the Iconify system
- **Responsive Design**: Mobile-first approach with smooth animations
- **Admin Management**: Complete CRUD operations for admins, categories, and blogs
- **User Panel**: Public-facing blog display with modern styling

## Tech Stack

- **Backend**: Node.js, Express.js, MongoDB, Mongoose
- **Frontend**: Custom CSS, Vanilla JavaScript, EJS templating
- **Icons**: Iconify (Material Design Icons)
- **Authentication**: Passport.js with local strategies

## Custom CSS Framework

The application uses a completely custom CSS framework with:

- **CSS Variables**: Consistent color palette, spacing, and typography
- **Component System**: Cards, buttons, forms, tables, and navigation
- **Utility Classes**: Grid system, spacing, colors, and typography
- **Responsive Design**: Mobile-first with breakpoints at 480px, 768px, and 1024px
- **Smooth Animations**: CSS transitions and keyframe animations
- **Accessibility**: Focus-visible outlines and reduced motion support

### Key Components

- `.app-shell`: Main application layout
- `.app-sidenav`: Sidebar navigation
- `.app-main`: Main content area
- `.card`: Content containers with hover effects
- `.btn`: Button system with multiple variants
- `.form-control`: Form inputs with focus states
- `.table`: Data tables with hover effects

## Custom JavaScript

The application includes a comprehensive JavaScript framework:

- **Utility Functions**: DOM selection, smooth scrolling, debounce/throttle
- **Toast System**: Notification system for user feedback
- **Modal System**: Popup dialogs with backdrop
- **Dropdown System**: Collapsible navigation menus
- **Form Validation**: Client-side form validation
- **Search Functionality**: Real-time table filtering
- **Lazy Loading**: Image lazy loading with Intersection Observer
- **Scroll Animations**: Animate elements on scroll
- **Theme Switcher**: Light/dark mode toggle

## Icon System

Icons are powered by Iconify with Material Design Icons:

- **Navigation Icons**: Dashboard, admin, blog, category
- **Action Icons**: Add, edit, delete, view, search
- **Status Icons**: Success, warning, error, info
- **UI Icons**: Menu, close, arrows, settings

## File Structure

```
public/assets/
├── css/
│   └── app.css          # Main custom CSS file
├── js/
│   ├── app.js           # Main JavaScript framework
│   └── icons.js         # Icon utility system
└── img/                 # Image assets

views/
├── header.ejs           # Admin panel header
├── footer.ejs           # Admin panel footer
├── dashboard.ejs        # Admin dashboard
└── admin/               # Admin management views
    ├── add-admin.ejs
    ├── update-admin.ejs
    └── view-admin.ejs
```

## Getting Started

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Set up Database**:
   - Ensure MongoDB is running
   - The app will auto-connect to `mongodb://127.0.0.1/blog-admin-db`

3. **Seed Admin User**:
   ```bash
   node seed-admin.js
   ```
   Default credentials: `admin@blog.local` / `Admin@12345`

4. **Start the Application**:
   ```bash
   npm start
   ```

5. **Access the Application**:
   - User Panel: `http://localhost:8000/` (default landing page)
   - Admin Panel: `http://localhost:8000/admin/login`

## Customization

### Colors
Modify CSS variables in `public/assets/css/app.css`:
```css
:root {
  --primary: #6366f1;
  --secondary: #64748b;
  --success: #10b981;
  --warning: #f59e0b;
  --danger: #ef4444;
}
```

### Icons
Add new icons in `public/assets/js/icons.js`:
```javascript
const ICONS = {
  newIcon: 'mdi:new-icon-name',
  // ... existing icons
};
```

### Animations
Customize animations in the CSS file:
```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
```

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance Features

- **CSS Variables**: Efficient theming and customization
- **Vanilla JavaScript**: No external library overhead
- **Lazy Loading**: Images load only when needed
- **Smooth Animations**: Hardware-accelerated CSS transitions
- **Responsive Images**: Optimized for different screen sizes

## Accessibility

- **Focus Management**: Clear focus indicators
- **Keyboard Navigation**: Full keyboard support
- **Screen Reader Support**: Semantic HTML structure
- **Reduced Motion**: Respects user preferences
- **High Contrast**: Good color contrast ratios

## License

This project is open source and available under the MIT License.
