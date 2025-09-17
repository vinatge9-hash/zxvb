# PawCare Co. - Dog Care Website (Phase 2: Build)

This repository contains a three-page, Tailwind CSS-based website for PawCare Co., a dog care service offering grooming, boarding, and day care in Nadargul, Telangana, India. The files were generated as part of Phase 2 (website generation) per the provided requirements.

Directory structure:
- index.html          (Homepage with hero, services preview, testimonials, and footer)
- about.html          (About page with team section)
- contact.html        (Contact page with form and map placeholder)
- README.md           (This file)

Key design notes:
- Tailwind CSS is loaded via CDN for all styling. No external CSS files are used.
- Semantic HTML5 elements are used (header, nav, main, section, article, footer).
- There is a single h1 per page.
- Image placeholders follow the required format: src="https://images.unsplash.com/photo-1525451031984-340d39c36aa8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3ODkyNDZ8MHwxfHNlYXJjaHw0fHxkZXNjcmlwdGlvbnxlbnwwfDB8fHwxNzU4MTM1NjMwfDA&ixlib=rb-4.1.0&q=80&w=1080".
- The site includes a responsive navigation with a mobile hamburger menu.
- Hero is full-viewport height with a background image and overlay for readability.
- A testimonials section follows the hero with a 3-column grid on desktop.
- All interactive elements include Tailwind transition utilities (transition-all duration-300 ease-in-out).
- A small IntersectionObserver script provides scroll-triggered reveal animations for sections below the hero.
- The current context (date/time/location) is taken into account for copy and footer details. The copyright year is 2025, and Nadargul, Telangana, India is used as the placeholder location.

How to run:
- Open the HTML files directly in a browser. No server is required for static demonstration.
- Tailwind classes rely on the CDN; no build step is necessary for these static pages.

Notes for future customization:
- Update content in index.html, about.html, and contact.html to reflect additional services or branding.
- Swap image placeholders with real images using the same placeholder format for consistency.
- If you add more pages, follow the same semantic structure and ensure the navigation remains accessible.
