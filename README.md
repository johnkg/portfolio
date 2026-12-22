# portfolio

Portfolio site for Joseph Ko Gaw, live at https://johnkg.github.io/portfolio/. Astro and plain CSS. The default site works without JavaScript.

- Edit projects in `src/data/projects.ts` (links, descriptions, live URLs).
- `npm install && npm run dev` to preview, `npm run build` to build.
- Pushing to `main` deploys to GitHub Pages via `.github/workflows/deploy.yml`.

## Themes

Change `defaultTheme` in `src/themes/config.ts` and redeploy to change the public default.
Each theme has its own layout, homepage, project card and stylesheet under `src/themes/`.
Both use the same project data and detail component.

With JavaScript enabled, append `?theme=pixel` or `?theme=original` to any page,
before a fragment such as `#work`. Internal navigation carries the choice forward.
No preference is stored. Removing the parameter or using an unknown value restores
the default. These links are public.
