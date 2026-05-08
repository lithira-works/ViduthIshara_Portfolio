# Viduth Ishara Portfolio

A modern, premium personal portfolio built with Next.js, TypeScript, and Tailwind CSS to showcase projects, publications, technical strengths, and contact information in a polished, performance-focused experience.

## Tech Stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS
- Framer Motion
- Lucide React

## Highlights

- Premium responsive design with smooth UI animations
- Structured sections for projects, skills, enterprise case studies, and publications
- SEO-ready layout and metadata configuration
- Reusable component architecture for easy content updates

## Getting Started

### 1) Install Dependencies

```bash
npm install
```

### 2) Run Development Server

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

## Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Run production build
npm run lint     # Run lint checks
```

## Project Structure

```text
app/                 # App Router pages and global styling
components/          # Reusable UI sections and feature blocks
data/                # Static structured project data
lib/                 # Shared utility helpers
public/              # Static assets
```

## Customization Guide

- Update hero and personal intro content in `components/Hero.tsx` and `components/About.tsx`
- Edit featured work details in `components/FeaturedProjects.tsx` and `data/projects.ts`
- Adjust skill categories in `components/Skills.tsx`
- Update contact details in `components/Contact.tsx`
- Tune theme and design tokens in `tailwind.config.ts` and `app/globals.css`

## Deployment

This project is ready to deploy on Vercel or any platform that supports Next.js applications.

Recommended flow:

1. Push to GitHub
2. Import repository into Vercel
3. Configure environment variables (if needed)
4. Deploy

## License

This project is intended for personal portfolio use.
