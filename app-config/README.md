# `games.munna.dev` — hosted app config

This folder lives at the root of the **`games.munna.dev`** site repo and
publishes at:

```
https://games.munna.dev/app-config/config.json
https://games.munna.dev/app-config/img/<your images>
```

Drop announcement images into `img/` and reference them by that full URL.

Both apps fetch `config.json` on **every launch** and sync it into a small
on-device database: Dual Play (key `dualplay`, Flutter repo's
`app/lib/game_catalog.dart` → `kRemoteConfigUrl`) and Bricks Crusher (key
`brickscrusher`, `lib/src/app_config.dart` → `kRemoteConfigUrl`). Debug builds
read `dev-config.json` instead, so testing never affects real users.
Dual Play release/profile builds never request `dev-config.json` at all; Dual
Play debug builds also fetch `config.json`, but only for emergency home banners
(a `dev-config.json` entry with the same `id` overrides it, `enabled: false`
included). No app release is needed to change announcements or
push a force-update — just edit `config.json` (and the images beside it) and
commit; GitHub Pages redeploys the site.

Serve it as `Content-Type: application/json`. GitHub Pages, Cloudflare Pages and
Netlify all do this automatically for a `.json` file.

## `config.json` shape

### `apps` — one entry per game, keyed by its app key

| field | meaning |
|---|---|
| `androidAppId` / `iosAppId` | package / bundle ids (for reference + targeting) |
| `minSupportedVersion` | build below this ⇒ **blocking** update dialog |
| `latestVersion` | build below this (but ≥ min) ⇒ dismissible "update available" |
| `forceUpdate` | `true` ⇒ block regardless of version numbers |
| `androidUpdateUrl` / `iosUpdateUrl` | store link the "Update now" button opens |

The running app knows its own key (`kAppKey`: `dualplay` or `brickscrusher`), version
(`kAppVersion`) and platform, and picks its own entry.

#### `platform` targeting

`platform` narrows an announcement to one OS. Use it for store-specific asks
("rate us on Google Play"), a message about a build that only exists on one
platform, or anything whose wording is wrong on the other store.

| value | seen by |
|---|---|
| `"all"` (or omitted, or `["android", "ios"]`) | every install |
| `"android"` | Android installs only |
| `"ios"` | iOS installs only |

A single-element list (`["android"]`) works too; unknown values fall back to
`"all"`. Filtering happens on the device at sync time against
`defaultTargetPlatform`, so an off-platform announcement is never even stored.
`platform` and `audience` are **AND**ed — an item must match both.

### `announcements` — a flat list; each item is targeted and scheduled

> **Set `audience` on every item.** `["*"]` means *every app*, so an item meant
> for one game must name it (`["dualplay"]` / `["brickscrusher"]`) or the other
> game's players will see it too.

| field | default | meaning |
|---|---|---|
| `id` | — (required) | stable id; impression counting is per id, per device |
| `enabled` | `true` | `false` keeps the item in the file but out of every feed — an on/off switch (e.g. a store promo before the listing is live) |
| `audience` | `["*"]` | `["*"]` = every app, or a list of app keys / app ids |
| `platform` | `"all"` | `"all"`, `"android"` or `"ios"` — which OS sees it |
| `regions` | `["*"]` | ISO-3166 country codes (`["US"]`); matched against the device region. See below |
| `trigger` | `"launch"` | `"launch"` = shown on the schedule below; `"push"` = only when an FCM message references it. See below |
| `title` / `body` / `imageUrl` | — | content (needs at least one) |
| `linkUrl` / `linkLabel` | — | optional button that opens a URL |
| `priority` | `0` | higher wins when several are eligible at once |
| `startAt` | now | ISO-8601 **UTC** instant; not shown before this — same moment worldwide |
| `expireAt` | never | ISO-8601 UTC instant; not shown after this, then auto-deleted on-device |
| `startAtLocal` | — | zone-**less** wall-clock (`2026-09-10T15:00`); not shown before this time *in the device's own timezone* |
| `expireAtLocal` | — | zone-less wall-clock; not shown after this time in the device's own timezone |
| `maxImpressions` | `1` | show at most this many times, ever, on a device |
| `minIntervalHours` | `0` | minimum gap between two showings on a device |

`audience`, `platform`, `regions` and every date bound are **AND**ed — an item
reaches a device only when it passes them all, and when both a UTC bound and its
`…Local` twin are set, both must have passed. `trigger` doesn't filter *whether*
a device gets the item, only *how* it surfaces (feed on sync vs. feed + nudge on
push).

### Cross-promotion (each game advertises the other)

Two games, two directions, one announcement per platform so the button opens
the right store:

| id | shown in | opens | switch |
|---|---|---|---|
| `promo-bricks-crusher-android` / `-ios` | Dual Play | Bricks Crusher on Google Play / App Store | off in `config.json` until Bricks Crusher is published: `enabled: false` **and** `startAt: 2099-01-01` (the date keeps it hidden in Dual Play builds that predate the `enabled` switch). To go live set `enabled: true` and `startAt` to the release date. `dev-config.json` has it on so you can test |
| `promo-dual-play-android` / `-ios` | Bricks Crusher | Dual Play on Google Play / App Store | Android on; iOS off until an App Store listing exists |
| `rate-dual-play-2026-09` | Dual Play | rate Dual Play on Google Play | on |
| `rate-bricks-crusher-2026-09` | Bricks Crusher | rate Bricks Crusher on Google Play | `enabled: false` in `config.json` until the game is published (its Play link doesn't exist yet); on in `dev-config.json` |

Tapping the **banner image** or the button opens the store app directly
(`play.google.com` / `apps.apple.com` links open the Play Store / App Store, not
an in-app browser). The banners are `img/promo-bricks-crusher.png` and
`img/promo-dual-play.png` — **placeholders**: replace those files (1200×630
works well; keep the file names, or edit `imageUrl`) and commit. Devices cache
the image per URL, so if you replace a file but keep its name, add a version
suffix to `imageUrl` (e.g. `…/promo-bricks-crusher.png?v=2`) to make them
re-download it. To go live: set `enabled` to `true`, replace the `iosUpdateUrl` /
App Store placeholder ids, and commit.

### `regions` targeting

`regions` restricts an announcement to devices whose **region setting** is in
the list (ISO-3166, case-insensitive). It's the phone's locale region, not a GPS
fix — good enough to target "US users", and it needs no permission. A device
whose locale carries no country only matches `["*"]`.

### Timezone & local scheduling

`startAt` / `expireAt` are absolute instants: set `startAt` and everyone on
Earth sees the item the same second. That's usually not what "show it at 3 pm"
means.

`startAtLocal` / `expireAtLocal` are **wall-clock** times with no zone. Each
device compares them against its own clock, so every timezone crosses 3 pm at
its own moment. (A stray `Z` or `+05:30` on these fields is stripped — they are
local by definition.)

**Example — "show USA users this on 10 Sep 2026 at 15:00 their local time":**

```json
{
  "id": "usa-launch-2026-09-10",
  "audience": ["dualplay"],
  "regions": ["US"],
  "startAtLocal": "2026-09-10T15:00",
  "expireAt": "2026-09-24T00:00:00Z"
}
```

A phone in Bangladesh never matches `regions`, so you (the author) don't see it.
A phone in New York shows it at 15:00 America/New_York; one in Los Angeles at
15:00 America/Los_Angeles.

Want one **simultaneous** nationwide moment instead (e.g. 3 pm Eastern = noon
Pacific)? Bake the offset into an absolute `startAt` and keep `regions`:

```json
{ "regions": ["US"], "startAt": "2026-09-10T15:00:00-04:00" }
```

### `trigger` — show only when a push arrives

`trigger: "push"` items are synced and stored like any other, but the launch
gate skips them. They appear **only** when an FCM message names them, so the
push payload can be tiny — the title/body/image/link all live here in
`config.json`:

```jsonc
// FCM message (Firebase console → Cloud Messaging, or the send API)
// Topic: "all"   (everyone is subscribed)
{
  "data": { "announcementId": "flash-sale-remove-ads" }
}
```

When that message lands (foreground, or a tapped notification), the app looks
`flash-sale-remove-ads` up in the synced set, marks it **unread**, and drops a
dismissible snackbar that points at the feed. De-duping is per FCM message, so
re-sending the same `announcementId` next week notifies again. If the id isn't
synced yet (device hasn't fetched the new `config.json`) it falls back to
whatever `title` / `body` / `imageUrl` you also put in the message's `data`,
otherwise it just waits for the next sync to pick the item up.

Use it for genuinely time-critical, "right now" moments (a flash sale, a live
event starting) where waiting for the next app launch is too slow.

### `homeBanner` — emergency banner on the Dual Play home screen

Add an optional `homeBanner` block to an announcement and it also shows as a
banner directly under the home screen's top bar (above the Overall Score card).
It is the **same** announcement — still in the feed, same targeting, dates and
`enabled` switch. Builds without banner support simply ignore the block.

```json
"homeBanner": {
  "enabled": true,
  "kind": "emergency",
  "mode": "static",
  "dismissible": true,
  "revision": 1,
  "marquee": { "direction": "rightToLeft", "speedDpPerSecond": 24, "pauseSeconds": 2 },
  "colors": {
    "light": { "background": "#FFF3D6", "text": "#382600", "link": "#075EA8" },
    "dark":  { "background": "#302616", "text": "#FFF0C2", "link": "#69D5F3" }
  }
}
```

| field | default | meaning |
|---|---|---|
| `enabled` | `true` | `false` keeps the item in the feed but not as a banner |
| `kind` | `"emergency"` | only `emergency` is shown; other kinds are ignored |
| `mode` | `"static"` | `static` (wrapped, up to 4 lines + "Read full announcement") or `marquee` (one slowly scrolling line, only if it doesn't fit) |
| `dismissible` | `true` | `false` hides the close button (and ignores earlier dismissals) |
| `revision` | `0` | dismissal is remembered per `id` + `revision`; bump it to show a dismissed banner again |
| `marquee.direction` | reading direction | `leftToRight` or `rightToLeft` (movement) |
| `marquee.speedDpPerSecond` | `30` | clamped 8–120 |
| `marquee.pauseSeconds` | `2` | hold at the start of each loop, 0–30 |
| `title` | announcement `title` | teaser heading, one line on Home |
| `summary` | shortened body | teaser text, two lines on Home (plain; links are not tappable there) |
| `startAt` / `expireAt` | announcement's dates | banner-only window (ISO-8601 UTC); narrows the banner, never removes the feed entry |
| `colors.light` / `colors.dark` | built-in amber | `#RRGGBB` / `#AARRGGBB`; invalid or unreadable (low-contrast) values fall back to the defaults |

The banner is a **teaser**: tapping it opens Announcements scrolled to this same
announcement (matched by `id`) and highlights it for a moment; the close button
only dismisses. Put the full text, image, links and any `emailAction` in the
announcement itself. Supported formatting: `**bold**`, `*italic*` / `_italic_`,
`[label](https://…)` and line breaks. HTML is shown as plain text, images are
never loaded, and only `http`/`https` links are clickable. Highest `priority`
wins, one banner at a time. A malformed `startAt`/`expireAt` (e.g.
`2026-02-31`) means the banner never shows — fix the date. `trigger: "push"`
items are never banners.

### `emailAction` — a "Send here" button in the announcement

```json
"emailAction": {
  "label": "Send here",
  "to": "hello@munna.dev",
  "subject": "Dual Play Showcase — November 2026",
  "body": "Game:\nWhat happened:\nPermission to publish (write YES or NO):\n"
}
```

Opens the player's email app with this draft (Bengali and symbols are encoded
correctly); they attach files and send it themselves. `to` must be a single
plain address or the button is hidden. If no email app opens, the app shows the
address, subject and message with copy buttons. Never prefill consent.

## Community — featured player videos (Dual Play)

The **Community** icon (a play-screen icon just left of the Announcements
megaphone on the Dual Play home header) opens a page that:

1. invites players to record a match, post it with the hashtag / tags below,
   and email the link to `submitEmail`;
2. lists the featured videos for the player's country. Tapping one plays it
   **inside the app** — YouTube, Facebook and Instagram embeds run in a locked
   in-app player that never opens a browser or the YouTube / Facebook /
   Instagram apps ("Watch on YouTube"-style links are blocked).

The icon is hidden while `enabled` is `false`, or while there are no videos
*and* no valid `submitEmail`. New videos put a small dot on the icon until the
player opens the page. Needs the first Dual Play release after 1.9.1 (older builds ignore these
keys).

### `community` — section settings, keyed by app key

```json
"community": {
  "dualplay": {
    "enabled": true,
    "submitEmail": "hello@munna.dev",
    "emailSubject": "My Dual Play video",
    "emailBody": "Hi! Here is my Dual Play match video:\n\nLink: ",
    "hashtags": ["#DualPlay"],
    "mentions": ["@munna.dev.bd on Facebook"],
    "ctaTitle": "Get featured in Dual Play!",
    "ctaBody": "Record a match, post it with #DualPlay and email us the link.",
    "regionMode": "combined"
  }
}
```

| field | default | meaning |
|---|---|---|
| `enabled` | `true` (when the block exists) | `false` hides the whole section. No `community.dualplay` block at all = hidden |
| `submitEmail` | — | address the **Email us your video** button opens (prefilled with `emailSubject` / `emailBody`), also copyable. An invalid address is dropped |
| `hashtags` / `mentions` | `[]` | shown as tap-to-copy chips |
| `ctaTitle` / `ctaBody` | built-in English text | the invite card's text |
| `regionMode` | `"combined"` | `"combined"`: a country sees its own videos **and** the global (`"*"`) ones. `"exclusive"`: where at least one video targets the player's country, global videos are hidden there (other countries still see the global list) |

### `communityVideos` — a flat list, targeted like announcements

```json
"communityVideos": [
  {
    "id": "yt-rahim-ludo-2026-12",
    "enabled": true,
    "audience": ["dualplay"],
    "platform": "all",
    "regions": ["BD", "IN"],
    "provider": "youtube",
    "embedUrl": "https://www.youtube.com/embed/VIDEO_ID",
    "orientation": "landscape",
    "title": "Epic Ludo comeback",
    "creatorName": "Rahim",
    "creatorHandle": "@rahim_games",
    "thumbnailUrl": "https://games.munna.dev/app-config/img/rahim.jpg",
    "priority": 10,
    "startAt": "2026-12-15T00:00:00Z",
    "expireAt": "2027-03-01T00:00:00Z"
  }
]
```

| field | default | meaning |
|---|---|---|
| `id` | — (required) | stable id; "new" dot tracking is per id, per device |
| `enabled` | `true` | `false` keeps it in the file but out of the app |
| `provider` | inferred from the URL | `"youtube"`, `"facebook"` or `"instagram"` (also `yt` / `fb` / `ig`). Must match the URL's host, or the video is skipped |
| `embedUrl` | — (required) | the video link — see the accepted forms below |
| `orientation` | `"landscape"` | `"portrait"` for Shorts / Reels (player is sized 9:16) |
| `title`, `creatorName`, `creatorHandle` | — | card text; creator is credited under the player |
| `thumbnailUrl` | YouTube: automatic | https image for the card. **Set it for Facebook / Instagram** (put the file in `img/`), otherwise the card shows a coloured placeholder |
| `audience` / `platform` / `regions` | `["*"]` / `"all"` / `["*"]` | exactly as for announcements. `regions: ["*"]` = every country (a global video) |
| `priority` | `0` | higher first; ties → newest `startAt` first |
| `startAt` / `expireAt` | — | UTC ISO-8601 window; checked live on the device |

**Accepted `embedUrl` forms** (the app normalises them; any other host is refused):

| provider | paste any of |
|---|---|
| YouTube | `youtube.com/embed/ID`, `youtube-nocookie.com/embed/ID`, `youtu.be/ID`, `youtube.com/watch?v=ID`, `youtube.com/shorts/ID` |
| Facebook | `facebook.com/plugins/video.php?href=…` (the "Embed" code's `src`), or the plain video / reel link (`facebook.com/…/videos/…`, `facebook.com/reel/…`, `fb.watch/…`) |
| Instagram | `instagram.com/reel/CODE/`, `instagram.com/p/CODE/` (with or without `/embed/`) |

**Before featuring a video, check:**

- it is **public** and the creator allows embedding (YouTube: *Allow embedding*;
  Facebook: public post). Otherwise the in-app player shows an error;
- **Instagram** embeds are the least reliable: Instagram sometimes shows only a
  preview card instead of playing inline. The in-app lock still keeps the
  player in the app, but prefer YouTube / Facebook links for important clips;
- you have the creator's permission (the submission email says they agree to
  be featured) — remove an entry as soon as a creator asks.

Debug builds read `dev-config.json`, which carries a real test set (all UTC
times, `Z`). From the `@games-munna-dev` YouTube channel (all embeddable): **global**
trailer (landscape), "Who will win?" and "Offline Games" Shorts; a
Bangladesh-only, an India-only and a Bangladesh + India Short; one that starts
at `2026-12-10T06:00:00Z`, one that ends at `2026-12-10T18:00:00Z` and one
already expired (must never show). Plus a **global Facebook** test, Facebook's
own public sample video (`facebook.com/facebook/videos/10153231379946729/`,
the one Facebook's embed docs use), and a disabled **Instagram** template.
Paste a public reel link and set `enabled: true` to test Instagram.

**Email template.** `emailSubject` / `emailBody` hold the full ready-to-fill
submission email; `{hashtag}` is replaced with the first hashtag. Leave them
out and the app uses its own built-in copy of the same template.

**How the region is found.** The app uses the country of the phone's
**timezone** first (`Asia/Dhaka` → `BD`), because it follows where the phone
is. Only if the timezone names no country (`UTC`, `Etc/GMT+6`) does it use the
country part of the language setting (`en_BD` → `BD`). Language alone is
unreliable: many players in Bangladesh use "English (United States)", which
reports `US`. This applies to announcements too.

**Devices with no region.** If neither gives a country, the app treats the
region as unknown and shows **only global (`"*"`) videos**; country-only
videos are skipped. Always keep at least one global video live, or such
players will see just the invite card.

## How the player sees announcements

**Nothing interrupts the app.** There is no launch modal. Announcements live in
an in-app **"What's New"** feed, opened from the drawer (Bricks Crusher has the
same drawer entry, plus **Check for Updates**, which compares its build against
`apps.brickscrusher` above):

- The drawer's menu button and its "What's New" row show an **unread badge**
  while there are items the player hasn't opened.
- Opening the feed lists every current announcement (newest / highest priority
  first), image and all, and clears the badge.
- A `linkUrl` opens in an **in-app browser tab** (Android Custom Tabs / iOS
  `SFSafariViewController`) — the player never leaves the app for the standalone
  browser.
- Items are never deleted by the player; they clear themselves on `expireAt`
  (this is unchanged).

The only things that still take over the screen are the **force-update** (rare,
intentional) and **optional-update** dialogs.

## What the device does on each launch

When there is connectivity, `RemoteConfigService.sync()`:

1. Fetches `config.json` (time-boxed to 4 s; the last good copy stands if it
   fails).
2. Keeps only announcements whose `audience`, `platform` **and** `regions` match
   this install. `trigger: "push"` items are kept too — they're just held out of
   the launch snackbar until an FCM message names them.
3. Merges them into the on-device DB (`SharedPreferences`), **preserving**
   per-announcement impression / read state.
4. Downloads each `imageUrl` into an offline image cache
   (`<cache>/announcement_images/`).
5. Deletes local entries + cached images that the server removed, or that are
   past `expireAt` + 7 days, keeping at most the 50 newest.
6. Recomputes the unread count that drives the drawer badge.

Offline launches skip step 1 and use whatever was last synced — the feed and the
badge still work.

## Testing

- **Force-update:** set `apps.dualplay.minSupportedVersion` above `kAppVersion`
  and relaunch → blocking dialog.
- **Announcement:** add an item with a new `id`, `startAt` in the past → it
  appears once (or `maxImpressions` times, `minIntervalHours` apart).
- **Offline image:** launch once online, kill the app, go offline, relaunch →
  the announcement still renders with its image.
- **Cleanup:** remove an item from `config.json` → it disappears on the next
  online launch and its cached image is deleted.
- **`regions`:** set `regions` to a country you're *not* in → the item never
  appears for you; set it to your own → it does.
- **`startAtLocal`:** set it a few minutes ahead → nothing; relaunch after that
  minute passes → it appears, and it would appear at that same wall-clock time
  in any other timezone.
- **Feed:** add an item with a new `id`, `startAt` in the past → the drawer
  shows an unread badge; opening "What's New" lists it and clears the badge.
- **`trigger: "push"`:** it should *not* raise the badge on its own. Send an FCM
  message to topic `all` with `data.announcementId` set to its id → the badge
  lights and a "View" snackbar appears.
