# Cenderasari Engineering Website

The marketing website for Cenderasari Engineering, a fire protection systems and safety contractor based in Johor, Malaysia.

## Technology

- A single static HTML page (`public/index.html`) with images embedded inline
- Tailwind CSS, Lucide icons and Google Fonts loaded from public CDNs
- Interactive sections (services selector, facility readiness check, B2B inquiry form) run entirely in the browser; inquiries are handed off to WhatsApp

## Running locally

No build step is needed. Open `public/index.html` in a browser, or serve the folder:

```bash
npx serve public
```

## Deployment

Hosted on Netlify. `netlify.toml` publishes the `public` directory as-is.
