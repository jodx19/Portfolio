# Portfolio

Personal portfolio website of Mahmoud Mostafa (Safi), a full-stack .NET and Angular developer. Built with React, Vite, Tailwind CSS, Framer Motion and a Three.js particle background. The site has English and Arabic (RTL) versions.

**Live site:** https://mahmoud-mostafa-portfolio.vercel.app/

## What the site contains

- A hero section with an interactive 3D particle field.
- Featured projects with filtering by category: SafiStore, ErrorMonitor, MediQueue and others.
- A skills section, an experience and education timeline, and a certifications section.
- A contact section.
- Language switching between English and Arabic with automatic layout direction (LTR/RTL).
- A downloadable CV (PDF).

## Tech stack

| Area | Technologies |
| --- | --- |
| Framework | React 18, Vite, React Router |
| Styling | Tailwind CSS, PostCSS |
| 3D and motion | Three.js, @react-three/fiber, @react-three/drei, Framer Motion |
| Localization | i18next, react-i18next, i18next-browser-languagedetector |
| UI | Lucide React, Sonner (toasts) |
| Contact form | EmailJS (`@emailjs/browser`) |
| Quality | Vitest, Testing Library, ESLint, Prettier, Husky |
| Deployment | Vercel (`vercel.json`), Netlify config (`netlify.toml`) |

## Project structure

```
src/
  components/   shared UI components
  sections/     page sections (hero, projects, skills, ...)
  constants/    content and data
  context/      React context
  hooks/        custom hooks
  i18n/         English and Arabic translations
  motion/       animation helpers
  App.jsx, main.jsx, index.css
public/         static assets and images
```

## Run locally

Requires Node.js and npm.

```bash
git clone https://github.com/jodx19/Portfolio.git
cd Portfolio
npm install
npm run dev
```

Other scripts:

| Command | What it does |
| --- | --- |
| `npm run build` | Production build with Vite |
| `npm run preview` | Serve the production build locally |
| `npm test` | Run tests with Vitest |
| `npm run lint` | Lint `src` with ESLint |
| `npm run format` | Format `src` with Prettier |

## Contact

- GitHub: [@jodx19](https://github.com/jodx19)
- LinkedIn: [Mahmoud Mostafa](https://www.linkedin.com/in/mahmoud-mostafa-824169244)
