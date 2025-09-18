# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docusaurus v3 website project for creating a blog/documentation site. It uses TypeScript and React.

## Development Commands

### Package Manager
This project uses npm (package-lock.json present), though the README mentions yarn. Use npm commands:

- `npm install` - Install dependencies
- `npm start` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run serve` - Serve production build locally
- `npm run typecheck` - Run TypeScript type checking
- `npm run clear` - Clear Docusaurus cache

### Docusaurus-Specific Commands
- `npm run swizzle` - Override Docusaurus components
- `npm run write-translations` - Generate translation files
- `npm run write-heading-ids` - Add heading IDs to markdown
- `npm run deploy` - Deploy to GitHub Pages

## Architecture

### Key Configuration Files
- `docusaurus.config.ts` - Main Docusaurus configuration with site metadata, theme, and plugin settings
- `sidebars.ts` - Documentation sidebar configuration (currently auto-generated from docs folder)
- `package.json` - Scripts and dependencies
- `tsconfig.json` - TypeScript configuration extending @docusaurus/tsconfig

### Directory Structure
- `src/` - Custom React components and pages
  - `src/pages/` - Custom pages (index.tsx, markdown-page.md)
  - `src/components/` - Reusable React components
  - `src/css/` - Custom CSS styles
- `docs/` - Documentation content (Markdown files)
- `blog/` - Blog posts with authors.yml and tags.yml configuration
- `static/` - Static assets served at site root
- `.docusaurus/` - Generated build artifacts (excluded from version control)

### Content Management
- Documentation pages are auto-generated from the `docs/` folder structure
- Blog posts support MDX format and include author/tag metadata
- Custom pages can be created in `src/pages/`
- Static assets go in `static/` and are copied to build root

### Styling and Theming
- Uses CSS modules for component styling
- Prism themes configured for code syntax highlighting (GitHub light, Dracula dark)
- Custom CSS in `src/css/custom.css`
- Theme configuration in docusaurus.config.ts themeConfig section