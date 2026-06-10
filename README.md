# floored.me — landing page

The smart-link landing page served at **https://floored.me** (GitHub Pages, custom apex domain).
This is the target of the share-clip watermark and the idle-TV QR code (see `DanceNow/docs/production-spec.md` D14).

- **Hosting:** GitHub Pages from this repo's `main` branch, root. `CNAME` pins the custom domain.
- **DNS:** apex `floored.me` → GitHub Pages IPs, managed at Cloudflare (records must be **DNS only / grey cloud**).
- **Separate from the Cast receiver** (`shayzluf/DanceReciever` at `shayzluf.github.io/DanceReciever/`),
  so the receiver's origin and its R2 CORS allow-list stay untouched.

## Launch checklist (placeholders to fill in `index.html`)

- `APP_STORE_URL` — the real App Store link (iOS visitors get the App Store button).
- `WAITLIST_ENDPOINT` — a hosted form (Formspree/Tally) or `POST /v1/waitlist` on the Railway API.
- `AUTO_REDIRECT_IOS` — flip to `true` to send iPhones straight to the App Store.
- Add a real `og.png` (1200×630) for rich share previews.
