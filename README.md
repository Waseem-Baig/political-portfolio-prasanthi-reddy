# Vemireddy Prashanthi Reddy - Official Website

This is the official website for Vemireddy Prashanthi Reddy, featuring information about initiatives, programs, and services for the people of Nellore constituency.

## Features

- **Multi-language Support**: Available in English and Telugu
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Interactive Forms**: Various registration and feedback forms
- **Photo Gallery**: Media and event coverage
- **Grievance System**: Multiple channels for citizen complaints and feedback

## Pages

- **Home** (`index.html`) - Main landing page
- **About** (`blog-single.html`) - Biography and achievements
- **Our Initiatives** (`outmotives.html`) - Key programs and policies
- **Media** (`photogallary.html`) - Photo gallery and events
- **Contact Us** (`citizen-feedback.html`) - Contact information and feedback
- **Grievances** (`grievances.html`) - General grievance submission
- **Privacy Policy** (`privacy-policy.html`) - Privacy and data protection

### Join/Registration Pages

- **Yuva Shakthi Member** (`yuva-shakthi.html`) - Youth force membership
- **Volunteer Registration** (`volunteer.html`) - Join as a volunteer
- **Schemes & Eligibility** (`scheme-eligibility.html`) - Government schemes information
- **Mahila Shakti Grievance** (`mahila-shakti-grievance.html`) - Women empowerment grievances
- **Social Media Warriors** (`social-media-grievance.html`) - Social media team registration

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Bootstrap, Custom CSS with CSS Variables
- **Database**: Supabase (PostgreSQL)
- **Languages**: Multi-language support with JavaScript translations
- **Icons**: Font Awesome, IcoFont
- **Components**: Owl Carousel, Magnific Popup, Nice Select

## Project Structure

```
├── index.html                     # Main homepage
├── *.html                        # Various page templates
├── css/                          # Stylesheets
│   ├── bootstrap.min.css
│   ├── style.css
│   └── responsive.css
├── js/                           # JavaScript files
│   ├── translations.js           # Multi-language support
│   ├── supabaseClient.js        # Database connection
│   └── *.js                     # Page-specific scripts
├── img/                          # Images and media
├── fonts/                        # Font files
├── backend/supabase/            # Backend configuration
└── form/                        # Form-related assets
```

## Setup Instructions

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd VemireddyPrasanthiReddy
   ```

2. **Environment Setup**

   - Copy `.env.example` to `.env`
   - Update Supabase credentials in `.env`

3. **Local Development**

   - Open `index.html` in a web browser
   - For full functionality, serve via a local web server:

     ```bash
     # Using Python
     python -m http.server 8000

     # Using Node.js
     npx serve .

     # Using PHP
     php -S localhost:8000
     ```

4. **Database Setup**
   - Configure Supabase project
   - Set up required tables for forms and data collection
   - Update connection strings in environment variables

## Features Details

### Multi-language Support

- Automatic language detection
- Session-based language preference
- Comprehensive Telugu translations
- Language popup for first-time visitors

### Mobile Responsiveness

- Mobile-first design approach
- Responsive navigation with hamburger menu
- Touch-friendly interfaces
- Optimized for various screen sizes

### Form Integration

- Supabase backend integration
- Real-time form validation
- Multi-step form processes
- File upload capabilities

### SEO Optimization

- Meta tags for social media sharing
- Structured data markup
- Optimized images and assets
- Fast loading times

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images and assets
- Minified CSS and JavaScript
- Lazy loading for images
- Efficient caching strategies

## Security

- Environment variables for sensitive data
- Input validation and sanitization
- HTTPS enforcement
- Privacy policy compliance

## Contact

For technical issues or questions:

- Website: [Official Website]
- Email: [Contact Email]
- Social Media: Facebook, Instagram, Twitter

## License

© 2024 Vemireddy Prashanthi Reddy. All rights reserved.

---

**Note**: This website is designed to serve the people of Nellore constituency and facilitate better communication between the representative and citizens.
