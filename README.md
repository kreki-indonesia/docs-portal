# KREKI Documentation Portal

**Public Documentation Website for KREKI Platform**

---

## Overview

This repository contains the source code and content for KREKI's public documentation portal. It provides comprehensive documentation for developers, partners, volunteers, and the general public.

## Visibility

**PUBLIC** - This repository and the deployed documentation website are publicly accessible.

## Documentation Website

**Live URL**: https://docs.kreki.id

## Technology Stack

### Static Site Generator

- **Framework**: Docusaurus 3
- **Language**: Markdown (MDX)
- **React**: For interactive components
- **Deployment**: Vercel / Netlify / GitHub Pages

### Styling

- **Framework**: Tailwind CSS + Infima (Docusaurus default)
- **Theme**: Custom KREKI branding
- **Icons**: Lucide React

### Search

- **Provider**: Algolia DocSearch
- **Indexing**: Automatic on deployment

## Getting Started

### Prerequisites

```bash
# Required software
Node.js >= 18.0.0
npm >= 9.0.0
```

### Local Development

```bash
# Clone repository
git clone https://github.com/kreki-indonesia/docs-portal.git
cd docs-portal

# Install dependencies
npm install

# Start development server
npm run start

# Open browser
open http://localhost:3000
```

### Build for Production

```bash
# Build static site
npm run build

# Test production build locally
npm run serve

# Output will be in /build directory
```

## Repository Structure

```
docs-portal/
├── docs/                          # Documentation content
│   ├── intro/                     # Introduction
│   │   ├── about.md              # About KREKI
│   │   ├── mission.md            # Mission & vision
│   │   └── history.md            # KREKI history
│   ├── getting-started/           # Getting Started guides
│   │   ├── volunteers.md         # For volunteers
│   │   ├── partners.md           # For partners
│   │   └── developers.md         # For developers
│   ├── platform/                  # Platform documentation
│   │   ├── overview.md           # Platform overview
│   │   ├── mobile-app.md         # HELP 119 mobile
│   │   ├── backend-api.md        # Backend services
│   │   └── architecture.md       # System architecture
│   ├── integration/               # Integration guides
│   │   ├── overview.md           # Integration options
│   │   ├── api-reference.md      # API reference
│   │   ├── fhir-guide.md         # FHIR integration
│   │   └── satusehat.md          # SATUSEHAT integration
│   ├── certification/             # Certification programs
│   │   ├── overview.md           # Certification overview
│   │   ├── bhd.md                # BHD certification
│   │   ├── acls.md               # ACLS certification
│   │   └── instructor.md         # Instructor certification
│   ├── standards/                 # Standards & frameworks
│   │   ├── ea-framework.md       # Enterprise architecture
│   │   ├── api-specs.md          # API specifications
│   │   ├── security.md           # Security framework
│   │   └── fhir-profiles.md      # FHIR profiles
│   ├── community/                 # Community resources
│   │   ├── contribute.md         # How to contribute
│   │   ├── governance.md         # Governance structure
│   │   └── contact.md            # Contact information
│   └── help/                      # Help & support
│       ├── faq.md                # Frequently asked questions
│       ├── troubleshooting.md    # Troubleshooting guides
│       └── support.md            # Support channels
├── blog/                          # Blog posts (optional)
│   ├── 2025-01-09-welcome.md
│   └── 2025-01-10-new-feature.md
├── src/                           # React components & custom code
│   ├── components/                # Custom components
│   │   ├── HomepageFeatures.js   # Homepage features
│   │   ├── ApiExample.js         # API code examples
│   │   └── VideoEmbed.js         # Video embed component
│   ├── theme/                     # Docusaurus theme overrides
│   │   ├── Footer.js             # Custom footer
│   │   └── Navbar.js             # Custom navbar
│   └── css/                       # Custom styles
│       └── custom.css            # Custom CSS
├── static/                        # Static assets
│   ├── img/                       # Images
│   │   ├── logo/
│   │   ├── screenshots/
│   │   └── diagrams/
│   ├── files/                     # Downloadable files
│   │   ├── guides/
│   │   └── templates/
│   └── videos/                    # Embedded videos
├── sidebars.js                    # Sidebar configuration
├── docusaurus.config.js           # Docusaurus configuration
└── package.json                   # Dependencies and scripts
```

## Documentation Sections

### 1. Introduction

**Target Audience**: General public, new visitors

**Content**:
- What is KREKI?
- Mission and vision
- History and milestones
- Team and organization
- Impact and statistics

### 2. Getting Started

**Target Audience**: New users, partners, developers

**Content**:
- **For Volunteers**: How to join, certification process
- **For Partners**: Partnership options, licensing
- **For Developers**: API access, SDK, integration guides

### 3. Platform Documentation

**Target Audience**: Technical users, developers

**Content**:
- Platform overview
- Mobile app (HELP 119)
- Backend services (microservices)
- System architecture
- API reference
- Deployment options

### 4. Integration Guides

**Target Audience**: Partner developers, integrators

**Content**:
- Integration options (SaaS, self-hosted)
- API reference with examples
- FHIR integration guide
- SATUSEHAT integration
- SDK documentation
- Webhooks and callbacks

### 5. Certification Programs

**Target Audience**: Volunteers, instructors, training orgs

**Content**:
- Certification overview
- BHD (Basic Life Support) certification
- ACLS (Advanced Cardiac Life Support) certification
- Instructor certification
- Training organization accreditation
- Renewal requirements

### 6. Standards & Frameworks

**Target Audience**: Architects, standards adopters

**Content**:
- KREKI Enterprise Architecture framework
- API specifications
- Security framework
- FHIR implementation guides
- Best practices

### 7. Community

**Target Audience**: Contributors, partners

**Content**:
- How to contribute
- Governance structure
- Steering committee
- Technical committee
- Events and workshops

### 8. Help & Support

**Target Audience**: All users

**Content**:
- Frequently asked questions
- Troubleshooting guides
- Support channels
- Status page
- Contact information

## Content Guidelines

### Writing Style

**Principles**:
1. **Clear and Concise**: Use simple language, avoid jargon
2. **User-Centric**: Focus on what users need to know
3. **Action-Oriented**: Provide actionable guidance
4. **Up-to-Date**: Keep content current
5. **Accessible**: Use plain language, explain technical terms

### Markdown Guidelines

```markdown
# Heading 1 (Page title)

## Heading 2 (Major section)

### Heading 3 (Subsection)

#### Heading 4 (Detail level)

**Bold text** for emphasis

*Italic text* for subtle emphasis

`Inline code` for code terms

```
Code blocks
```

| Tables | Are | Supported |
|--------|-----|-----------|
| Use    | for | tabular    |
| data    |     |           |

- Bullet points
- For lists
- Of items

1. Numbered lists
2. For sequential steps
3. Or procedures

> Blockquotes for important notes

---

Horizontal dividers for sections
```

### Code Examples

```javascript
// Always include language identifier
const response = await fetch('https://api.kreki.id/v1/emergencies', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    type: 'cardiac_arrest',
    location: { latitude: -6.2088, longitude: 106.8456 }
  })
});
```

### Images and Diagrams

```markdown
![Alt text](/img/screenshots/mobile-app.png)

*Figure 1: HELP 119 mobile app main screen*
```

### Callouts

Use built-in Docusaurus admonitions:

```markdown
:::note
Helpful information for the user
:::

:::tip
Pro tip for better usage
:::

:::important
Important information to pay attention to
:::

:::warning
Warning about potential issues
:::

:::caution
Caution about dangerous actions
:::
```

## Configuration

### Docusaurus Config

```javascript
// docusaurus.config.js
module.exports = {
  title: 'KREKI Documentation',
  tagline: 'National Emergency Response Platform Documentation',
  url: 'https://docs.kreki.id',
  baseUrl: '/',

  organizationName: 'kreki-indonesia',
  projectName: 'docs-portal',

  i18n: {
    defaultLocale: 'id',
    locales: ['id', 'en'],
  },

  themeConfig: {
    navbar: {
      title: 'KREKI Docs',
      logo: {
        alt: 'KREKI Logo',
        src: 'img/logo.svg',
      },
      items: [
        {to: '/intro/about', label: 'About', position: 'left'},
        {to: '/getting-started/volunteers', label: 'Getting Started', position: 'left'},
        {to: '/platform/overview', label: 'Platform', position: 'left'},
        {to: '/integration/overview', label: 'Integration', position: 'left'},
        {
          href: 'https://github.com/kreki-indonesia/docs-portal',
          label: 'GitHub',
          position: 'right',
        },
      ],
    },
    footer: {
      style: 'dark',
      links: [
        {
          title: 'Documentation',
          items: [
            {label: 'Introduction', to: '/intro/about'},
            {label: 'Getting Started', to: '/getting-started/volunteers'},
          ],
        },
        {
          title: 'Community',
          items: [
            {label: 'Contributing', to: '/community/contribute'},
            {label: 'Contact', to: '/community/contact'},
          ],
        },
        {
          title: 'More',
          items: [
            {label: 'GitHub', href: 'https://github.com/kreki-indonesia'},
            {label: 'Blog', to: '/blog'},
          ],
        },
      ],
      copyright: `Copyright © ${new Date().getFullYear()} KREKI. Built with Docusaurus.`,
    },
    prism: {
      theme: require('prism-react-renderer/themes/dark'),
      additionalLanguages: ['bash', 'java', 'python'],
    },
    algolia: {
      appId: 'YOUR_APP_ID',
      apiKey: 'YOUR_API_KEY',
      indexName: 'kreki',
      contextualSearch: true,
    },
  },
  presets: [
    [
      '@docusaurus/preset-classic',
      {
        docs: {
          sidebarPath: require.resolve('./sidebars.js'),
          editUrl: 'https://github.com/kreki-indonesia/docs-portal/edit/main/',
        },
        blog: {
          showReadingTime: true,
        },
        theme: {
          customCss: require.resolve('./src/css/custom.css'),
        },
      },
    ],
  ],
};
```

### Sidebar Configuration

```javascript
// sidebars.js
module.exports = {
  docs: [
    'intro/about',
    'intro/mission',
    {
      type: 'category',
      label: 'Getting Started',
      items: [
        'getting-started/volunteers',
        'getting-started/partners',
        'getting-started/developers',
      ],
    },
    {
      type: 'category',
      label: 'Platform',
      items: [
        'platform/overview',
        'platform/mobile-app',
        'platform/backend-api',
        'platform/architecture',
      ],
    },
    // ... more categories
  ],
};
```

## Deployment

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

### Deploy to GitHub Pages

```bash
# Build and deploy
npm run deploy

# Or manually
npm run build
# Push /build directory to gh-pages branch
```

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy Documentation

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm install
      - run: npm run build
      - uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          working-directory: ./
```

## SEO Optimization

### Meta Tags

```markdown
---
title: Page Title
description: Page description for SEO
keywords: keyword1, keyword2, keyword3
image: /img/og-image.png
---

# Page Content
```

### Sitemap

Automatically generated by Docusaurus at:
```
https://docs.kreki.id/sitemap.xml
```

## Analytics

### Visitor Analytics

Configure in `docusaurus.config.js`:

```javascript
themeConfig: {
    gtag: {
      trackingID: 'G-XXXXXXXXXX',
      anonymizeIP: true,
    },
  },
}
```

## Documentation Workflows

### Adding New Content

1. Create new markdown file in appropriate `docs/` subdirectory
2. Add front matter (title, description)
3. Write content following guidelines
4. Add to `sidebars.js` if needed
5. Test locally: `npm run start`
6. Commit and push
7. Auto-deploy on merge to main

### Updating Content

1. Edit existing markdown file
2. Update `last_update` metadata
3. Test locally
4. Submit PR with summary of changes

### Review Process

1. **Draft**: Create draft PR
2. **Review**: Technical review
3. **Edit**: Make revisions
4. **Approve**: Merge to main
5. **Deploy**: Automatic deployment

## Support

### For Documentation Maintainers

- **Documentation Team**: docs@kreki.or.id
- **Technical Writers**: techwriters@kreki.or.id

### For Users

- **Help Center**: https://help.kreki.id
- **Email**: support@kreki.or.id
- **GitHub Issues**: https://github.com/kreki-indonesia/docs-portal/issues

## Contributing

We welcome documentation improvements!

### How to Contribute

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Submit a Pull Request

### Contribution Guidelines

- Follow writing style guidelines
- Test locally before submitting
- Include screenshots/diagrams where helpful
- Update related documentation
- Add to changelog if significant

## License

```
Creative Commons Attribution 4.0 International (CC BY 4.0)

Copyright (c) 2025 Komunitas Relawan Emergensi Kesehatan Indonesia (KREKI)

You are free to:
- Share — copy and redistribute the material in any medium or format
- Adapt — remix, transform, and build upon the material

Under the following terms:
- Attribution — You must give appropriate credit to KREKI, provide a link to
  the license, and indicate if changes were made.

To view a copy of this license, visit:
http://creativecommons.org/licenses/by/4.0/
```

---

**Documentation Portal**: https://docs.kreki.id

**Repository**: https://github.com/kreki-indonesia/docs-portal

**Maintainers**: docs@kreki.or.id
