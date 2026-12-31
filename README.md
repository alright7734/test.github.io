# Raphael Seume — Portfolio

A responsive Svelte 5 portfolio built with Vite. It includes English and German translations, project detail dialogs, and an email contact form.

## Run locally

Use Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Open the URL printed by Vite. For a production build, run `npm run build`. The static site is written to `dist/`. Use `npm run preview` to preview that build locally. Deploy the contents of `dist/` to a static host.

## Edit content

All editable text, profile information, skills, and projects live in `src/lib/content.js`.

- Edit the `en` and `de` objects to update interface translations.
- Edit `src/lib/emphasis.js` to choose which phrases appear bold and blue in each language. Adjust the color in `src/style.css` under `.text-emphasis`.
- Edit `profile` for the name, email address, and skill list.
- Edit the personality text and work bullets in the language objects. Add hobby SVGs to `public/hobbys/` and update `hobbies` and both `hobbyNames` objects.
- Skill logos use the supplied SVGs in `public/icons/`. To add a logo, place its SVG there and update `src/lib/skillIcons.js`. Skills without a mapped SVG appear as text.
- The header and browser favicon use `public/mark.svg`. Replace that file to change the mark.
- Copy an entry in `projects` to add a project. Give it a unique `id`, a `name`, a `skills` array, and English and German descriptions. The optional `detail` text appears in the project dialog.
- Set `current: true` to place a project in the current-work section. Set it to `false` for favorites. Array order controls display order.
- Put a cover in `public/covers/` and set `cover` to a relative path such as `./covers/my-project.webp`. Set `cover: null` for the default icon cover. Add localized `coverAlt` text for accessible images.
- Add extra images to a project’s `images` array. The cover remains the only image on the card and becomes the first slide in the dialog. For example:
  ```js
  images: [
    { src: './covers/level-2.png', alt: { en: 'Second level', de: 'Zweiter Level' } },
    './covers/detail.png'
  ]
  ```
  Localized alt text is recommended. With multiple slides, the dialog provides animated transitions, arrow buttons, slide indicators, and keyboard arrow navigation.
- Add optional `bullets: { en: ['First detail'], de: ['Erstes Detail'] }` to a project to show a list after its description in the dialog.
- Clicking a cover or gallery image opens the full-size image viewer. Long project descriptions scroll within the height-limited dialog.
- The hero artwork is `public/covers/terrain.svg`. The visual styles are in `src/style.css`.

## Contact form

The form validates the fields in the browser and opens a prefilled message in the visitor’s email application, addressed to the email in `profile`. The visitor sends it from their email application. No server, email delivery service, or credentials are configured. To deliver messages directly from the website, connect the form to a server-side email service.

The included Inter fonts are distributed under their license in `public/fonts/LICENSE.txt`. Project cover illustrations are original diagrams.
