# How Mighty Fighters is built

One page in React, without a server. Cloudflare Pages serves it as plain files, and the choice whether the sound is off stays in the browser.
The music is one file in a Cloudflare R2 bucket, outside the repository. Visits are counted by Umami.

## Decisions

- **All pictures of fighters load ahead, once the browser is idle.** A fighter then appears at once when somebody points at it.
- **The choice of fighters is one reducer without React.** Order of picks, undoing and the random pick depend on each other, and it can be tested without a browser.
