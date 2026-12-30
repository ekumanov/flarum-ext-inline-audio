# Changelog

## [2.10.6] - 2026-12-30

### Fixed
- With automatic playback off, the volume can be set before pressing play. The player used `preload="none"`, and Chrome keeps the volume button disabled until something has loaded. It now loads the track's metadata when the track is opened, so its length shows too. Nothing loads until a track is clicked.

## [2.10.5] - 2026-12-15

### Fixed
- The player no longer covers the composer when a track starts after the composer was opened, minimized or resized while the player was closed.

## [2.10.4] - 2026-09-24

### Fixed
- Once a track had been played, a body-wide `MutationObserver` forced a layout on every class change anywhere on the page for the rest of the session (scroll-driven highlight, scrubber, header affix…). The player bar now follows the composer with a single `ResizeObserver` on the composer element, attached when core mounts it. That also tracks drag-resizes and height animations the old class observer could not see, so the 300ms re-check timer is gone.
- Play state is tied to the track URL rather than to the button element. When PostStream unloaded and re-rendered the post holding the playing track, or the reader navigated away and back, the new button showed no pause state, and clicking it restarted the track from 0. "Scroll to post" silently did nothing on the detached button. The re-rendered button is now adopted as the current one: clicking it pauses and resumes, and the bar's name scrolls to it.
- The post observer re-scanned a whole post once per node added inside it in the same batch (its own player wraps, link-preview cards…). Posts are now collected into a set and processed once per mutation batch.
- A link whose text was empty and whose URL had a malformed `%` escape threw `URIError`, stopping the players for the rest of that batch.
- `play()` rejections (autoplay denial, quick track switching, a 404) no longer surface as uncaught promise errors.
- README: the FoF Upload filename-link template now uses the `preview(File $file, ?string $displayName = null)` signature that fof/upload 2.0.0-beta.7+ requires. The old snippet is a fatal error for every PHP process that boots Flarum on current fof/upload.

## [2.10.3] - 2026-07-16

### Fixed
- The composer could hard-hang the browser tab when an audio file was uploaded (or inserted from the Media Manager): the page froze and the draft text was lost. fof/rich-text's live editor element carries the `Post-body` class and is `contenteditable`, so the post-body `MutationObserver` treated it as a rendered post and rewrote the inserted audio `<a>` into a player; the rich-text editor immediately redrew to restore its own DOM, which re-triggered the observer, looping until the tab locked up. `processPost` now bails out on any `contenteditable` element — audio links stay plain while editing and still become players once the post is rendered. Rendered posts (the actual feature) are unaffected.

## [2.10.2] - 2026-06-12

### Fixed
- Removed a dead `Composer--minimized` check from the composer-position logic: neither Flarum 1.8 nor 2.x ever renders that class (both use `minimized`), so the branch never executed. Behavior is unchanged on purpose — the player bar keeps sitting above the minimized composer strip rather than dropping behind it.
- The bar could park at a mid-animation offset after minimizing/restoring the composer: Flarum animates composer height via style mutations, which the class-filtered `MutationObserver` cannot see. The observer callback now re-checks once ~300ms after the last class mutation, so the bar settles flush with the composer's final height.

## [2.10.1] - 2026-06-11

### Changed
- The global player bar — including its `<audio controls>` element — is now built lazily on the first play click instead of during `app.boot`. Creating the media element and inserting the bar into `<body>` cost ~25ms of main-thread time on a phone-class CPU on every page load (measured #2 JS boot cost on pianoclack.com); the initializer now only registers the post-body `MutationObserver` (~0.05ms). The composer-position observer and Media Session action handlers are likewise registered on first use, so pages where no audio is played no longer run a body-wide attribute observer at all. No user-visible behavior change: the bar was hidden until first play anyway.

## [2.10.0] - 2026-05-24

### Added
- Optional `title="..."` attribute on the `[player]` BBCode tag. Replaces the URL-derived filename as the display name in the post button, the player bar, and the OS lock-screen / Media Session metadata. Falls back to the filename when omitted or empty.
- README documents the Markdown-vs-BBCode equivalence: link text already works as a title in `[Text](url.mp3)` form, and `#t=N` URL fragments seek natively.

## [2.9.0] - 2026-05-22

### Added
- Optional `start=` attribute on the `[player]` BBCode tag for seeking on first play. Accepts seconds (`83`), `mm:ss` (`1:23`), or `h:mm:ss` (`0:01:23`). Implemented via the W3C media-fragment `#t=` URL syntax.

## [2.0.0-beta.1] - 2026-03-17

### Changed
- Require Flarum 2.0 (`flarum/core: ^2.0`) and PHP 8.2+
- Update `flarum-webpack-config` to v3 for Flarum 2.0 build toolchain

## [1.0.0] - 2026-03-15

### Added
- Auto-detect audio links in posts and render inline `<audio>` players
- Pause-others behaviour when a player starts
- `[player]URL[/player]` BBCode support
- English locale file
