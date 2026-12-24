# Video learning exercises

This content type adds **Video Learning Exercises** to Strapi's Content Manager. Each entry contains one video and its four Spanish to Georgian vocabulary pairs. The `words` JSON value should look like:

```json
[
  { "id": "casa", "spanish": "casa", "georgian": "სახლი" },
  { "id": "agua", "spanish": "agua", "georgian": "წყალი" },
  { "id": "amigo", "spanish": "amigo", "georgian": "მეგობარი" },
  { "id": "bonito", "spanish": "bonito", "georgian": "ლამაზი" }
]
```

From the website repository, run the schema installer with the path to the Strapi backend:

```sh
npm run forum:schema:install -- "../path-to-strapi"
```

The installer copies the existing forum schemas and this video exercise schema. Commit and deploy the installed schema in the Strapi backend, then restart Strapi. Create one entry per video in Content Manager. Set `isActive` to true and use `order` to control the order shown on the page.

The website reads active entries through its existing server side Strapi proxy. If no active entries are available, the page uses its built in exercises for the three current videos.
