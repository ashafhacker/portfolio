# DevPortfolio Builder — Complete Source Files

Each file is shown separately below. Create the same folder structure in your project.

## `metadata.json`

```json
{
  "name": "Liam Mercer — Full-Stack Developer Portfolio",
  "description": "Personal portfolio of Liam Mercer, a full-stack web developer building modern, scalable, and high-performance digital experiences.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}
```

---

## `.env.example`

```bash
# GEMINI_API_KEY: Required for Gemini AI API calls.
# AI Studio automatically injects this at runtime from user secrets.
# Users configure this via the Secrets panel in the AI Studio UI.
GEMINI_API_KEY="MY_GEMINI_API_KEY"

# APP_URL: The URL where this applet is hosted.
# AI Studio automatically injects this at runtime with the Cloud Run service URL.
# Used for self-referential links, OAuth callbacks, and API endpoints.
APP_URL="MY_APP_URL"
```

---

## `.gitignore`

```text
node_modules/
build/
dist/
coverage/
.DS_Store
*.log
.env*
!.env.example
```

---

## `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}
```

---

## `src/main.tsx`

```tsx
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(<App />);
```

---

## `src/index.css`

```css
@import "tailwindcss";

@theme {
  --font-sans: "Manrope", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;

  --color-bg-main: #050816;
  --color-bg-secondary: #080d20;
  --color-bg-card: #0d1429;
  --color-bg-elevated: #111a32;
  --color-accent: #7657f5;
  --color-accent-secondary: #9a78ff;
  --color-text-primary: #f8faff;
  --color-text-secondary: #a4adc2;
  --color-text-muted: #78839c;
  --color-success: #55d68b;
}

@layer base {
  html {
    background-color: #050816;
    color: #f8faff;
    font-family: var(--font-sans);
    scroll-behavior: smooth;
    overflow-x: clip;
  }

  body {
    background-color: #050816;
    color: #f8faff;
    overflow-x: clip;
    font-feature-settings: "cv02", "cv03", "cv04", "cv11";
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  h1,
  h2,
  h3,
  h4 {
    text-wrap: balance;
  }
}

/* Subtle decorative dot grid */
.bg-dot-grid {
  background-image: radial-gradient(rgba(148, 163, 184, 0.14) 1px, transparent 1px);
  background-size: 24px 24px;
}

/* Primary accent gradient utility */
.text-accent-gradient {
  background-image: linear-gradient(115deg, #7f5fff 0%, #9b68ff 52%, #c4adff 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.bg-accent-gradient {
  background-image: linear-gradient(135deg, #6945f5 0%, #9b68ff 100%);
}

/* Border helper matching palette spec */
.border-subtle {
  border-color: rgba(148, 163, 184, 0.16);
}

/* Compositor-only hero entrance & gentle ambient float */
@keyframes heroFadeUp {
  from {
    opacity: 0;
    transform: translate3d(0, 18px, 0);
  }
  to {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes gentleFloat {
  0%,
  100% {
    transform: translate3d(0, 0, 0);
  }
  50% {
    transform: translate3d(0, -8px, 0);
  }
}

.animate-hero-fade {
  animation: heroFadeUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.animate-hero-fade-delay-1 {
  animation: heroFadeUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) 0.1s both;
}

.animate-hero-fade-delay-2 {
  animation: heroFadeUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) 0.2s both;
}

.animate-hero-fade-delay-3 {
  animation: heroFadeUp 0.7s cubic-bezier(0.16, 1, 0.3, 1) 0.3s both;
}

.animate-float-subtle {
  animation: gentleFloat 6.5s ease-in-out infinite;
}

/* Section scroll reveal */
.reveal-section {
  opacity: 0;
  transform: translate3d(0, 22px, 0);
  transition: opacity 0.65s cubic-bezier(0.16, 1, 0.3, 1),
    transform 0.65s cubic-bezier(0.16, 1, 0.3, 1);
}

.reveal-section.is-visible {
  opacity: 1;
  transform: translate3d(0, 0, 0);
}

/* Skill progress bar compositor animation */
.skill-bar-fill {
  transform-origin: left center;
  transform: scaleX(0);
  transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1);
}

.skill-bar-fill.is-visible {
  transform: scaleX(1);
}

/* Respect user motion preferences */
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .animate-hero-fade,
  .animate-hero-fade-delay-1,
  .animate-hero-fade-delay-2,
  .animate-hero-fade-delay-3,
  .animate-float-subtle {
    animation: none !important;
    opacity: 1 !important;
    transform: none !important;
  }

  .reveal-section,
  .skill-bar-fill {
    transition: none !important;
    opacity: 1 !important;
    transform: none !important;
  }
}
```

---

## `src/App.tsx`

```tsx
import { useCallback, useEffect, useRef, useState } from 'react';
import { X } from 'lucide-react';
import { portfolioConfig } from './data/portfolio';
import { Navbar, NAV_LINKS } from './components/Navbar';
import { Hero } from './components/Hero';
import { About } from './components/About';
import { Skills } from './components/Skills';
import { Projects } from './components/Projects';
import { Contact } from './components/Contact';
import { Footer } from './components/Footer';

export default function App() {
  const [activeSection, setActiveSection] = useState<string>('home');
  const [notice, setNotice] = useState<string | null>(null);
  const noticeTimerRef = useRef<number | null>(null);

  const showNotice = useCallback((message: string) => {
    setNotice(message);
    if (noticeTimerRef.current !== null) {
      window.clearTimeout(noticeTimerRef.current);
    }
    noticeTimerRef.current = window.setTimeout(() => {
      setNotice(null);
      noticeTimerRef.current = null;
    }, 4500);
  }, []);

  useEffect(() => {
    return () => {
      if (noticeTimerRef.current !== null) {
        window.clearTimeout(noticeTimerRef.current);
      }
    };
  }, []);

  useEffect(() => {
    const sections = NAV_LINKS.map((link) => document.getElementById(link.id)).filter(
      (el): el is HTMLElement => el !== null
    );
    if (sections.length === 0) return;

    const handleScrollSpy = () => {
      const scrollMarker = window.scrollY + window.innerHeight * 0.3;
      let current = sections[0].id;
      for (const section of sections) {
        if (section.offsetTop <= scrollMarker) {
          current = section.id;
        }
      }
      if (
        window.innerHeight + window.scrollY >=
        document.documentElement.scrollHeight - 40
      ) {
        current = sections[sections.length - 1].id;
      }
      setActiveSection(current);
    };

    handleScrollSpy();
    window.addEventListener('scroll', handleScrollSpy, { passive: true });
    return () => window.removeEventListener('scroll', handleScrollSpy);
  }, []);

  return (
    <div className="min-h-screen bg-[#050816] text-[#F8FAFF]">
      <a
        href="#main-content"
        className="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:rounded-lg focus:bg-[#7657F5] focus:px-4 focus:py-2 focus:text-sm focus:font-semibold focus:text-white"
      >
        Skip to content
      </a>

      <Navbar
        name={portfolioConfig.identity.fullName}
        monogram={portfolioConfig.identity.monogram}
        activeSection={activeSection}
      />

      <main id="main-content">
        <Hero config={portfolioConfig} />
        <About config={portfolioConfig.about} country={portfolioConfig.identity.country} />
        <Skills config={portfolioConfig.skills} />
        <Projects config={portfolioConfig.projects} />
        <Contact
          identity={portfolioConfig.identity}
          contact={portfolioConfig.contact}
          onNotice={showNotice}
        />
      </main>

      <Footer config={portfolioConfig} />

      {notice && (
        <div
          role="status"
          aria-live="polite"
          className="fixed bottom-5 left-1/2 z-[80] flex max-w-[calc(100vw-2rem)] -translate-x-1/2 items-center gap-3 rounded-xl border border-[rgba(148,163,184,0.22)] bg-[#111A32]/95 px-4 py-3 text-[13.5px] text-[#F8FAFF] shadow-[0_18px_40px_-10px_rgba(0,0,0,0.85)] backdrop-blur-md"
        >
          <span className="leading-snug">{notice}</span>
          <button
            type="button"
            onClick={() => setNotice(null)}
            aria-label="Dismiss notification"
            className="inline-flex h-7 w-7 shrink-0 items-center justify-center rounded-lg text-[#A4ADC2] hover:bg-white/[0.08] hover:text-[#F8FAFF] cursor-pointer"
          >
            <X className="h-3.5 w-3.5" />
          </button>
        </div>
      )}
    </div>
  );
}
```

---

## `index.html`

```html
<!doctype html>
<html lang="en" class="scroll-smooth">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Muhammad Khuaima | Web Developer &amp; Graphic Designer</title>
    <meta
      name="description"
      content="Personal portfolio of Muhammad Khuaima (M. Khuaima), a Web Developer and Graphic Designer from Pakistan creating modern, responsive websites."
    />
    <meta property="og:type" content="website" />
    <meta property="og:title" content="Muhammad Khuaima | Web Developer &amp; Graphic Designer" />
    <meta
      property="og:description"
      content="Personal portfolio of Muhammad Khuaima (M. Khuaima), a Web Developer and Graphic Designer from Pakistan creating modern, responsive websites."
    />
    <meta property="og:site_name" content="Muhammad Khuaima Portfolio" />
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="twitter:title" content="Muhammad Khuaima | Web Developer &amp; Graphic Designer" />
    <meta
      name="twitter:description"
      content="Personal portfolio of Muhammad Khuaima (M. Khuaima), a Web Developer and Graphic Designer from Pakistan creating modern, responsive websites."
    />
    <meta name="theme-color" content="#050816" />
    <link rel="icon" type="image/svg+xml" href="./favicon.svg" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <script type="application/ld+json">
      {
        "@context": "https://schema.org",
        "@type": "Person",
        "name": "Muhammad Khuaima",
        "alternateName": "M. Khuaima",
        "jobTitle": "Web Developer & Graphic Designer",
        "address": {
          "@type": "PostalAddress",
          "addressCountry": "Pakistan"
        },
        "telephone": "+92 319 8115410"
      }
    </script>
  </head>
  <body class="bg-[#050816] text-[#F8FAFF] antialiased selection:bg-[#7657F5]/35 selection:text-[#F8FAFF]">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## `package.json`

```json
{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --port=3000 --host=0.0.0.0",
    "build": "vite build",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^2.4.0",
    "@tailwindcss/vite": "^4.3.3",
    "@vitejs/plugin-react": "^6.1.1",
    "lucide-react": "^0.546.0",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "vite": "^8.3.0",
    "express": "^4.21.2",
    "dotenv": "^17.2.3"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "@types/express": "^4.17.21"
  }
}
```

---

## `public/favicon.svg`

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" fill="none">
  <defs>
    <linearGradient id="mkGrad" x1="6" y1="6" x2="58" y2="58" gradientUnits="userSpaceOnUse">
      <stop stop-color="#6945F5" />
      <stop offset="1" stop-color="#9B68FF" />
    </linearGradient>
  </defs>
  <rect width="64" height="64" rx="16" fill="#080D20" />
  <rect x="2" y="2" width="60" height="60" rx="14" stroke="url(#mkGrad)" stroke-opacity="0.6" stroke-width="2" />
  <text x="32" y="40" text-anchor="middle" fill="#F8FAFF" font-family="system-ui, -apple-system, sans-serif" font-size="24" font-weight="800" letter-spacing="-1">MK</text>
</svg>
```

---

## `public/.htaccess`

```text
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>

<IfModule mod_headers.c>
  <FilesMatch "\.(js|css|svg|png|jpg|jpeg|webp|woff2)$">
    Header set Cache-Control "public, max-age=31536000, immutable"
  </FilesMatch>
  <FilesMatch "index\.html$">
    Header set Cache-Control "no-cache, no-store, must-revalidate"
  </FilesMatch>
</IfModule>
```

---

## `src/hooks/useInView.ts`

```ts
import { useEffect, useRef, useState } from 'react';

interface UseInViewOptions {
  threshold?: number;
  rootMargin?: string;
}

export function useInView<T extends HTMLElement = HTMLDivElement>(
  options: UseInViewOptions = {}
) {
  const { threshold = 0.15, rootMargin = '0px 0px -40px 0px' } = options;
  const ref = useRef<T | null>(null);
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    if (typeof window === 'undefined' || !('IntersectionObserver' in window)) {
      setIsVisible(true);
      return;
    }

    const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (prefersReduced) {
      setIsVisible(true);
      return;
    }

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            setIsVisible(true);
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold, rootMargin }
    );

    observer.observe(element);
    return () => observer.disconnect();
  }, [threshold, rootMargin]);

  return { ref, isVisible };
}
```

---

## `src/data/portfolio.ts`

```ts
export type SkillIconKey = 'html' | 'css' | 'javascript' | 'python' | 'design';

export interface StatItem {
  id: string;
  value: string;
  label: string;
  icon: 'clock' | 'folder' | 'user';
}

export interface SkillItem {
  name: string;
  category: string;
  icon: SkillIconKey;
  /**
   * Optional skill percentage (0-100).
   * Leave undefined until you want to display your own verified level.
   */
  level?: number;
}

export interface ProjectItem {
  id: string;
  number: string;
  title: string;
  previewVariant: 'aurelle' | 'nova';
  domainLabel: string;
  description: string;
  previewNote: string;
  liveUrl: string;
}

export interface SocialLinkItem {
  id: 'github' | 'linkedin' | 'instagram';
  label: string;
  url: string;
}

export interface PortfolioConfig {
  identity: {
    fullName: string;
    displayName: string;
    monogram: string;
    title: string;
    country: string;
    eyebrow: string;
    heroTagline: string;
    heroDescription: string;
    copyrightYear: number;
  };
  about: {
    eyebrow: string;
    heading: string;
    bodyPrefix: string;
    bodyHighlightOne: string;
    bodyMiddle: string;
    bodyHighlightTwo: string;
    bodySuffix: string;
    stats: StatItem[];
  };
  skills: {
    eyebrow: string;
    heading: string;
    description: string;
    items: SkillItem[];
  };
  projects: {
    eyebrow: string;
    heading: string;
    description: string;
    items: ProjectItem[];
  };
  contact: {
    eyebrow: string;
    heading: string;
    description: string;
    phoneDisplay: string;
    whatsappUrl: string;
    /**
     * Supplied value kept exactly as provided (missing "@").
     * Update this to a valid email address (containing "@") to automatically
     * enable the email display and mailto link across the site.
     */
    email: string;
    /**
     * Add your real profile URLs here when ready (e.g., GitHub, LinkedIn, Instagram).
     * While empty, no fake social accounts or placeholder links are rendered.
     */
    socials: SocialLinkItem[];
  };
}

export function isValidEmail(value: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value.trim());
}

/**
 * Centralized portfolio configuration for Muhammad Khuaima.
 * Edit this file to update personal information, email, skills, projects,
 * or add social media profile URLs in the future.
 */
export const portfolioConfig: PortfolioConfig = {
  identity: {
    fullName: 'Muhammad Khuaima',
    displayName: 'M. Khuaima',
    monogram: 'MK',
    title: 'Web Developer & Graphic Designer',
    country: 'Pakistan',
    eyebrow: 'WEB DEVELOPER & GRAPHIC DESIGNER · PAKISTAN',
    heroTagline: 'Building Modern Websites and Creative Digital Experiences.',
    heroDescription:
      "I'm a passionate Web Developer from Pakistan who enjoys creating modern, responsive, and user-friendly websites. I combine creativity and technology to build digital experiences that make an impact.",
    copyrightYear: 2026,
  },
  about: {
    eyebrow: 'ABOUT ME',
    heading: 'Turning Ideas Into Clean, Responsive Websites.',
    bodyPrefix: 'My name is ',
    bodyHighlightOne: 'M. Khuaima',
    bodyMiddle:
      ', and I am a passionate Web Developer from Pakistan. I have a strong interest in web development and enjoy creating ',
    bodyHighlightTwo: 'modern, responsive, and user-friendly websites',
    bodySuffix:
      '. I have a few months of experience in web development and I am continuously learning new technologies to improve my skills.',
    stats: [
      { id: 'experience', value: 'A Few Months', label: 'Development Experience', icon: 'clock' },
      { id: 'projects', value: '2', label: 'Featured Projects', icon: 'folder' },
      { id: 'clients', value: '1', label: 'Client', icon: 'user' },
    ],
  },
  skills: {
    eyebrow: 'SKILLS',
    heading: 'My Skills & Expertise',
    description: 'Technologies and creative skills I use to build modern digital experiences.',
    items: [
      { name: 'HTML', category: 'Markup & Structure', icon: 'html' },
      { name: 'CSS', category: 'Styling & Responsive Layout', icon: 'css' },
      { name: 'JavaScript', category: 'Interactive Web Development', icon: 'javascript' },
      { name: 'Python', category: 'Programming', icon: 'python' },
      { name: 'Graphic Design', category: 'Visual & Brand Design', icon: 'design' },
    ],
  },
  projects: {
    eyebrow: 'PROJECTS',
    heading: 'My Recent Projects',
    description:
      'Here are some of the projects I have worked on, showcasing my interest in modern web development and creative digital solutions.',
    items: [
      {
        id: 'aurelle',
        number: '01',
        title: 'Aurelle',
        previewVariant: 'aurelle',
        domainLabel: 'aurelle-1511.vercel.app',
        description:
          'A live web project designed and deployed online. Open the live website to explore its complete visual presentation and layout.',
        previewNote: 'Conceptual preview — visit the live link to view the actual website.',
        liveUrl: 'https://aurelle-1511.vercel.app',
      },
      {
        id: 'nova-international-academic',
        number: '02',
        title: 'Nova International Academic',
        previewVariant: 'nova',
        domainLabel: 'nova-international-academic.vercel.app',
        description:
          'An online digital learning platform focused on structured online certificate courses and public credential verification.',
        previewNote: 'Conceptual preview — visit the live link to view the actual website.',
        liveUrl: 'https://nova-international-academic.vercel.app',
      },
    ],
  },
  contact: {
    eyebrow: "LET'S WORK TOGETHER",
    heading: 'Have a Project in Mind?',
    description:
      "I'm always interested in learning, exploring new opportunities, and working on creative digital projects. Feel free to get in touch.",
    phoneDisplay: '+92 319 8115410',
    whatsappUrl: 'https://wa.me/923198115410',
    email: 'm.khuzaima240.gmail.com',
    socials: [],
  },
};
```

---

## `src/components/Button.tsx`

```tsx
import type { ButtonHTMLAttributes, AnchorHTMLAttributes, ReactNode } from 'react';

type ButtonVariant = 'primary' | 'secondary' | 'ghost';
type ButtonSize = 'sm' | 'md' | 'lg';

interface SharedProps {
  variant?: ButtonVariant;
  size?: ButtonSize;
  className?: string;
  children: ReactNode;
}

type ButtonProps = SharedProps &
  Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'children' | 'className'> & {
    href?: undefined;
  };

type AnchorProps = SharedProps &
  Omit<AnchorHTMLAttributes<HTMLAnchorElement>, 'children' | 'className'> & {
    href: string;
  };

const variantClasses: Record<ButtonVariant, string> = {
  primary:
    'bg-accent-gradient text-[#F8FAFF] shadow-[0_8px_24px_-6px_rgba(118,87,245,0.48)] hover:brightness-110 active:scale-[0.99]',
  secondary:
    'bg-[#0D1429]/80 text-[#F8FAFF] border border-[rgba(148,163,184,0.22)] hover:border-[#9A78FF]/60 hover:bg-[#111A32] active:scale-[0.99]',
  ghost:
    'text-[#A4ADC2] hover:text-[#F8FAFF] hover:bg-white/[0.04]',
};

const sizeClasses: Record<ButtonSize, string> = {
  sm: 'px-4 py-2 text-[13px] rounded-lg gap-2 min-h-[40px]',
  md: 'px-6 py-3 text-sm rounded-xl gap-2.5 min-h-[44px]',
  lg: 'px-7 py-3.5 text-[15px] rounded-xl gap-2.5 min-h-[48px]',
};

export function Button({
  variant = 'primary',
  size = 'md',
  className = '',
  children,
  ...props
}: ButtonProps | AnchorProps) {
  const classes = [
    'inline-flex items-center justify-center font-semibold whitespace-nowrap shrink-0 transition-all duration-200 cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] focus-visible:ring-offset-2 focus-visible:ring-offset-[#050816]',
    variantClasses[variant],
    sizeClasses[size],
    className,
  ].join(' ');

  if ('href' in props && props.href !== undefined) {
    return (
      <a className={classes} {...props}>
        {children}
      </a>
    );
  }

  return (
    <button
      type={(props as ButtonHTMLAttributes<HTMLButtonElement>).type ?? 'button'}
      className={classes}
      {...(props as ButtonHTMLAttributes<HTMLButtonElement>)}
    >
      {children}
    </button>
  );
}
```

---

## `src/components/Navbar.tsx`

```tsx
import { useEffect, useState } from 'react';
import { ArrowRight, Menu, X } from 'lucide-react';
import { BrandMark } from './TechIcons';
import { Button } from './Button';

export const NAV_LINKS = [
  { id: 'home', label: 'Home' },
  { id: 'about', label: 'About' },
  { id: 'skills', label: 'Skills' },
  { id: 'projects', label: 'Projects' },
  { id: 'contact', label: 'Contact' },
] as const;

interface NavbarProps {
  name: string;
  monogram: string;
  activeSection: string;
}

export function Navbar({ name, monogram, activeSection }: NavbarProps) {
  const [isMenuOpen, setIsMenuOpen] = useState(false);
  const [isScrolled, setIsScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setIsScrolled(window.scrollY > 18);
    handleScroll();
    window.addEventListener('scroll', handleScroll, { passive: true });
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  useEffect(() => {
    if (!isMenuOpen) return;
    const handleKeyDown = (event: KeyboardEvent) => {
      if (event.key === 'Escape') {
        setIsMenuOpen(false);
      }
    };
    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [isMenuOpen]);

  const handleNavSelect = () => {
    setIsMenuOpen(false);
  };

  return (
    <header
      className={`fixed inset-x-0 top-0 z-50 transition-colors duration-200 ${
        isScrolled || isMenuOpen
          ? 'bg-[#050816]/90 backdrop-blur-md border-b border-[rgba(148,163,184,0.16)]'
          : 'bg-[#050816]/60 backdrop-blur-sm border-b border-[rgba(148,163,184,0.08)]'
      }`}
    >
      <div className="mx-auto flex h-[74px] max-w-[1200px] items-center justify-between gap-8 px-5 sm:px-8">
        {/* Zone 1: MK monogram & brand name */}
        <a
          href="#home"
          onClick={handleNavSelect}
          className="inline-flex items-center gap-2.5 text-[16.5px] font-bold tracking-tight text-[#F8FAFF] whitespace-nowrap shrink-0 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] rounded-lg"
        >
          <BrandMark monogram={monogram} className="h-9 w-9" />
          <span>{name}</span>
        </a>

        {/* Zone 2: Primary navigation links */}
        <nav aria-label="Primary Navigation" className="hidden md:flex items-center gap-7">
          {NAV_LINKS.map((link) => {
            const isActive = activeSection === link.id;
            return (
              <a
                key={link.id}
                href={`#${link.id}`}
                aria-current={isActive ? 'page' : undefined}
                className={`relative py-1.5 text-[13.5px] font-medium whitespace-nowrap shrink-0 transition-colors duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] rounded ${
                  isActive ? 'text-[#F8FAFF]' : 'text-[#A4ADC2] hover:text-[#F8FAFF]'
                }`}
              >
                {link.label}
                <span
                  aria-hidden="true"
                  className={`absolute inset-x-0 -bottom-0.5 h-[2px] rounded-full bg-accent-gradient transition-transform duration-200 origin-left ${
                    isActive ? 'scale-x-100' : 'scale-x-0'
                  }`}
                />
              </a>
            );
          })}
        </nav>

        {/* Zone 3: Let's Talk CTA (desktop) + mobile menu toggle */}
        <div className="flex items-center gap-3 shrink-0">
          <Button
            href="#contact"
            variant="primary"
            size="sm"
            className="hidden md:inline-flex"
          >
            <span>Let&apos;s Talk</span>
            <ArrowRight className="h-4 w-4" aria-hidden="true" />
          </Button>

          <button
            type="button"
            onClick={() => setIsMenuOpen((open) => !open)}
            aria-expanded={isMenuOpen}
            aria-controls="mobile-nav-panel"
            aria-label={isMenuOpen ? 'Close navigation menu' : 'Open navigation menu'}
            className="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[rgba(148,163,184,0.18)] bg-[#0D1429]/85 text-[#F8FAFF] transition-colors hover:border-[#9A78FF]/60 md:hidden focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF]"
          >
            {isMenuOpen ? <X className="h-5 w-5" /> : <Menu className="h-5 w-5" />}
          </button>
        </div>
      </div>

      {/* Mobile navigation drawer */}
      {isMenuOpen && (
        <div
          id="mobile-nav-panel"
          className="border-t border-[rgba(148,163,184,0.16)] bg-[#080D20]/98 backdrop-blur-lg md:hidden"
        >
          <nav aria-label="Mobile Navigation" className="mx-auto flex max-w-[1200px] flex-col px-5 py-5 gap-1">
            {NAV_LINKS.map((link) => {
              const isActive = activeSection === link.id;
              return (
                <a
                  key={link.id}
                  href={`#${link.id}`}
                  onClick={handleNavSelect}
                  aria-current={isActive ? 'page' : undefined}
                  className={`flex min-h-[44px] items-center justify-between rounded-xl px-4 text-[15px] font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] ${
                    isActive
                      ? 'bg-[#111A32] text-[#F8FAFF]'
                      : 'text-[#A4ADC2] hover:bg-[#0D1429] hover:text-[#F8FAFF]'
                  }`}
                >
                  <span>{link.label}</span>
                  {isActive && (
                    <span className="h-1.5 w-6 rounded-full bg-accent-gradient" aria-hidden="true" />
                  )}
                </a>
              );
            })}
            <div className="pt-4 mt-2 border-t border-[rgba(148,163,184,0.12)]">
              <Button
                href="#contact"
                variant="primary"
                size="md"
                onClick={handleNavSelect}
                className="w-full"
              >
                <span>Let&apos;s Talk</span>
                <ArrowRight className="h-4 w-4" aria-hidden="true" />
              </Button>
            </div>
          </nav>
        </div>
      )}
    </header>
  );
}
```

---

## `src/components/TechIcons.tsx`

```tsx
import type { SkillIconKey } from '../data/portfolio';

interface SkillIconProps {
  name: SkillIconKey;
  className?: string;
}

export function SkillIcon({ name, className = 'w-6 h-6' }: SkillIconProps) {
  switch (name) {
    case 'html':
      return (
        <svg viewBox="0 0 24 24" className={className} fill="none" aria-hidden="true">
          <path d="M4 3h16l-1.45 16.2L12 21l-6.55-1.8L4 3Z" stroke="#E34F26" strokeWidth="1.7" strokeLinejoin="round" />
          <path d="M8 7.5h8l-.3 3H8.3l.35 3.6L12 15.1l3.35-1 .3-2.5H12" stroke="#E34F26" strokeWidth="1.6" strokeLinecap="round" strokeLinejoin="round" />
        </svg>
      );
    case 'css':
      return (
        <svg viewBox="0 0 24 24" className={className} fill="none" aria-hidden="true">
          <path d="M4 3h16l-1.45 16.2L12 21l-6.55-1.8L4 3Z" stroke="#38BDF8" strokeWidth="1.7" strokeLinejoin="round" />
          <path d="M8 7.5h8l-.5 5.2L12 14.5l-3.5-1.2-.2-1.8h3.7" stroke="#38BDF8" strokeWidth="1.6" strokeLinecap="round" strokeLinejoin="round" />
        </svg>
      );
    case 'javascript':
      return (
        <svg viewBox="0 0 24 24" className={className} fill="none" aria-hidden="true">
          <rect x="3" y="3" width="18" height="18" rx="3" stroke="#F7DF1E" strokeWidth="1.7" />
          <path d="M10.8 10v5.3c0 1.2-.8 1.9-1.9 1.9-.7 0-1.3-.3-1.7-.9" stroke="#F7DF1E" strokeWidth="1.7" strokeLinecap="round" />
          <path d="M16.8 11.1c-.4-.7-1.1-1-1.9-1-1.1 0-1.8.6-1.8 1.5 0 .9.7 1.3 1.8 1.6 1.2.3 2 .8 2 2 0 1.2-.9 2-2.2 2-1 0-1.9-.4-2.4-1.2" stroke="#F7DF1E" strokeWidth="1.6" strokeLinecap="round" />
        </svg>
      );
    case 'python':
      return (
        <svg viewBox="0 0 24 24" className={className} fill="none" aria-hidden="true">
          <path
            d="M12 3.2c-2.6 0-4.2 1.1-4.2 2.9v2.2h4.4v.9H6.2C4.4 9.2 3.2 10.6 3.2 12.6s1.2 3.4 3 3.4h1.6v-2c0-1.8 1.4-3.1 3.3-3.1h3.4c1.3 0 2.3-1 2.3-2.3V6.1c0-1.8-1.8-2.9-4.8-2.9Z"
            stroke="#60A5FA"
            strokeWidth="1.6"
            strokeLinejoin="round"
          />
          <path
            d="M12 20.8c2.6 0 4.2-1.1 4.2-2.9v-2.2h-4.4v-.9h6c1.8 0 3-1.4 3-3.4s-1.2-3.4-3-3.4h-1.6v2c0 1.8-1.4 3.1-3.3 3.1H9.5c-1.3 0-2.3 1-2.3 2.3v2.5c0 1.8 1.8 2.9 4.8 2.9Z"
            stroke="#FBBF24"
            strokeWidth="1.6"
            strokeLinejoin="round"
          />
          <circle cx="9.8" cy="6.1" r="0.85" fill="#60A5FA" />
          <circle cx="14.2" cy="17.9" r="0.85" fill="#FBBF24" />
        </svg>
      );
    case 'design':
      return (
        <svg viewBox="0 0 24 24" className={className} fill="none" aria-hidden="true">
          <path d="M12 3.2 4.5 11.2 7.2 18.8h9.6l2.7-7.6L12 3.2Z" stroke="#9A78FF" strokeWidth="1.7" strokeLinejoin="round" />
          <path d="M12 3.2v8.4" stroke="#9A78FF" strokeWidth="1.6" strokeLinecap="round" />
          <circle cx="12" cy="12.6" r="1.7" fill="#9A78FF" />
          <path d="M7.5 21h9" stroke="#C4ADFF" strokeWidth="1.7" strokeLinecap="round" />
        </svg>
      );
  }
}

export function BrandMark({
  monogram = 'MK',
  className = 'w-9 h-9',
}: {
  monogram?: string;
  className?: string;
}) {
  return (
    <span
      className={`inline-flex items-center justify-center rounded-xl border border-[#9A78FF]/45 bg-[#0D1429] text-[13px] font-extrabold tracking-tight text-[#F8FAFF] shadow-[0_6px_20px_-6px_rgba(118,87,245,0.45)] shrink-0 ${className}`}
      aria-hidden="true"
    >
      <span className="text-accent-gradient">{monogram}</span>
    </span>
  );
}
```

---

## `src/components/Skills.tsx`

```tsx
import type { PortfolioConfig } from '../data/portfolio';
import { useInView } from '../hooks/useInView';
import { SkillIcon } from './TechIcons';

interface SkillsProps {
  config: PortfolioConfig['skills'];
}

export function Skills({ config }: SkillsProps) {
  const { ref, isVisible } = useInView<HTMLDivElement>({ threshold: 0.15 });

  return (
    <section
      id="skills"
      className="relative bg-[#050816] py-20 sm:py-24 lg:py-28 border-t border-[rgba(148,163,184,0.08)]"
    >
      <div
        aria-hidden="true"
        className="pointer-events-none absolute left-1/2 top-1/2 h-[340px] w-[680px] -translate-x-1/2 -translate-y-1/2 rounded-full bg-[#7657F5]/8 blur-[120px]"
      />

      <div
        ref={ref}
        className={`relative mx-auto max-w-[1200px] px-5 sm:px-8 reveal-section ${
          isVisible ? 'is-visible' : ''
        }`}
      >
        <div className="mx-auto max-w-2xl text-center">
          <p className="mb-3 text-[11px] sm:text-xs font-semibold tracking-[0.18em] text-[#9A78FF]">
            {config.eyebrow}
          </p>
          <h2 className="text-[30px] sm:text-[36px] lg:text-[40px] font-bold leading-[1.16] tracking-[-0.025em] text-[#F8FAFF]">
            {config.heading}
          </h2>
          <p className="mt-4 text-[15px] sm:text-[16px] leading-[1.68] text-[#A4ADC2]">
            {config.description}
          </p>
        </div>

        <div className="mt-14 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-5">
          {config.items.map((skill) => (
            <article
              key={skill.name}
              className="group flex flex-col items-start rounded-2xl border border-[rgba(148,163,184,0.16)] bg-[#0D1429] p-6 transition-all duration-200 hover:-translate-y-1 hover:border-[#7657F5]/55 hover:bg-[#111A32]"
            >
              <div className="mb-5 flex h-12 w-12 items-center justify-center rounded-xl bg-[#111A32] border border-[rgba(148,163,184,0.14)] transition-transform duration-200 group-hover:scale-105 group-hover:border-[#9A78FF]/40">
                <SkillIcon name={skill.icon} className="h-6 w-6" />
              </div>

              <h3 className="text-[17px] font-bold tracking-[-0.01em] text-[#F8FAFF]">
                {skill.name}
              </h3>

              <p className="mt-1.5 text-[13.5px] leading-[1.55] text-[#A4ADC2]">
                {skill.category}
              </p>

              {/* Optional level bar rendered ONLY when an explicit verified level is supplied */}
              {typeof skill.level === 'number' && (
                <div className="mt-5 w-full">
                  <div className="mb-1.5 flex items-center justify-between text-xs text-[#78839C]">
                    <span>Proficiency</span>
                    <span className="font-mono tabular-nums text-[#A4ADC2]">{skill.level}%</span>
                  </div>
                  <div className="h-1.5 w-full overflow-hidden rounded-full bg-[#080D20]">
                    <div
                      className={`h-full rounded-full bg-accent-gradient skill-bar-fill ${
                        isVisible ? 'is-visible' : ''
                      }`}
                      style={{ width: `${Math.min(100, Math.max(0, skill.level))}%` }}
                    />
                  </div>
                </div>
              )}
            </article>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

## `src/components/Hero.tsx`

```tsx
import { useState } from 'react';
import { ArrowRight, MessageSquare, Code2, Palette } from 'lucide-react';
import type { PortfolioConfig } from '../data/portfolio';
import { Button } from './Button';

type CodeTab = 'html' | 'css' | 'js' | 'python';

interface HeroProps {
  config: PortfolioConfig;
}

const CODE_TABS: { id: CodeTab; label: string; filename: string }[] = [
  { id: 'html', label: 'HTML', filename: 'index.html' },
  { id: 'css', label: 'CSS', filename: 'style.css' },
  { id: 'js', label: 'JavaScript', filename: 'app.js' },
  { id: 'python', label: 'Python', filename: 'profile.py' },
];

export function Hero({ config }: HeroProps) {
  const { identity } = config;
  const [activeTab, setActiveTab] = useState<CodeTab>('html');

  return (
    <section
      id="home"
      className="relative overflow-hidden pt-[112px] pb-20 sm:pt-[128px] sm:pb-24 lg:pt-[136px] lg:pb-28"
    >
      {/* Subtle radial violet glow and ambient transition */}
      <div
        aria-hidden="true"
        className="pointer-events-none absolute -top-28 right-0 h-[540px] w-[540px] rounded-full bg-[#7657F5]/16 blur-[130px]"
      />
      <div
        aria-hidden="true"
        className="pointer-events-none absolute bottom-0 left-[-140px] h-[420px] w-[420px] rounded-full bg-[#6945F5]/10 blur-[120px]"
      />
      <div
        aria-hidden="true"
        className="pointer-events-none absolute inset-x-0 bottom-0 h-24 bg-gradient-to-b from-transparent to-[#080D20]"
      />

      <div className="relative mx-auto max-w-[1200px] px-5 sm:px-8">
        <div className="grid grid-cols-1 items-center gap-14 lg:grid-cols-12 lg:gap-12">
          {/* Left column: Introduction */}
          <div className="lg:col-span-6">
            <p className="animate-hero-fade mb-5 text-[11px] sm:text-xs font-semibold tracking-[0.18em] text-[#9A78FF]">
              {identity.eyebrow}
            </p>

            <h1 className="animate-hero-fade-delay-1 text-[36px] sm:text-[48px] lg:text-[56px] font-extrabold leading-[1.09] tracking-[-0.03em] text-[#F8FAFF]">
              Hi, I&apos;m{' '}
              <span className="text-accent-gradient">{identity.fullName}</span>
            </h1>

            <p className="animate-hero-fade-delay-1 mt-4 text-[18px] sm:text-[21px] font-semibold tracking-[-0.015em] text-[#E4E9F7]">
              {identity.title}
            </p>

            <h2 className="animate-hero-fade-delay-2 mt-3 text-[20px] sm:text-[24px] font-medium leading-[1.35] text-[#C9D2E8] max-w-xl">
              {identity.heroTagline}
            </h2>

            <p className="animate-hero-fade-delay-2 mt-5 max-w-[56ch] text-[15px] sm:text-[16px] leading-[1.72] text-[#A4ADC2]">
              {identity.heroDescription}
            </p>

            <div className="animate-hero-fade-delay-3 mt-9 flex flex-col sm:flex-row sm:items-center gap-3.5">
              <Button href="#projects" variant="primary" size="lg" className="w-full sm:w-auto">
                <span>Explore My Projects</span>
                <ArrowRight className="h-4 w-4" aria-hidden="true" />
              </Button>
              <Button href="#contact" variant="secondary" size="lg" className="w-full sm:w-auto">
                <MessageSquare className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />
                <span>Contact Me</span>
              </Button>
            </div>
          </div>

          {/* Right column: Developer-themed visual composition (no personal photo) */}
          <div className="relative lg:col-span-6 flex justify-center lg:justify-end">
            <div className="relative w-full max-w-[500px] py-6 sm:py-10">
              {/* Subtle geometric dot grids & rings */}
              <div
                aria-hidden="true"
                className="bg-dot-grid pointer-events-none absolute -top-2 right-0 h-36 w-36 opacity-75"
              />
              <div
                aria-hidden="true"
                className="bg-dot-grid pointer-events-none absolute -bottom-2 left-0 h-28 w-28 opacity-50"
              />
              <div
                aria-hidden="true"
                className="pointer-events-none absolute left-1/2 top-1/2 h-[310px] w-[310px] sm:h-[390px] sm:w-[390px] -translate-x-1/2 -translate-y-1/2 rounded-full bg-gradient-to-br from-[#6945F5]/38 via-[#7657F5]/16 to-transparent border border-[#9A78FF]/20"
              />
              <div
                aria-hidden="true"
                className="pointer-events-none absolute left-1/2 top-1/2 h-[240px] w-[240px] sm:h-[310px] sm:w-[310px] -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-[#9A78FF]/25"
              />

              {/* Subtle floating discipline labels */}
              <div
                className="hidden sm:flex absolute -top-1 left-4 z-20 items-center gap-2 rounded-xl border border-[rgba(148,163,184,0.2)] bg-[#0D1429]/92 px-3.5 py-2 text-[12.5px] font-medium text-[#E4E9F7] shadow-[0_14px_30px_-10px_rgba(5,8,22,0.85)] backdrop-blur-md"
                aria-hidden="true"
              >
                <Code2 className="h-4 w-4 text-[#9A78FF]" />
                <span>Responsive Web</span>
              </div>

              <div
                className="hidden sm:flex absolute -bottom-1 right-4 z-20 items-center gap-2 rounded-xl border border-[rgba(148,163,184,0.2)] bg-[#0D1429]/92 px-3.5 py-2 text-[12.5px] font-medium text-[#E4E9F7] shadow-[0_14px_30px_-10px_rgba(5,8,22,0.85)] backdrop-blur-md"
                aria-hidden="true"
              >
                <Palette className="h-4 w-4 text-[#9A78FF]" />
                <span>Graphic Design</span>
              </div>

              {/* Interactive multi-language code editor */}
              <div className="animate-float-subtle relative z-10 overflow-hidden rounded-2xl border border-[rgba(148,163,184,0.22)] bg-[#0D1429]/92 backdrop-blur-xl shadow-[0_28px_72px_-18px_rgba(5,8,22,0.92)]">
                {/* Editor top bar */}
                <div className="flex items-center justify-between gap-4 border-b border-[rgba(148,163,184,0.14)] px-4 py-3">
                  <div className="flex items-center gap-1.5" aria-hidden="true">
                    <span className="h-2.5 w-2.5 rounded-full bg-[#FF5F57]/85" />
                    <span className="h-2.5 w-2.5 rounded-full bg-[#FEBC2E]/85" />
                    <span className="h-2.5 w-2.5 rounded-full bg-[#55D68B]/85" />
                  </div>
                  <span className="font-mono text-[11.5px] text-[#78839C]">
                    {CODE_TABS.find((tab) => tab.id === activeTab)?.filename}
                  </span>
                </div>

                {/* Interactive language tabs */}
                <div
                  role="tablist"
                  aria-label="Code snippet languages"
                  className="flex items-center gap-1 overflow-x-auto border-b border-[rgba(148,163,184,0.12)] bg-[#080D20]/60 px-3 py-2"
                >
                  {CODE_TABS.map((tab) => {
                    const isActive = activeTab === tab.id;
                    return (
                      <button
                        key={tab.id}
                        type="button"
                        role="tab"
                        aria-selected={isActive}
                        onClick={() => setActiveTab(tab.id)}
                        className={`rounded-lg px-3 py-1.5 text-[12px] font-medium whitespace-nowrap shrink-0 transition-colors cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] ${
                          isActive
                            ? 'bg-[#111A32] text-[#F8FAFF]'
                            : 'text-[#78839C] hover:text-[#A4ADC2]'
                        }`}
                      >
                        {tab.label}
                      </button>
                    );
                  })}
                </div>

                {/* Syntax-highlighted code content */}
                <pre className="min-h-[218px] px-5 py-5 sm:px-6 font-mono text-[12.5px] sm:text-[13.5px] leading-[1.82] text-[#A4ADC2] overflow-x-auto">
                  {activeTab === 'html' && (
                    <code>
                      <span className="text-[#78839C]">&lt;!-- Portfolio Hero --&gt;</span>{'\n'}
                      &lt;<span className="text-[#9A78FF]">section</span>{' '}
                      <span className="text-[#C4ADFF]">class</span>=
                      <span className="text-[#55D68B]">&quot;hero&quot;</span>&gt;{'\n'}
                      {'  '}&lt;<span className="text-[#9A78FF]">h1</span>&gt;
                      <span className="text-[#F8FAFF]">{identity.fullName}</span>
                      &lt;/<span className="text-[#9A78FF]">h1</span>&gt;{'\n'}
                      {'  '}&lt;<span className="text-[#9A78FF]">p</span>&gt;
                      <span className="text-[#E4E9F7]">{identity.title}</span>
                      &lt;/<span className="text-[#9A78FF]">p</span>&gt;{'\n'}
                      {'  '}&lt;<span className="text-[#9A78FF]">a</span>{' '}
                      <span className="text-[#C4ADFF]">href</span>=
                      <span className="text-[#55D68B]">&quot;#projects&quot;</span>&gt;View Work&lt;/
                      <span className="text-[#9A78FF]">a</span>&gt;{'\n'}
                      &lt;/<span className="text-[#9A78FF]">section</span>&gt;
                    </code>
                  )}

                  {activeTab === 'css' && (
                    <code>
                      <span className="text-[#9A78FF]">.portfolio-card</span> {'{\n'}
                      {'  '}background: <span className="text-[#55D68B]">#0D1429</span>;{'\n'}
                      {'  '}color: <span className="text-[#55D68B]">#F8FAFF</span>;{'\n'}
                      {'  '}border: <span className="text-[#C4ADFF]">1px solid</span> #7657F5;{'\n'}
                      {'  '}border-radius: <span className="text-[#C4ADFF]">16px</span>;{'\n'}
                      {'  '}transition: <span className="text-[#55D68B]">transform 0.25s ease</span>;{'\n'}
                      {'}'}
                    </code>
                  )}

                  {activeTab === 'js' && (
                    <code>
                      <span className="text-[#9A78FF]">const</span>{' '}
                      <span className="text-[#F8FAFF]">developer</span> = {'{\n'}
                      {'  '}name: <span className="text-[#55D68B]">&apos;{identity.displayName}&apos;</span>,{'\n'}
                      {'  '}country: <span className="text-[#55D68B]">&apos;{identity.country}&apos;</span>,{'\n'}
                      {'  '}skills: [<span className="text-[#C4ADFF]">&apos;HTML&apos;</span>,{' '}
                      <span className="text-[#C4ADFF]">&apos;CSS&apos;</span>,{' '}
                      <span className="text-[#C4ADFF]">&apos;JS&apos;</span>],{'\n'}
                      {'  '}projects: <span className="text-[#7F5FFF]">2</span>,{'\n'}
                      {'  '}alwaysLearning: <span className="text-[#7F5FFF]">true</span>,{'\n'}
                      {'};'}
                    </code>
                  )}

                  {activeTab === 'python' && (
                    <code>
                      <span className="text-[#9A78FF]">developer</span> = {'{\n'}
                      {'    '}<span className="text-[#55D68B]">&quot;name&quot;</span>:{' '}
                      <span className="text-[#C4ADFF]">&quot;{identity.fullName}&quot;</span>,{'\n'}
                      {'    '}<span className="text-[#55D68B]">&quot;role&quot;</span>:{' '}
                      <span className="text-[#C4ADFF]">&quot;{identity.title}&quot;</span>,{'\n'}
                      {'    '}<span className="text-[#55D68B]">&quot;location&quot;</span>:{' '}
                      <span className="text-[#C4ADFF]">&quot;{identity.country}&quot;</span>,{'\n'}
                      {'    '}<span className="text-[#55D68B]">&quot;projects&quot;</span>:{' '}
                      <span className="text-[#7F5FFF]">2</span>,{'\n'}
                      {'}'}{'\n'}
                      <span className="text-[#9A78FF]">print</span>(developer[
                      <span className="text-[#55D68B]">&quot;role&quot;</span>])
                    </code>
                  )}
                </pre>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

---

## `src/components/Projects.tsx`

```tsx
import { ArrowUpRight, GraduationCap, ShieldCheck, Globe } from 'lucide-react';
import type { PortfolioConfig, ProjectItem } from '../data/portfolio';
import { useInView } from '../hooks/useInView';
import { Button } from './Button';

interface ProjectsProps {
  config: PortfolioConfig['projects'];
}

function ProjectPreviewCanvas({ project }: { project: ProjectItem }) {
  return (
    <div className="relative aspect-[16/10] w-full overflow-hidden border-b border-[rgba(148,163,184,0.14)] bg-[#080D20] select-none">
      {/* Minimal browser top chrome */}
      <div className="relative z-10 flex items-center justify-between gap-3 border-b border-[rgba(148,163,184,0.12)] bg-[#0D1429]/95 px-4 py-2.5">
        <div className="flex items-center gap-1.5 shrink-0" aria-hidden="true">
          <span className="h-2.5 w-2.5 rounded-full bg-[#FF5F57]/75" />
          <span className="h-2.5 w-2.5 rounded-full bg-[#FEBC2E]/75" />
          <span className="h-2.5 w-2.5 rounded-full bg-[#55D68B]/75" />
        </div>
        <div className="flex min-w-0 items-center gap-1.5 rounded-md bg-[#050816]/85 px-2.5 py-1 text-[11px] font-mono text-[#78839C]">
          <Globe className="h-3 w-3 shrink-0 text-[#9A78FF]" aria-hidden="true" />
          <span className="truncate">{project.domainLabel}</span>
        </div>
      </div>

      {/* Distinct crisp conceptual preview visuals (no fake copy / no garbled text) */}
      {project.previewVariant === 'aurelle' ? (
        <div className="relative flex h-[calc(100%-41px)] w-full flex-col items-center justify-center overflow-hidden p-6 transition-transform duration-500 ease-out group-hover:scale-[1.03]">
          <div
            aria-hidden="true"
            className="pointer-events-none absolute -top-10 left-1/2 h-44 w-72 -translate-x-1/2 rounded-full bg-[#9A78FF]/18 blur-[60px]"
          />
          <div
            aria-hidden="true"
            className="bg-dot-grid pointer-events-none absolute inset-0 opacity-45"
          />

          <div className="relative z-10 flex w-full max-w-[380px] flex-col items-center rounded-xl border border-[rgba(148,163,184,0.18)] bg-[#0D1429]/82 px-6 py-8 text-center backdrop-blur-sm">
            <span className="mb-3 h-[1px] w-10 bg-gradient-to-r from-transparent via-[#9A78FF] to-transparent" aria-hidden="true" />
            <p className="text-[28px] sm:text-[32px] font-bold tracking-[0.26em] text-[#F8FAFF]">
              AURELLE
            </p>
            <span className="mt-3 h-[1px] w-16 bg-gradient-to-r from-transparent via-[#7657F5]/80 to-transparent" aria-hidden="true" />

            <div className="mt-6 grid w-full grid-cols-3 gap-2.5" aria-hidden="true">
              <div className="h-10 rounded-lg border border-[rgba(148,163,184,0.14)] bg-[#111A32]/75" />
              <div className="h-10 rounded-lg border border-[#7657F5]/35 bg-[#7657F5]/14" />
              <div className="h-10 rounded-lg border border-[rgba(148,163,184,0.14)] bg-[#111A32]/75" />
            </div>
          </div>
        </div>
      ) : (
        <div className="relative flex h-[calc(100%-41px)] w-full flex-col justify-center overflow-hidden p-5 sm:p-7 transition-transform duration-500 ease-out group-hover:scale-[1.03]">
          <div
            aria-hidden="true"
            className="pointer-events-none absolute -bottom-12 right-0 h-48 w-64 rounded-full bg-[#7657F5]/18 blur-[65px]"
          />
          <div
            aria-hidden="true"
            className="bg-dot-grid pointer-events-none absolute inset-0 opacity-40"
          />

          <div className="relative z-10 mx-auto w-full max-w-[420px] rounded-xl border border-[rgba(148,163,184,0.18)] bg-[#0D1429]/88 p-5 backdrop-blur-sm">
            <div className="flex items-center gap-3">
              <div className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#7657F5]/18 text-[#9A78FF]">
                <GraduationCap className="h-5 w-5" aria-hidden="true" />
              </div>
              <div className="min-w-0">
                <p className="text-[15px] font-bold tracking-tight text-[#F8FAFF] truncate">
                  Nova International Academic
                </p>
                <p className="text-[11.5px] text-[#A4ADC2]">
                  Online Certificate Education Platform
                </p>
              </div>
            </div>

            <div className="mt-5 grid grid-cols-2 gap-3">
              <div className="rounded-lg border border-[rgba(148,163,184,0.14)] bg-[#111A32]/75 p-3">
                <GraduationCap className="mb-2 h-4 w-4 text-[#9A78FF]" aria-hidden="true" />
                <p className="text-[12px] font-semibold text-[#F8FAFF]">Certificate Courses</p>
                <p className="mt-0.5 text-[11px] text-[#78839C]">Structured learning</p>
              </div>
              <div className="rounded-lg border border-[#7657F5]/30 bg-[#7657F5]/10 p-3">
                <ShieldCheck className="mb-2 h-4 w-4 text-[#55D68B]" aria-hidden="true" />
                <p className="text-[12px] font-semibold text-[#F8FAFF]">Credential Check</p>
                <p className="mt-0.5 text-[11px] text-[#78839C]">Public verification</p>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

export function Projects({ config }: ProjectsProps) {
  const { ref, isVisible } = useInView<HTMLDivElement>();

  return (
    <section
      id="projects"
      className="relative bg-[#080D20] py-20 sm:py-24 lg:py-28 border-t border-[rgba(148,163,184,0.08)]"
    >
      <div
        ref={ref}
        className={`mx-auto max-w-[1200px] px-5 sm:px-8 reveal-section ${
          isVisible ? 'is-visible' : ''
        }`}
      >
        <div className="mx-auto max-w-2xl text-center">
          <p className="mb-3 text-[11px] sm:text-xs font-semibold tracking-[0.18em] text-[#9A78FF]">
            {config.eyebrow}
          </p>
          <h2 className="text-[30px] sm:text-[36px] lg:text-[40px] font-bold leading-[1.16] tracking-[-0.025em] text-[#F8FAFF]">
            {config.heading}
          </h2>
          <p className="mt-4 text-[15px] sm:text-[16px] leading-[1.68] text-[#A4ADC2]">
            {config.description}
          </p>
        </div>

        <div className="mt-14 grid grid-cols-1 gap-7 md:grid-cols-2">
          {config.items.map((project) => (
            <article
              key={project.id}
              className="group flex h-full flex-col overflow-hidden rounded-2xl border border-[rgba(148,163,184,0.16)] bg-[#0D1429] transition-all duration-300 hover:-translate-y-1.5 hover:border-[#7657F5]/55 hover:shadow-[0_24px_54px_-22px_rgba(118,87,245,0.34)]"
            >
              <a
                href={project.liveUrl}
                target="_blank"
                rel="noopener noreferrer"
                aria-label={`Open ${project.title} live website`}
                className="block focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-[#9A78FF]"
              >
                <ProjectPreviewCanvas project={project} />
              </a>

              <div className="flex flex-1 flex-col p-6 sm:p-7">
                <div className="mb-2.5 flex items-center justify-between gap-2 text-xs font-medium text-[#78839C]">
                  <span className="font-mono text-[#9A78FF] tabular-nums">
                    Project {project.number}
                  </span>
                  <span>Live Deployment</span>
                </div>

                <h3 className="text-[22px] font-bold tracking-[-0.015em] text-[#F8FAFF]">
                  {project.title}
                </h3>

                <p className="mt-3 text-[15px] leading-[1.68] text-[#A4ADC2]">
                  {project.description}
                </p>

                <p className="mt-3 text-[12px] text-[#78839C]">
                  {project.previewNote}
                </p>

                <div className="mt-auto pt-6">
                  <Button
                    href={project.liveUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    variant="primary"
                    size="md"
                    className="w-full sm:w-auto"
                  >
                    <span>Visit Live Website</span>
                    <ArrowUpRight className="h-4 w-4" aria-hidden="true" />
                  </Button>
                </div>
              </div>
            </article>
          ))}
        </div>
      </div>
    </section>
  );
}
```

---

## `src/components/About.tsx`

```tsx
import { Clock, FolderGit2, UserCheck, MapPin } from 'lucide-react';
import type { PortfolioConfig, StatItem } from '../data/portfolio';
import { useInView } from '../hooks/useInView';

interface AboutProps {
  config: PortfolioConfig['about'];
  country: string;
}

function StatIcon({ type }: { type: StatItem['icon'] }) {
  switch (type) {
    case 'clock':
      return <Clock className="h-5 w-5" aria-hidden="true" />;
    case 'folder':
      return <FolderGit2 className="h-5 w-5" aria-hidden="true" />;
    case 'user':
      return <UserCheck className="h-5 w-5" aria-hidden="true" />;
  }
}

export function About({ config, country }: AboutProps) {
  const { ref, isVisible } = useInView<HTMLDivElement>();

  return (
    <section
      id="about"
      className="relative bg-[#080D20] py-20 sm:py-24 lg:py-28 border-t border-[rgba(148,163,184,0.08)]"
    >
      <div
        ref={ref}
        className={`mx-auto max-w-[1200px] px-5 sm:px-8 reveal-section ${
          isVisible ? 'is-visible' : ''
        }`}
      >
        <div className="grid grid-cols-1 items-center gap-12 lg:grid-cols-12 lg:gap-16">
          {/* Left column: Exact About Me content */}
          <div className="lg:col-span-6">
            <p className="mb-3 text-[11px] sm:text-xs font-semibold tracking-[0.18em] text-[#9A78FF]">
              {config.eyebrow}
            </p>
            <h2 className="text-[30px] sm:text-[36px] lg:text-[40px] font-bold leading-[1.16] tracking-[-0.025em] text-[#F8FAFF]">
              {config.heading}
            </h2>

            <p className="mt-6 text-[15.5px] sm:text-[16.5px] leading-[1.78] text-[#A4ADC2]">
              {config.bodyPrefix}
              <span className="font-semibold text-[#C4ADFF]">{config.bodyHighlightOne}</span>
              {config.bodyMiddle}
              <span className="font-semibold text-[#C4ADFF]">{config.bodyHighlightTwo}</span>
              {config.bodySuffix}
            </p>

            <div className="mt-7 inline-flex items-center gap-2 text-sm font-medium text-[#A4ADC2]">
              <MapPin className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />
              <span>Based in {country}</span>
            </div>
          </div>

          {/* Right column: Honest Experience & Achievement statistics */}
          <div className="lg:col-span-6">
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-5">
              {config.stats.map((stat, idx) => (
                <div
                  key={stat.id}
                  className={`group rounded-2xl border border-[rgba(148,163,184,0.16)] bg-[#0D1429] p-6 sm:p-7 transition-all duration-200 hover:-translate-y-1 hover:border-[#7657F5]/45 hover:bg-[#111A32] ${
                    idx === 0 ? 'sm:col-span-2' : ''
                  }`}
                >
                  <div className="mb-5 flex h-11 w-11 items-center justify-center rounded-xl bg-[#7657F5]/14 text-[#9A78FF] transition-colors duration-200 group-hover:bg-[#7657F5]/22">
                    <StatIcon type={stat.icon} />
                  </div>
                  <p className="text-[28px] sm:text-[34px] font-extrabold leading-tight tracking-[-0.02em] text-[#F8FAFF] tabular-nums">
                    {stat.value}
                  </p>
                  <p className="mt-2 text-sm font-medium text-[#A4ADC2]">{stat.label}</p>
                </div>
              ))}
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

---

## `src/components/Contact.tsx`

```tsx
import { useState, type FormEvent } from 'react';
import {
  MapPin,
  Phone,
  MessageCircle,
  Mail,
  User,
  Send,
  Copy,
  Check,
  AlertCircle,
  Github,
  Linkedin,
  Instagram,
} from 'lucide-react';
import { isValidEmail, type PortfolioConfig, type SocialLinkItem } from '../data/portfolio';
import { useInView } from '../hooks/useInView';
import { Button } from './Button';

interface ContactProps {
  identity: PortfolioConfig['identity'];
  contact: PortfolioConfig['contact'];
  onNotice: (message: string) => void;
}

interface FormValues {
  name: string;
  email: string;
  subject: string;
  message: string;
}

interface FormErrors {
  name?: string;
  email?: string;
  subject?: string;
  message?: string;
}

function SocialIcon({ id }: { id: SocialLinkItem['id'] }) {
  switch (id) {
    case 'github':
      return <Github className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />;
    case 'linkedin':
      return <Linkedin className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />;
    case 'instagram':
      return <Instagram className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />;
  }
}

export function Contact({ identity, contact, onNotice }: ContactProps) {
  const { ref, isVisible } = useInView<HTMLDivElement>();
  const [values, setValues] = useState<FormValues>({
    name: '',
    email: '',
    subject: '',
    message: '',
  });
  const [errors, setErrors] = useState<FormErrors>({});
  const [copied, setCopied] = useState(false);

  const hasValidConfiguredEmail = isValidEmail(contact.email);
  const configuredSocials = contact.socials.filter((item) => item.url.trim().length > 0);

  const validate = (): FormErrors => {
    const next: FormErrors = {};
    if (!values.name.trim()) next.name = 'Please enter your full name.';
    if (!values.email.trim()) {
      next.email = 'Please enter your email address.';
    } else if (!isValidEmail(values.email)) {
      next.email = 'Please enter a valid email address.';
    }
    if (!values.subject.trim()) next.subject = 'Please add a subject.';
    if (values.message.trim().length < 10) {
      next.message = 'Please enter a message (at least 10 characters).';
    }
    return next;
  };

  const buildFormattedMessage = () =>
    [
      `Hello ${identity.fullName},`,
      '',
      `Name: ${values.name.trim()}`,
      `Email: ${values.email.trim()}`,
      `Subject: ${values.subject.trim()}`,
      '',
      values.message.trim(),
    ].join('\n');

  const handleSubmit = (event: FormEvent) => {
    event.preventDefault();
    const validation = validate();
    setErrors(validation);
    if (Object.keys(validation).length > 0) return;

    const encoded = encodeURIComponent(buildFormattedMessage());
    const whatsappLink = `${contact.whatsappUrl}?text=${encoded}`;

    const link = document.createElement('a');
    link.href = whatsappLink;
    link.target = '_blank';
    link.rel = 'noopener noreferrer';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);

    onNotice('Opened WhatsApp with your pre-filled message draft.');
  };

  const handleCopyMessage = async () => {
    const validation = validate();
    setErrors(validation);
    if (Object.keys(validation).length > 0) return;

    try {
      await navigator.clipboard.writeText(buildFormattedMessage());
      setCopied(true);
      onNotice('Message copied to clipboard.');
      window.setTimeout(() => setCopied(false), 2400);
    } catch {
      onNotice('Unable to access clipboard automatically.');
    }
  };

  const inputBase =
    'w-full rounded-xl border bg-[#080D20] px-4 py-3 text-[14.5px] text-[#F8FAFF] placeholder:text-[#78839C] transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF]';

  return (
    <section
      id="contact"
      className="relative bg-[#050816] py-20 sm:py-24 lg:py-28 border-t border-[rgba(148,163,184,0.08)]"
    >
      <div
        aria-hidden="true"
        className="pointer-events-none absolute right-0 bottom-0 h-[420px] w-[420px] rounded-full bg-[#7657F5]/10 blur-[130px]"
      />

      <div
        ref={ref}
        className={`relative mx-auto max-w-[1200px] px-5 sm:px-8 reveal-section ${
          isVisible ? 'is-visible' : ''
        }`}
      >
        <div className="grid grid-cols-1 gap-10 lg:grid-cols-12 lg:items-start lg:gap-10">
          {/* Left column: Let's Connect & Direct Contact Info */}
          <div className="lg:col-span-5">
            <p className="mb-3 text-[11px] sm:text-xs font-semibold tracking-[0.18em] text-[#9A78FF]">
              {contact.eyebrow}
            </p>
            <h2 className="text-[30px] sm:text-[36px] lg:text-[40px] font-bold leading-[1.15] tracking-[-0.025em] text-[#F8FAFF]">
              {contact.heading}
            </h2>
            <p className="mt-4 text-[15px] sm:text-[16px] leading-[1.7] text-[#A4ADC2]">
              {contact.description}
            </p>

            <div className="mt-8 rounded-2xl border border-[rgba(148,163,184,0.16)] bg-[#0D1429] p-6 space-y-4">
              <p className="text-xs font-semibold tracking-[0.16em] text-[#9A78FF]">
                LET&apos;S CONNECT
              </p>

              <div className="flex items-center gap-3.5 text-[14.5px] text-[#E4E9F7]">
                <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#7657F5]/14 text-[#9A78FF]">
                  <User className="h-4 w-4" aria-hidden="true" />
                </span>
                <div>
                  <p className="text-xs text-[#78839C]">Name</p>
                  <p className="font-semibold text-[#F8FAFF]">{identity.fullName}</p>
                </div>
              </div>

              <div className="flex items-center gap-3.5 text-[14.5px] text-[#E4E9F7]">
                <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#7657F5]/14 text-[#9A78FF]">
                  <MapPin className="h-4 w-4" aria-hidden="true" />
                </span>
                <div>
                  <p className="text-xs text-[#78839C]">Country</p>
                  <p className="font-semibold text-[#F8FAFF]">{identity.country}</p>
                </div>
              </div>

              <div className="flex items-center gap-3.5 text-[14.5px] text-[#E4E9F7]">
                <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#7657F5]/14 text-[#9A78FF]">
                  <Phone className="h-4 w-4" aria-hidden="true" />
                </span>
                <div>
                  <p className="text-xs text-[#78839C]">Phone / WhatsApp</p>
                  <a
                    href={`tel:${contact.phoneDisplay.replace(/\s+/g, '')}`}
                    className="font-semibold text-[#F8FAFF] hover:text-[#9A78FF] transition-colors tabular-nums"
                  >
                    {contact.phoneDisplay}
                  </a>
                </div>
              </div>

              {hasValidConfiguredEmail ? (
                <div className="flex items-center gap-3.5 text-[14.5px] text-[#E4E9F7]">
                  <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#7657F5]/14 text-[#9A78FF]">
                    <Mail className="h-4 w-4" aria-hidden="true" />
                  </span>
                  <div className="min-w-0">
                    <p className="text-xs text-[#78839C]">Email</p>
                    <a
                      href={`mailto:${contact.email}`}
                      className="font-semibold text-[#F8FAFF] hover:text-[#9A78FF] transition-colors break-all"
                    >
                      {contact.email}
                    </a>
                  </div>
                </div>
              ) : (
                <div className="flex items-start gap-3.5 text-[13.5px] text-[#A4ADC2] pt-2 border-t border-[rgba(148,163,184,0.12)]">
                  <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#111A32] text-[#78839C]">
                    <Mail className="h-4 w-4" aria-hidden="true" />
                  </span>
                  <div>
                    <p className="text-xs font-medium text-[#78839C]">Email</p>
                    <p className="mt-0.5 leading-snug text-[#A4ADC2]">
                      Direct email link is paused until a valid email address with{' '}
                      <span className="font-mono text-[#F8FAFF]">@</span> is added in{' '}
                      <span className="font-mono text-[#C4ADFF]">src/data/portfolio.ts</span>.
                    </p>
                  </div>
                </div>
              )}

              <div className="pt-2">
                <Button
                  href={contact.whatsappUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  variant="primary"
                  size="lg"
                  className="w-full"
                >
                  <MessageCircle className="h-4 w-4" aria-hidden="true" />
                  <span>Contact Me on WhatsApp</span>
                </Button>
              </div>

              {configuredSocials.length > 0 && (
                <div className="pt-4 border-t border-[rgba(148,163,184,0.12)] flex flex-wrap gap-2.5">
                  {configuredSocials.map((social) => (
                    <a
                      key={social.id}
                      href={social.url}
                      target="_blank"
                      rel="noopener noreferrer"
                      className="inline-flex min-h-[40px] items-center gap-2 rounded-xl border border-[rgba(148,163,184,0.16)] bg-[#111A32]/70 px-3.5 text-[13px] font-medium text-[#A4ADC2] transition-colors hover:border-[#7657F5]/50 hover:text-[#F8FAFF]"
                    >
                      <SocialIcon id={social.id} />
                      <span>{social.label}</span>
                    </a>
                  ))}
                </div>
              )}
            </div>
          </div>

          {/* Right column: Validated contact form with honest WhatsApp fallback */}
          <div className="lg:col-span-7">
            <form
              onSubmit={handleSubmit}
              noValidate
              className="rounded-2xl border border-[rgba(148,163,184,0.16)] bg-[#0D1429] p-6 sm:p-8 space-y-5"
            >
              <div>
                <h3 className="text-[20px] font-bold text-[#F8FAFF]">Send a Message</h3>
                <p className="mt-1.5 text-[13.5px] leading-[1.6] text-[#A4ADC2]">
                  This static website does not have an email backend configured yet. Clicking{' '}
                  <span className="font-medium text-[#F8FAFF]">Send Message</span> prepares your
                  inquiry directly in WhatsApp so it reaches me immediately.
                </p>
              </div>

              <div className="grid grid-cols-1 gap-4 sm:grid-cols-2">
                <div>
                  <label htmlFor="contact-name" className="mb-1.5 block text-[13px] font-medium text-[#E4E9F7]">
                    Full Name
                  </label>
                  <input
                    id="contact-name"
                    type="text"
                    autoComplete="name"
                    value={values.name}
                    onChange={(e) => {
                      setValues((prev) => ({ ...prev, name: e.target.value }));
                      if (errors.name) setErrors((prev) => ({ ...prev, name: undefined }));
                    }}
                    placeholder="Enter your full name"
                    className={`${inputBase} ${
                      errors.name ? 'border-rose-400/70' : 'border-[rgba(148,163,184,0.18)]'
                    }`}
                  />
                  {errors.name && (
                    <p className="mt-1.5 flex items-center gap-1 text-xs text-rose-300">
                      <AlertCircle className="h-3.5 w-3.5 shrink-0" aria-hidden="true" />
                      <span>{errors.name}</span>
                    </p>
                  )}
                </div>

                <div>
                  <label htmlFor="contact-email" className="mb-1.5 block text-[13px] font-medium text-[#E4E9F7]">
                    Email Address
                  </label>
                  <input
                    id="contact-email"
                    type="email"
                    autoComplete="email"
                    value={values.email}
                    onChange={(e) => {
                      setValues((prev) => ({ ...prev, email: e.target.value }));
                      if (errors.email) setErrors((prev) => ({ ...prev, email: undefined }));
                    }}
                    placeholder="you@example.com"
                    className={`${inputBase} ${
                      errors.email ? 'border-rose-400/70' : 'border-[rgba(148,163,184,0.18)]'
                    }`}
                  />
                  {errors.email && (
                    <p className="mt-1.5 flex items-center gap-1 text-xs text-rose-300">
                      <AlertCircle className="h-3.5 w-3.5 shrink-0" aria-hidden="true" />
                      <span>{errors.email}</span>
                    </p>
                  )}
                </div>
              </div>

              <div>
                <label htmlFor="contact-subject" className="mb-1.5 block text-[13px] font-medium text-[#E4E9F7]">
                  Subject
                </label>
                <input
                  id="contact-subject"
                  type="text"
                  value={values.subject}
                  onChange={(e) => {
                    setValues((prev) => ({ ...prev, subject: e.target.value }));
                    if (errors.subject) setErrors((prev) => ({ ...prev, subject: undefined }));
                  }}
                  placeholder="Website development or graphic design"
                  className={`${inputBase} ${
                    errors.subject ? 'border-rose-400/70' : 'border-[rgba(148,163,184,0.18)]'
                  }`}
                />
                {errors.subject && (
                  <p className="mt-1.5 flex items-center gap-1 text-xs text-rose-300">
                    <AlertCircle className="h-3.5 w-3.5 shrink-0" aria-hidden="true" />
                    <span>{errors.subject}</span>
                  </p>
                )}
              </div>

              <div>
                <label htmlFor="contact-message" className="mb-1.5 block text-[13px] font-medium text-[#E4E9F7]">
                  Message
                </label>
                <textarea
                  id="contact-message"
                  rows={5}
                  value={values.message}
                  onChange={(e) => {
                    setValues((prev) => ({ ...prev, message: e.target.value }));
                    if (errors.message) setErrors((prev) => ({ ...prev, message: undefined }));
                  }}
                  placeholder="Write your project details or question here..."
                  className={`${inputBase} resize-y ${
                    errors.message ? 'border-rose-400/70' : 'border-[rgba(148,163,184,0.18)]'
                  }`}
                />
                {errors.message && (
                  <p className="mt-1.5 flex items-center gap-1 text-xs text-rose-300">
                    <AlertCircle className="h-3.5 w-3.5 shrink-0" aria-hidden="true" />
                    <span>{errors.message}</span>
                  </p>
                )}
              </div>

              <div className="flex flex-col sm:flex-row gap-3 pt-1">
                <Button type="submit" variant="primary" size="lg" className="flex-1">
                  <Send className="h-4 w-4" aria-hidden="true" />
                  <span>Send Message</span>
                </Button>
                <Button type="button" variant="secondary" size="lg" onClick={handleCopyMessage}>
                  {copied ? (
                    <Check className="h-4 w-4 text-[#55D68B]" aria-hidden="true" />
                  ) : (
                    <Copy className="h-4 w-4 text-[#9A78FF]" aria-hidden="true" />
                  )}
                  <span>{copied ? 'Copied' : 'Copy Message'}</span>
                </Button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>
  );
}
```

---

## `README.md`

```markdown
# Muhammad Khuaima — Portfolio Website

A responsive dark-themed personal portfolio website for **Muhammad Khuaima (M. Khuaima)**, Web Developer & Graphic Designer from Pakistan. Built with **React**, **Vite**, **TypeScript**, **Tailwind CSS**, and **Lucide React**, configured for static deployment on **Hostinger**.

## 1. Install Dependencies

```bash
npm install
```

## 2. Run Locally

```bash
npm run dev
```

## 3. Customize Personal Information

All personal information lives in a single configuration file:

```
src/data/portfolio.ts
```

You can edit:

- **Name, title, country, and intro copy** (`identity` & `about`)
- **Email address** (`contact.email`) — the supplied value (`m.khuzaima240.gmail.com`) is missing `@`, so direct `mailto:` links remain disabled until you replace it with a valid email address
- **Phone / WhatsApp number** (`contact.phoneDisplay` and `contact.whatsappUrl`)
- **Skills & optional percentages** (`skills.items`) — add a numeric `level` (0–100) only when you want a progress bar displayed
- **Projects & live URLs** (`projects.items`)
- **Social media links** (`contact.socials`) — add your real GitHub, LinkedIn, or Instagram URLs when ready; empty or omitted links are not displayed

## 4. Contact Form Behavior

Because this is a static website with no backend server configured, the contact form validates all fields and opens a pre-filled **WhatsApp** draft addressed to `+92 319 8115410` (with a **Copy Message** button alongside it). You can connect a form service later if you want automated email delivery.

## 5. Build for Production

```bash
npm run build
```

Vite builds the complete deployable site into the `dist/` directory using relative asset paths (`base: './'`).

## 6. Deploy to Hostinger

1. Run `npm run build`.
2. Open **Hostinger hPanel** → **Files** → **File Manager**.
3. Open your domain's `public_html/` folder.
4. Upload all files inside `dist/` (including `index.html`, `assets/`, `favicon.svg`, and `.htaccess`) into `public_html/`.
5. Open your domain in a browser to verify everything loads cleanly.
```

---

## `src/components/Footer.tsx`

```tsx
import { Phone, MapPin } from 'lucide-react';
import type { PortfolioConfig } from '../data/portfolio';
import { NAV_LINKS } from './Navbar';
import { BrandMark } from './TechIcons';

interface FooterProps {
  config: PortfolioConfig;
}

export function Footer({ config }: FooterProps) {
  const { identity, contact } = config;

  return (
    <footer className="border-t border-[rgba(148,163,184,0.14)] bg-[#050816]">
      <div className="mx-auto max-w-[1200px] px-5 py-12 sm:px-8">
        <div className="flex flex-col gap-8 md:flex-row md:items-start md:justify-between">
          <div>
            <a
              href="#home"
              className="inline-flex items-center gap-2.5 text-[16px] font-bold tracking-tight text-[#F8FAFF] w-fit focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] rounded-lg"
            >
              <BrandMark monogram={identity.monogram} className="h-8 w-8" />
              <span>{identity.fullName}</span>
            </a>
            <p className="mt-2.5 text-[13.5px] text-[#A4ADC2]">{identity.title}</p>
          </div>

          <nav aria-label="Footer Navigation" className="flex flex-wrap items-center gap-x-6 gap-y-2.5">
            {NAV_LINKS.map((link) => (
              <a
                key={link.id}
                href={`#${link.id}`}
                className="text-[13.5px] font-medium text-[#A4ADC2] transition-colors hover:text-[#F8FAFF] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#9A78FF] rounded"
              >
                {link.label}
              </a>
            ))}
          </nav>

          <div className="flex flex-col gap-2 text-[13.5px] text-[#A4ADC2]">
            <a
              href={contact.whatsappUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="inline-flex items-center gap-2 transition-colors hover:text-[#F8FAFF] tabular-nums"
            >
              <Phone className="h-4 w-4 text-[#9A78FF] shrink-0" aria-hidden="true" />
              <span>{contact.phoneDisplay}</span>
            </a>
            <div className="inline-flex items-center gap-2">
              <MapPin className="h-4 w-4 text-[#9A78FF] shrink-0" aria-hidden="true" />
              <span>Country: {identity.country}</span>
            </div>
          </div>
        </div>

        <div className="mt-8 border-t border-[rgba(148,163,184,0.1)] pt-6 text-[13px] text-[#78839C]">
          <p>© {identity.copyrightYear} {identity.fullName}. All Rights Reserved.</p>
        </div>
      </div>
    </footer>
  );
}
```

---

## `vite.config.ts`

```ts
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';

export default defineConfig(() => {
  return {
    base: './',
    plugins: [
      react(),
      tailwindcss(),
      // Copies src/assets into dist/ so root-relative URLs like
      // "/src/assets/images/..." (e.g. generate_image output) still resolve
      // in production builds. Do not remove.
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    // Pre-bundle pre-installed React hook libraries at boot so lazy discovery
    // with HMR disabled cannot split React across mismatched .vite/deps hashes.
    optimizeDeps: {
      include: ['react', 'react-dom', 'react-dom/client', 'lucide-react'],
    },
    resolve: {
      dedupe: ['react', 'react-dom'],
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modify—file watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
      // Disable file watching when DISABLE_HMR is true to save CPU during agent edits.
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
    },
  };
});
```

---

