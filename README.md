# sammykariuki.com

My portfolio and CV. Built with Astro and Tailwind CSS.

```bash
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # type-check, then build to dist/
pnpm preview   # serve the build
```

## Updating

- **All content** (intro, project stories, experience, skills, contact details): `src/data/cv.json`
- **Layout and diagrams:** the matching file in `src/components/`
- **Link preview image:** `public/og.jpg` (1200×630). It contains the headline, so replace it if that changes
- **Portrait:** `src/assets/photo.jpg`
- **Areacode screenshot:** add `src/assets/areacode.png` (sample data only) and it appears in that section
- **Colours and fonts:** `src/styles/global.css`
