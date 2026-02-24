# Project: Pencil Landing Page

## Stack
- Astro + Tailwind CSS v4
- Dark theme inspired by cursor.com

## Code Style Rules
- **Never use inline styles (`style="..."` or `style={...}`).** Always use Tailwind utility classes or scoped `<style>` blocks with CSS custom properties.
- Prefer Tailwind classes for all layout, spacing, typography, and color.
- Use CSS custom properties (defined in `global.css`) via Tailwind arbitrary values like `bg-[var(--color-bg)]` or `text-[var(--color-text)]`.
