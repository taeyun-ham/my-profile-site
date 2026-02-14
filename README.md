# Personal Profile Website

A modern, responsive single-page profile website built with HTML5, Tailwind CSS, and Vanilla JavaScript. Perfect for showcasing your portfolio, skills, and projects.

## Features

✨ **Modern Design**
- Clean, professional light design with blue/indigo color scheme
- Gradient accents and smooth animations
- Fully responsive (mobile, tablet, desktop)

🎯 **Complete Sections**
- Hero section with prominent greeting
- About me with stats
- Skills & Technologies (categorized: Frontend, Backend, Tools)
- Featured Projects portfolio (4 project templates)
- Contact section with email, GitHub, LinkedIn links
- Contact form with client-side validation

⚡ **Interactive Features**
- Smooth scroll navigation
- Mobile hamburger menu
- Intersection Observer animations (fade-in on scroll)
- Hover effects and transitions
- Form validation and submission feedback

📱 **Responsive**
- Mobile-first design approach
- Works on all screen sizes
- Tailwind CSS utility classes for consistency

## Quick Start

### 1. Open the Website

Simply open `index.html` in your web browser:

```bash
# Option 1: Direct open
open index.html

# Option 2: Use local server (recommended)
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### 2. Customize Your Information

Edit the following placeholders in `index.html`:

#### Navigation & Hero Section
- **Name**: Replace `"Your Name"` (appears in nav and hero)
- **Title**: Replace `"Full Stack Developer"` with your role
- **Tagline**: Update `"Crafting elegant solutions to complex problems..."`

```html
<!-- Line ~50: Navigation name -->
<a href="#home" class="text-2xl font-bold ...">Your Name</a>

<!-- Line ~160: Hero heading -->
<h1 class="text-5xl sm:text-6xl ...">Your Name</h1>

<!-- Line ~164: Job title -->
<p class="text-2xl sm:text-3xl ...">Full Stack Developer</p>

<!-- Line ~168: Tagline -->
<p class="text-xl text-gray-600 ...">Crafting elegant solutions...</p>
```

#### About Section
- **Bio**: Replace the two paragraphs with your background
- **Stats**: Update project count and years of experience

```html
<!-- Line ~250: About paragraph 1 -->
<p class="text-lg text-gray-700 ...">I'm a passionate full stack developer...</p>

<!-- Line ~254: About paragraph 2 -->
<p class="text-lg text-gray-700 ...">I love turning ideas into reality...</p>

<!-- Line ~262-267: Stats -->
<p class="text-3xl font-bold ...">50+</p>  <!-- Change project count -->
<p class="text-3xl font-bold ...">5+</p>   <!-- Change years of experience -->
```

#### Skills Section
The skills are organized into three categories:

**Frontend Skills** (line ~310)
**Backend Skills** (line ~358)
**Tools & DevOps** (line ~406)

Each skill card has:
- Icon/symbol
- Skill name
- Brief description

To modify:
```html
<div class="bg-white p-6 rounded-lg ...">
    <div class="w-12 h-12 bg-orange-100 ...">
        <span class="text-2xl ...">Symbol</span>  <!-- Change this -->
    </div>
    <h4 class="font-semibold ...">Skill Name</h4>  <!-- Change this -->
    <p class="text-gray-600 ...">Description</p>   <!-- Change this -->
</div>
```

#### Projects Section
Replace the 4 project cards (lines ~450-550) with your projects:

```html
<!-- Project Card Template -->
<div class="bg-white rounded-xl shadow-lg ...">
    <!-- Gradient background color -->
    <div class="bg-gradient-to-br from-blue-500 to-indigo-600 ...">
        <!-- SVG icon -->
    </div>

    <!-- Project info -->
    <div class="p-6 ...">
        <h3>Project Title</h3>
        <p>Project description...</p>

        <!-- Tech stack tags -->
        <span class="bg-blue-100 ...">React</span>
        <span class="bg-green-100 ...">Node.js</span>

        <!-- Links -->
        <a href="your-project-url">View Project</a>
        <a href="your-github-url">GitHub</a>
    </div>
</div>
```

#### Contact Section
Replace your contact information (lines ~570-610):

```html
<!-- Email -->
<a href="mailto:your.email@example.com">your.email@example.com</a>

<!-- GitHub -->
<a href="https://github.com/yourusername">@yourusername</a>

<!-- LinkedIn -->
<a href="https://linkedin.com/in/yourprofile">/in/yourprofile</a>
```

#### Footer
Update the copyright year and name (line ~670):

```html
<p>&copy; 2024 Your Name. All rights reserved.</p>
```

## Customization Guide

### Change Colors

The site uses Tailwind CSS utility classes. Common colors used:

- **Primary Blue**: `blue-600`, `blue-700`, `blue-100`
- **Secondary Indigo**: `indigo-600`, `indigo-100`
- **Accent Purple**: `purple-100`, `purple-600`
- **Accent Teal**: `teal-600`, `teal-100`

To change the primary color throughout:
1. Find `blue-600` and replace with your color (e.g., `purple-600`)
2. Find `blue-100` and replace with lighter version (e.g., `purple-100`)
3. Find `blue-700` and replace with darker version (e.g., `purple-700`)

Example color palettes:
- **Purple**: `purple-600`, `purple-700`, `purple-100`
- **Green**: `green-600`, `green-700`, `green-100`
- **Red**: `red-600`, `red-700`, `red-100`
- **Cyan**: `cyan-600`, `cyan-700`, `cyan-100`

### Change Fonts

Current fonts:
- **Body**: Inter (from Google Fonts)
- **Headings**: Poppins (from Google Fonts)

To use different fonts:
1. Find the Google Fonts link (line ~12)
2. Replace with your chosen fonts
3. Update the CSS in `<style>` tag (lines ~18-20)

### Add Your Logo

Replace the profile image placeholder in the hero section:

```html
<!-- Line ~155: Replace this circle with your image -->
<div class="w-32 h-32 mx-auto bg-gradient-to-br ...">
    <!-- Replace with your image -->
    <img src="path/to/your/image.jpg" alt="Profile" class="w-full h-full rounded-full object-cover">
</div>
```

### Modify Project Images

Replace project gradient backgrounds with actual images:

```html
<!-- From this: -->
<div class="bg-gradient-to-br from-blue-500 to-indigo-600 ...">
    <svg>...</svg>
</div>

<!-- To this: -->
<div class="bg-cover bg-center h-48" style="background-image: url('path/to/image.jpg');">
</div>
```

### Add More Projects

Duplicate one of the 4 project cards and:
1. Update the title, description, and tech tags
2. Change the gradient colors
3. Add your project links
4. Add or update the grid layout (currently `lg:grid-cols-3`)

To show 4 columns on larger screens:
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
```

## File Structure

```
my-profile-site/
├── index.html      # Complete website (single file)
└── README.md       # This documentation
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Dependencies

All dependencies are loaded via CDN:

- **Tailwind CSS v3**: Utility-first CSS framework
- **Google Fonts**: Inter & Poppins fonts
- **Vanilla JavaScript**: No external JS libraries needed

No build process or installation required!

## Customization Examples

### Example 1: Change Hero Background

```html
<!-- From: -->
<section id="home" class="... bg-gradient-to-br from-gray-50 to-white ...">

<!-- To: -->
<section id="home" class="... bg-gradient-to-br from-blue-50 to-indigo-50 ...">
```

### Example 2: Add Social Links to Footer

```html
<!-- Add more links in the footer flex section -->
<a href="https://twitter.com/yourprofile">Twitter</a>
<a href="https://instagram.com/yourprofile">Instagram</a>
```

### Example 3: Adjust Spacing

Change padding and margins using Tailwind classes:
- `py-20` → `py-16` (reduce vertical padding)
- `px-4` → `px-8` (increase horizontal padding)
- `gap-8` → `gap-6` (reduce gap between grid items)

## Testing Checklist

- [ ] All sections display correctly
- [ ] Navigation links scroll to correct sections
- [ ] Mobile menu opens/closes properly
- [ ] Hover effects work on buttons and cards
- [ ] Scroll animations trigger on page scroll
- [ ] Form accepts input and shows confirmation
- [ ] Responsive design works on mobile (375px)
- [ ] Responsive design works on tablet (768px)
- [ ] Responsive design works on desktop (1280px)
- [ ] All external links open in new tabs
- [ ] Page loads without console errors

## Troubleshooting

### Tailwind CSS not loading
- Check internet connection (loads from CDN)
- Try clearing browser cache
- Use a different browser

### Images not showing
- Ensure image paths are correct
- Use absolute paths or relative paths from project root
- Check image file format is supported (jpg, png, webp, etc.)

### Form not working
- The form shows an alert on submission (client-side only)
- To send emails, integrate with a backend service or email service like EmailJS

## Deployment

### Deploy to GitHub Pages

1. Create a GitHub repository named `username.github.io`
2. Push all files to the repository
3. Your site will be live at `https://username.github.io`

### Deploy to Other Platforms

- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your Git repository
- **Traditional Hosting**: Upload all files via FTP

## Performance Tips

- Minimize large images (compress before uploading)
- Use modern image formats (WebP)
- Enable gzip compression on your server
- Use a CDN for static assets

## License

Free to use and modify for personal and commercial projects.

## Support

For questions or issues:
1. Check the HTML comments for additional notes
2. Review Tailwind CSS documentation: https://tailwindcss.com
3. Check browser console for error messages

---

**Happy coding!** 🚀

Made with ❤️ using HTML5, Tailwind CSS, and Vanilla JavaScript
