# Christina — creative portfolio

## Development
Use Node.js 20 or newer. Run:
```
npm ci
npm run dev
```
Use npm run build to create the dist folder and npm run preview to preview the production build. The supplied GitHub Pages workflow supports static hosting, with relative assets and hash routes.

## Site structure
An original React portfolio inspired by the dark charcoal and electric-yellow PortfolioX reference. It includes Home, About, Services, a filterable six-project Portfolio, individual project details with a screenshot viewer, a Contact page, FAQ, animated elements and responsive navigation. Blog, pricing and team sections are excluded.

The collaboration section describes service commitments. If you acquire approved client testimonials, you can add them separately. Project descriptions are observations of the referenced storefronts. Verify permission and authorship before presenting these projects as client work.

Five website screenshots were captured live from the listed sites. CHIMI blocked the browser session with a challenge page, so its screenshot is taken from the public Centra article at https://centra.com/news/best-fashion-checkouts-ux and credited on the detail page.

## Contact configuration
Copy .env.example to .env.local and fill in the public VITE_WEB3FORMS_KEY and VITE_CONTACT_EMAIL. For GitHub Pages set the two matching repository variables. Without the key, the form validates and reports that submission is unavailable. Never put private tokens in client code. Run a test submission after configuration and verify the destination inbox.

## Editorial photography
Images are local Unsplash stock photographs used to illustrate design and development work. No portrait is presented as Christina's actual photo.
- https://images.unsplash.com/photo-1541462608143-67571c6738dd
- https://images.unsplash.com/photo-1516321318423-f06f85e504b3
- https://images.unsplash.com/photo-1531403009284-440f080d1e12
- https://images.unsplash.com/photo-1547658719-da2b51169166
- https://images.unsplash.com/photo-1522542550221-31fd19575a2d
- https://images.unsplash.com/photo-1551288049-bebda4e38f71
- https://images.unsplash.com/photo-1559028012-481c04fa702d

Manrope and DM Sans are provided under SIL Open Font License. License files are included in src/fonts/licenses.
