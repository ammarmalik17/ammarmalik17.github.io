# Project Structure Visualization

```
ammarmalik17.github.io/
├── index.html          # Home page
├── about.html          # About page
├── projects.html       # Projects page
├── contact.html        # Contact page
├── 404.html            # Error page
├── README.md           # Project documentation
├── DEPLOYMENT.md       # Deployment instructions
├── VISUALIZATION.md    # This file
├── robots.txt          # SEO instructions for crawlers
├── sitemap.xml         # SEO sitemap
├── .gitattributes      # Git line ending configuration
├── .gitignore          # Git ignored files
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   └── contact.js      # Contact form script
├── images/
│   └── favicon.ico     # Website icon
└── .git/               # Git repository folder
```

## Page Relationships

```
                    HOME (index.html)
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
    ABOUT             PROJECTS          CONTACT
  (about.html)      (projects.html)   (contact.html)
        │                │                │
        ▼                ▼                ▼
     404.html         404.html         404.html
```

## Navigation Flow

```
User Navigation Options:
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  HOME ──► ABOUT ──► PROJECTS ──► CONTACT ──► HOME           │
│   │         │         │          │          ▲               │
│   └─────────┴─────────┴──────────┴──────────┘               │
│                                                             │
│  Direct URL Access:                                         │
│  • https://ammarmalik17.github.io/                          │
│  • https://ammarmalik17.github.io/about.html                │
│  • https://ammarmalik17.github.io/projects.html             │
│  • https://ammarmalik17.github.io/contact.html              │
│  • https://ammarmalik17.github.io/404.html                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Technical Architecture

```
FRONTEND ARCHITECTURE:

┌─────────────────────────────────────────────────────────────┐
│                        BROWSER                              │
├─────────────────────────────────────────────────────────────┤
│  HTML5 SEMANTIC STRUCTURE                                   │
│  • Header, Nav, Main, Section, Footer                       │
│  • Proper heading hierarchy (H1, H2, H3)                    │
│  • ARIA attributes for accessibility                        │
├─────────────────────────────────────────────────────────────┤
│  CSS3 STYLING                                               │
│  • Responsive Grid & Flexbox Layouts                        │
│  • Mobile-first design approach                             │
│  • CSS Variables for consistent theming                     │
│  • Smooth transitions and animations                        │
├─────────────────────────────────────────────────────────────┤
│  JAVASCRIPT FUNCTIONALITY                                   │
│  • Form validation                                          │
│  • Event handling                                           │
│  • DOM manipulation                                         │
└─────────────────────────────────────────────────────────────┘
```

## Responsive Breakpoints

```
DESKTOP VIEW (>1024px):
┌─────────────────────────────────────────────────────────────┐
│  [LOGO] HOME ABOUT PROJECTS CONTACT                         │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    HERO CONTENT                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│  ┌───────┐  ┌───────┐  ┌───────┐                           │
│  │ COL 1 │  │ COL 2 │  │ COL 3 │                           │
│  └───────┘  └───────┘  └───────┘                           │
└─────────────────────────────────────────────────────────────┘

TABLET VIEW (768px - 1024px):
┌─────────────────────────────────────────────────────────────┐
│  [MENU]                                                     │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    HERO CONTENT                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │     COLUMN 1     │  │     COLUMN 2     │                │
│  └──────────────────┘  └──────────────────┘                │
└─────────────────────────────────────────────────────────────┘

MOBILE VIEW (<768px):
┌─────────────────────────────────────────────────────────────┐
│  [MENU]                                                     │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    HERO CONTENT                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      COLUMN 1                         │  │
│  └─────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      COLUMN 2                         │  │
│  └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```