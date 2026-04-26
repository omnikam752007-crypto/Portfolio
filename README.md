# Professional Portfolio Website

A modern, minimal, and elegant portfolio website built with pure HTML and CSS. Clean design with responsive layout, smooth animations, and professional aesthetics.

## 📁 Project Structure

```
portfolio/
├── index.html          # Home page with hero section
├── about.html          # About me page with skills and experience
├── projects.html       # Projects showcase page
├── contact.html        # Contact form and information page
├── styles.css          # Main stylesheet with all styling
└── README.md           # This file
```

## 🎨 Design Features

### Color Palette
- **Primary Dark**: `#1a1a1a` (charcoal)
- **Accent Color**: `#8b7355` (warm brown)
- **Light Background**: `#f5f5f5` (off-white)
- **Text Secondary**: `#666666` (gray)

### Key Features
✅ Responsive design (mobile, tablet, desktop)
✅ Fixed navigation bar with active page indicator
✅ Smooth hover effects and transitions
✅ Project cards with elegant animations
✅ Contact form UI (no backend required)
✅ Footer with social links
✅ CSS Grid and Flexbox layouts
✅ Professional typography
✅ Subtle shadows and borders
✅ Mobile hamburger menu
✅ Smooth scroll behavior

## 📱 Pages Included

### Home (index.html)
- Hero section with introduction
- Featured projects preview (3 projects)
- Quick stats section
- Call-to-action section

### About (about.html)
- Personal story and background
- Education, experience, and awards
- Skills grid (Design, Frontend, Backend, Other)
- Career timeline
- Philosophy and approach cards

### Projects (projects.html)
- Filter buttons (optional styling)
- 8 project cards with:
  - Project image placeholder
  - Category tag
  - Title and description
  - Technology tags
  - View case study link
- Project impact statistics
- Client testimonial
- Call-to-action section

### Contact (contact.html)
- Contact form with fields:
  - Full Name
  - Email Address
  - Phone Number
  - Subject
  - Project Type
  - Message
- Contact information (address, email, phone, availability)
- Social media links
- Alternative contact methods
- FAQ section

## 🎯 How to Customize

### 1. **Update Personal Information**

In all HTML files, replace:
- Name: Om Hemant Nikam ✓
- Email: omnikam752007@gmail.com ✓
- Phone: +91 82088 47837 ✓
- Address: Pune, Maharashtra ✓
- Experience: 2+ years ✓
- Availability: 9 AM - 5 PM IST ✓

### 2. **Update Project Information**

Edit the project cards in `projects.html`:
```html
<div class="project-title">Your Project Name</div>
<p class="project-description">Your project description</p>
<span class="tag">Your Technology</span>
```

### 3. **Add Project Images**

Replace the emoji placeholders in project cards with actual images:
```html
<!-- Change from: -->
<div class="project-image">📱</div>

<!-- To: -->
<div class="project-image" style="background-image: url('your-image.jpg'); background-size: cover; background-position: center;"></div>
```

### 4. **Customize Colors**

In `styles.css`, update the CSS variables:
```css
:root {
  --primary-dark: #1a1a1a;        /* Change primary dark color */
  --accent-color: #8b7355;        /* Change accent color */
  --light-bg: #f5f5f5;            /* Change light background */
  --text-primary: #1a1a1a;        /* Change primary text color */
}
```

### 5. **Add Links**

Update navigation and project links:
```html
<a href="your-project-url" class="project-link">View Project</a>
```

### 6. **Social Media Links**

Update social icons in footer (all pages):
```html
<div class="social-icon">f</div>  <!-- Update text or replace with icons -->
```

## 🚀 Getting Started

1. **Open in Browser**: Simply open `index.html` in your web browser
2. **Local Server** (Optional): For better performance, serve locally:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx http-server
   ```
3. **Navigate**: Click navigation links to explore all pages
4. **Test Responsiveness**: Resize browser or use developer tools to test mobile layout

## 📝 Contact Form

The contact form is a **UI-only implementation**. It includes:
- Form validation (required fields)
- Focus states on inputs
- Success message on submission
- Auto-reset functionality

To make it functional, connect to a backend service like:
- Formspree
- EmailJS
- Backend API endpoint

## 🎭 Interactive Features

### Navbar
- Fixed positioning with blur effect on scroll
- Active page indicator
- Hamburger menu on mobile (< 768px)
- Smooth transitions

### Hover Effects
- Button transforms and shadows
- Project cards lift on hover
- Links underline animation
- Social icons color change

### Form Inputs
- Focus states with accent color highlight
- Smooth border color transitions
- Textarea auto-resize support

### Mobile Menu
- Responsive hamburger toggle
- Click to close functionality
- Smooth height animation

## 📐 Responsive Breakpoints

- **Desktop**: Full layout
- **Tablet** (< 768px): Adjusted spacing, adjusted font sizes
- **Mobile** (< 480px): Single column layouts, hamburger menu

## 🔧 Customization Tips

### Add More Project Cards
Copy the project card template in `projects.html` and customize:
```html
<div class="project-card">
  <div class="project-image">🎨</div>
  <div class="project-content">
    <div class="project-category">Category</div>
    <div class="project-title">Project Title</div>
    <p class="project-description">Description</p>
    <div class="project-tags">
      <span class="tag">Tag1</span>
      <span class="tag">Tag2</span>
    </div>
    <a href="#" class="project-link">View Project</a>
  </div>
</div>
```

### Add More Skills
In `about.html`, add new skill items:
```html
<div class="skill-item">
  <div class="skill-category">Your Category</div>
  <div class="skill-list">
    <span class="skill-badge">Skill 1</span>
    <span class="skill-badge">Skill 2</span>
  </div>
</div>
```

### Modify Typography
Change font sizes in `styles.css` CSS variables or individual selectors:
```css
h1 { font-size: 3.5rem; }
h2 { font-size: 2.5rem; }
p { font-size: 1rem; }
```

## ✨ Features Included

- ✅ Clean, semantic HTML5
- ✅ Modern CSS3 with CSS Grid and Flexbox
- ✅ Smooth animations and transitions
- ✅ Mobile-first responsive design
- ✅ Accessible form elements
- ✅ Professional color scheme
- ✅ Consistent spacing and alignment
- ✅ Well-organized and commented code
- ✅ No external dependencies (pure HTML & CSS)
- ✅ Fast loading and performance optimized
- ✅ SEO-friendly structure
- ✅ Cross-browser compatible

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📄 License

Free to use and modify for personal and commercial projects.

## 💡 Tips for Best Results

1. **Keep it Updated**: Regularly update projects and skills sections
2. **Add Real Images**: Replace placeholder emojis with actual project screenshots
3. **Connect Backend**: Link contact form to email service
4. **Add Analytics**: Track visitor engagement
5. **SEO Optimization**: Update meta descriptions for each page
6. **Social Integration**: Link all social media profiles
7. **Download Resume**: Add actual resume PDF link

## 🎓 Learning Resources

- CSS Grid: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
- Flexbox: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout
- Responsive Design: https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design
- HTML Best Practices: https://developer.mozilla.org/en-US/docs/Learn/HTML

---

**Enjoy your new portfolio website!** 🚀

For questions or improvements, feel free to explore and modify the code.
