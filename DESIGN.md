# StockFlow V2 design and UI architecture

The existing Next.js boilerplate responsive foundation remains the implementation base. Product styling and components follow:
- [Design system / tokens](docs/design/DESIGN-SYSTEM.md)
- [Component architecture](docs/design/COMPONENT-ARCHITECTURE.md)
- [Component reuse inventory](docs/design/COMPONENT-INVENTORY.md)
- [Professional financial UI/UX quality contract](docs/design/UX-QUALITY.md)
- [Font evaluation](docs/design/FONT-EVALUATION.md)
- [Semantic HTML / accessibility](docs/seo/SEMANTIC-HTML.md)
- [Decisions](docs/migration/DECISIONS.md)

## Existing foundation to retain
Use container mx-auto px-page-gutter for consistent page gutter (1rem base, 1.5rem tablet, 2rem desktop), py-section/gap-section and p-panel. Existing h-control / touch target, viewport-dialog, radius, theme and Tailwind merge conventions are retained. Use container queries for slot-dependent layout and min-w-0 on flex/grid children. Scoped table scrolling, fluid chart with fixed aspect/height, wrapping translations. Existing size variants, native labels, accessible icon names and focus states. Do not edit generated ui primitives for product behavior; compose app-owned wrappers.

## Product rules
Server-first meaningful content, approved Light/Dark/System appearance and evolved StockFlow green identity (D01). Both themes are first-class; no dark-only assumptions. The final font pair remains pending evidence and owner approval (D01-F). No ad hoc colors or type scale; no component duplication; separate display, interaction and domain logic. Use actual semantic HTML tag for meaning, not CSS appearance. One main, one page h1, logical headings, anchors for navigation and buttons for actions. Native tables for tabular finance. Every new presentational/reusable UI component has an appropriate Storybook story, typed props and tested states; purely non-visual components or async RSCs use route tests or a separate presentational story, with justified N/A for a standalone story. Do not force a client boundary solely for Storybook. Review both themes, System resolution, both locales, 320/375/390/768/1440px, landscape where relevant, keyboard, touch, zoom, contrast and reduced motion; no console or hydration errors. Do not represent a spec as implemented CSS.
