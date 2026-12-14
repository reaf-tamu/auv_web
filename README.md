# WIRED Underwater Robotics

Redesign of the Texas A&M WIRED AUV team site, staged on Cloudflare Workers.

Repo: https://github.com/tqdesign/wired-auv

Original Wix site: [reaftamu.wixsite.com/website](https://reaftamu.wixsite.com/website)

## Local

```bash
npm install
npx wrangler dev
```

Open http://localhost:8787

## Deploy

```bash
npx wrangler deploy
```

Staging: https://wired-auv.tqdesign.workers.dev

Custom domain comes later.

## Content

Pages and photos were copied from the live Wix site (home, join, FAQ, team, vehicles, gallery, achievements, sponsors, contact). A few older Wix originals returned 403; those are called out as we iterate.

Interest form: https://forms.gle/WBBvUqD1bYdxJKo56  
Team email: reaf.tamu@gmail.com

## Technical Documentation pages

The nav has a **Technical Documentation** menu with one page per subteam:

- `public/docs/mechanical/index.html`
- `public/docs/electrical/index.html`
- `public/docs/programming/index.html`
- `public/docs/business/index.html`

To edit one, open the file and change only what sits between the `EDITABLE SECTION` and `END EDITABLE SECTION` comments. The comment at the top of that block lists copy-paste building blocks (sections, notes, images, tables, code, file links). Every `<h2>` shows up automatically in the "On this page" menu.

The old Join and FAQ pages were removed. `public/_redirects` sends `/join/` to the home page's join section and `/faq/` to the home page.
