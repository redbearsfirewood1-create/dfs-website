# DFS website (dedicatedfreightservice.com.au)

Static site — no build step. Hosted on Render as a Static Site (publish directory: `.`).

* `index.html` — home page, live departures board and the two forms.
* The forms post straight into the DFS app (`/api/public/journeys/<id>/request`, `/api/public/enquiry`).
* The app address is set in ONE place at the top of `index.html`: `window.DFS_APP`.
  Switch it to `https://app.dedicatedfreightservice.com.au` once that domain is connected.
* The app only accepts form posts from origins listed in its `SITE_ORIGINS` setting.
