<!-- Repo path: SETUP.md (3c-clock-carousel) -->
# 3C Clock Carousel — SETUP

Names only. No secret values are written in this file. Written to the Cooking Lab Standard, section G (v1.4). The old SETUP.md described a tool with no sign-in that could be opened directly or hosted anywhere; that is no longer true, and this file replaces it.

---

## 1. What it is

Repo: `Anica-blip/3c-clock-carousel`. An owner-only tool with two tabs:

- **Carousel:** the owner loads card images, puts them in order, sets timing and background, previews the clock-rotation animation and exports it as a `.webm` video.
- **Mixer:** the owner loads a video and an audio file, sets volume, audio start and looping, previews the mix and exports it as a video (`.mp4` or `.webm`, depending on what the browser can record).

Everything runs in the browser. There is no Worker, no database and no file storage: pictures, video and audio are read locally and exports are saved to the device.

## 2. Addresses

| What | Address |
|---|---|
| App (owner only) | `https://anica-blip.github.io/3c-clock-carousel/` |
| Sign-in page | `https://anica-blip.github.io/3c-clock-carousel/login.html` |

## 3. External services

| Service | Used for |
|---|---|
| GitHub Pages | Hosts all pages of this repo |
| Supabase project Aurion 3C Mascot (`cgxjqsbrditbteqhdyus`) | Sign-in (GitHub, through Supabase) and the owner check `is_owner()`. No table is used |
| GitHub | The sign-in provider the owner uses, through Supabase |
| jsDelivr | Delivers the Supabase sign-in library (`@supabase/supabase-js@2`) to `index.html` and `login.html` |
| freeconvert.com | A link only: the Mixer's "Convert File Format" button opens it in a new tab. Nothing is sent to it by the app |
| Fonts | Self-hosted since 23.12.2026: `fonts.css` and `fonts/open-sans-latin-wght-normal.woff2` (Open Sans, latin, variable weight), used by the sign-in page. Nothing is loaded from Google. `index.html` uses the system font |

## 4. Supabase

This app reads and writes **no table**. It uses only:

- **Sign-in with GitHub** (Supabase Auth). The session is kept in the browser under the name `sb-3c-clock-carousel-login`, so it does not clash with other apps on `anica-blip.github.io`.
- **`is_owner()`**, a SQL function that tells whether the signed-in account is the owner. The guard on `index.html` and the sign-in page both ask it.
- **Redirect address** the sign-in returns to: `https://anica-blip.github.io/3c-clock-carousel/login.html`. Supabase lists `https://anica-blip.github.io/3c-clock-carousel/**` among its redirect URLs (Chef, 23.12.2026; the Supabase setting itself cannot be read from here).

## 5. Workers

None. This app has no Worker.

## 6. Login

Owner only. GitHub sign-in through Supabase (section 4).

1. `index.html` loads the Supabase library and `auth-guard.js` before anything else. The page is hidden at once, so protected content never flashes.
2. The guard looks for a session. None: the visitor is sent to `login.html` (with a `next` address to return to).
3. A session exists: the guard asks `is_owner()`. Only `true` passes. Any other answer, or an error, signs the account out of this app (local session only) and sends it to `login.html?reason=not_owner`. If the check cannot be made, the page stays hidden (fails closed).
4. `login.html` shows a "GitHub Access Connection" button. After sign-in it asks `is_owner()` again; a non-owner is signed out and sees "That GitHub account is not the owner of this workspace."
5. After sign-in the owner is returned to the `next` page. A `next` address on any other website is refused and the owner goes to `index.html`.
6. A session that ends (expiry, or sign-out in another tab) sends the page back to the login page with a message.

The app has **no sign-out button**, on purpose: Chef uses it through her 3C Control Center dashboard, so none is needed (Chef, 23.12.2026). A helper `ClockCarouselAuth.signOut()` exists in `auth-guard.js` but nothing calls it.

This guard hides the pages; it is not a server-side lock. The tool has no data of its own to protect, and the page code is public in this repo.

## 7. Deploy

**Website:** edit the files and commit to `main`; GitHub Pages rebuilds in about 1 to 2 minutes. The Pages source setting (branch and folder) was **not checked** from here; the repo root is what is served.

**Where it runs:** the guard and the sign-in page carry fixed `https://anica-blip.github.io/3c-clock-carousel/…` addresses. Opening `index.html` from a local folder, or hosting the files on another site (Vercel, Netlify and so on), sends the visitor to the live sign-in page. The old setup options for local servers and other hosts no longer apply unless those addresses (`auth-guard.js`, `login.html`) are changed.

**Live check after a deploy:** open the app address signed out (it should go to the sign-in page), sign in as the owner, load two images on the Carousel tab and press Play.

## 8. Tests

| Check | Result |
|---|---|
| Guard on `index.html`, with a stand-in sign-in library | Passed 23.12.2026: no session goes to `login.html`; a signed-in non-owner is signed out locally and sent to `reason=not_owner`; an owner-check error goes to login (fails closed); the owner sees the page; the session name `sb-3c-clock-carousel-login` is used |
| Sign-in page | Passed 23.12.2026: button shown; a signed-in non-owner sees the not-owner message; the owner is sent on to `next`; a `next` on another website is refused; sign-out message shown; the GitHub sign-in is asked to return to `login.html` of this repo |
| Font | Passed 23.12.2026: Open Sans loads from `fonts/`; no request to Google |
| The app page after the guard | Passed 23.12.2026: both tabs present, no page errors, tab icon link present |
| Real GitHub sign-in as owner and as another account | Not tested |
| Carousel export and Mixer export (video files) | Not tested here; the code is unchanged apart from the sign-in |
| Safari | Not tested |
| Pages source setting; the Supabase redirect entry is taken from Chef, not read from here | Not checked |

## 9. Open points

- **Chef:** sign in once on the live app as the owner, as the live test of the new owner-only sign-in.
- `favicon.png` (supplied by Chef) is in the repo root and linked from `index.html` and `login.html`.
- This app was not in the Workers and Logins register file read on 23.12.2026 (update 2). Its login details are in section 6 and section 4; Chief's register needs a row for it (login, session name, redirect). No Worker.
- Safari cannot export (README).

## 10. Change log

| Date | Change | By |
|---|---|---|
| 23.12.2026 | SETUP.md rewritten to section G; README brought to the full template, with the Mixer tab, the login and all files in the file structure (it left out `login.html`, `auth-guard.js` and `mixer.js`) | Champ, on Chef's word (Chief's report 23.12) |
| 23.12.2026 | Sign-in made owner-only (`auth-guard.js` v2.0, `login.html`): `is_owner()` check, own session name `sb-3c-clock-carousel-login`, fails closed, `next` limited to this site. Before, any GitHub account with a session passed, and the session was shared with every app on `anica-blip.github.io` | Champ, on Chef's word |
| 23.12.2026 | Font self-hosted: `fonts.css` and `fonts/`; the three Google Fonts lines in `login.html` removed | Champ, on Chef's word |
| 23.12.2026 | Tab icon link added to `index.html` (`login.html` already had it); `favicon.png` supplied by Chef | Champ, on Chef's word |
