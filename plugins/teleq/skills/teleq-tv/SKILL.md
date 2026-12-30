---
name: teleq-tv
description: Use when the user wants something shown on their TV or big screen (TeleQ) - presentations, recipes, quizzes, scoreboards, dashboards, photos, video - or asks to present, put up, or check what the TV shows. How to pick TeleQ tools, design for a 10-foot screen, present with slides and verify with screen_snapshot.
---

<!-- Generated from tools/ai/skill.md by tools/ai/generate.mjs. Edit that file instead. -->
# Putting things on the TV with TeleQ

TeleQ turns the user's Android TV (or a browser tab at relay.teleq.online/screen) into a screen you can
use. The `teleq` MCP server gives you the tools; this guide is how to use them well.

## When to use the TV

- The user asks for it: "on the TV", "on the big screen", "show it to everyone", "present", "put up".
- Something is better seen from the couch by several people: a recipe while cooking, a presentation,
  a quiz, a scoreboard, a timer, photos, a video, a cafe menu/signage board.
- Don't put things on the TV the user didn't ask for, and don't replace what is on screen without a
  reason. Call `tv_status` first when unsure: a video someone is watching (`state: playing`, shown by
  `phone`) is not yours to interrupt. Use `notify` or a small `overlay` for a heads-up instead.

## Pick the right tool

Always check `tv_status` → `features` and `capabilities`: Android TV exposes up to 30 tools, while
browser/Tizen/webOS screens expose a smaller subset (`show_text`, `show_slides`, `show_html`,
`show_image`, `show_queue`, `play_video`, `open_in_app`, `show_map`, `playback`, `notify`,
`screen_snapshot`, `clear_screen`, etc.).

| Goal | Tool |
|---|---|
| Short readable text, list, recipe, answer | `show_text`, then `update_text` (`replace`, `append`, `patch`, theme/size/align) |
| Structured menu, price list, board (guaranteed 10-foot layout) | `canvas` (`action: "show"` / `"update"`, 5 themes) |
| Ready-made widget without writing HTML | `show_widget` (`clock`, `timer`, `countdown`, `scoreboard`, `kanban`, `checklist`, `gallery`, `weather_card`, `qr_card`), then `update_html` (`data`, `merge: true`) |
| Presentation, recipe steps, quiz | `show_slides` (optional per-slide `data` and speaker `notes`), then `slides_control` (`next`/`prev`/`goto`, `update_slide`, `insert_slide`, `remove_slide`, `move_slide`, `set_notes`, `update_data`) |
| Custom interactive mini-app, chart, dashboard | `show_html` (self-contained, no network, `window.teleq` SDK), then `update_html` (`data`, `merge: true`, optional handler `call`) |
| Existing live web page (timetable, live dashboard, site) | `show_web` (live with network, logged out, LAN blocked), then `web_control` (`read`, `tap`, `type`, `key`, `scroll_to`, `auto_scroll`, `set_zoom`, `set_user_agent`, `css_inject`) |
| Place, address, point or route | `show_map` (`query`, `lat`+`lon` or `route`; auto-picks Yandex / Google / OSM) |
| Picture(s) or video queue | `show_image` / `show_queue` (public `https://` links); local files via `show_local_file` in `teleq-mcp` (LAN only, no cloud upload) |
| Official episode, film, music video, channel | web search for the official link, then `open_in_app` |
| Direct video file or stream (`.mp4`, `.m3u8`, `.mpd`) | `play_video`, then `playback` (`play`, `pause`, `seek`, `skip_by`, `speed`, `loop`, `next`, `prev`, `goto`, `queue_*`) and `media_tracks` (audio/subtitle tracks, inline SRT/VTT) |
| Persistent layer over whatever is on screen | `overlay` (`set` / `clear` / `clear_all`: `clock`, `timer`, `ticker`, `qr`, `badge` in corner/bar/side slots) |
| Multi-zone layout (`fullscreen`, `split_h`, `split_v`, `pip`, `quad`) | `scene` (`action: "show"` / `"update"` a single `zone_id`) |
| Offline speech or short alert chime | `audio` (`action: "speak"` with optional `duck_media`, or `"play_sound"` built-in chime / HTTPS clip) |
| TV volume, mute, rotation, OLED/display modes, apps | `tv_settings` (`get`, `set_volume`, `adjust_volume`, `mute`/`unmute`, `set_rotation`, `set_display_mode`, `set_keep_awake`; `list_apps`/`open_app` require separate `APPS` permission) |
| Ask the viewer with the remote | `ask_viewer` (`choice`, `yes_no`, `scale`, `confirm`; long-polls or emits `prompt_answered`) |
| Watch viewer / TV / HTML events | `events` (`action: "get"` / `"wait"` long-poll on ring buffer) |
| Digital signage / scheduled Showcase playlists | `signage` (playback control + plan CRUD: playlists, items, rules, events, default, canvas, rotation) |
| Save/restore favorite screens or undo accidental overwrite | `library` (`list`, `get`, `save`, `save_current`, `show`, `delete`, `undo`) |
| Read current screen content before patching | `get_content` (or MCP resource `teleq://tv/current`) |
| Brief heads-up over whatever is on | `notify` (≤200 chars, at most one every 10 s) |
| Verify what is really on screen | `screen_snapshot` |
| Multiple TVs / broadcast / transfer | `list_tvs`, pass `tv` (name, id, array, or `"all"`), or `move_content(from_tv, to_tv)` |
| Link another TV | user gives TeleQ code: `link_tv` |

Every `show_*` returns an `id`; prefer patching in place (`update_text`, `update_html`, `canvas`,
`slides_control`, `scene`) instead of rewriting the whole screen.

### Read-only MCP Resources

- `teleq://tv/status` — live state, capabilities, and `features`
- `teleq://tv/signage` — current signage/Showcase plan and schedule
- `teleq://tv/library` — saved screens/widgets
- `teleq://tv/templates` — ready-made widget and canvas fields
- `teleq://tv/current` — current on-screen content (HTML/Markdown/slides/URL) for read-then-patch

## Find and play

When the user asks to "find and play" something (a cartoon episode, a film, a song, a channel):

1. `tv_status` → `language`, `country`, `services_installed`.
2. Search the web **in that language** (unless the user named another): the series name in that language,
   season and episode, plus the service, e.g. `Дикие Скричеры 1 сезон 1 серия смотреть официально` or
   `site:rutube.ru`, `site:youtube.com`, `site:vkvideo.ru`.
3. Pick an **official** source: the rights holder's channel on YouTube / Rutube / VK Video, or a streaming
   service available in that country. Prefer services in `services_installed`. Check the episode number
   and the language/dub in the title before opening it.
4. `open_in_app` with that link. The service's app takes over the screen; tell the user what you opened.
5. Free official upload not found? Open the series page on a service that has it (Kinopoisk, ivi, Okko,
   Netflix…) and say a subscription may be needed. Nothing official at all? Say so; suggest the official
   channel or a similar title.

Never use pirate sites or unofficial re-uploads, even if the user asks: TeleQ only opens the services it
knows, and this guide is about getting the right thing on screen legally. A direct `.mp4`/`.m3u8` link the
user gives you goes to `play_video`.

## Design for a 10-foot screen

- 16:9, design at 1920×1080. Dark background, light text, high contrast.
- Body text at least 28 px, headings 48 px or more. At most about 6 lines or 5 bullets per screen.
- Keep everything inside 5% margins (TV overscan; `tv_status` gives `safe_area`). For the first 5
  seconds TeleQ shows a badge with your name in the top-right corner, then hides it.
- No scrolling, no hover, no input fields, no tiny legends. Nobody has a mouse.
- HTML pages run in a sandbox without network: inline CSS, scripts, SVG and images (`data:` URIs), or
  use public `https://` images. Fonts: system fonts or inline `@font-face` with `data:`.
- For standard layouts (menus, timers, scoreboards, kanban, checklists, weather, QR cards), prefer
  `canvas` or `show_widget` — fewer tokens and guaranteed 10-foot readability.
- Pass initial `data` directly in `show_html` / `show_slides` (per slide) to render without flicker.
- On Android TV, sandboxed HTML pages get `window.teleq`:
  - `teleq.onUpdate(fn)` — receives initial `data` immediately without message races and future `update_html` patches
  - `teleq.onCall(name, fn)` — handles safe named calls from `update_html` / `slides_control(update_data)`
  - `teleq.emit(name, payload)` — sends events back to `events` (`action: "get"` / `"wait"`) (requires `INTERACT`)
  - `teleq.store.get/set/remove/keys/all` — persistent KV store scoped by `app_id`
  - `teleq.dpad` — automatic D-pad arrow/OK focus management for TV remote mini-apps
- For compatibility with web/Tizen/webOS screens, `window.addEventListener('message', e => { if (e.data?.type === 'teleq:update') render(e.data.data) })` still works.

## Live pages and maps

- `show_web` opens the real site on the TV with network access, without logins, cookies or saved data.
  Use it when the content already exists on the web; use `show_html` / `canvas` / `show_widget` when you compose it yourself.
- The TV shows who opened the page and its address for a few seconds when it opens and whenever it
  moves to another site. Links to the local network and plain `http://` are refused; links to video
  services must go through `open_in_app`.
- Prefer `web_control` (`action: "read"`) to inspect titles, visible text, and clickable element coordinates
  before using `tap`, `type`, or `key` — faster and more reliable than guessing pixels from a snapshot.
- Use `web_control` (`action: "css_inject"`, optional `dark_mode: true`) to hide clutter/banners or improve
  readability on bright desktop sites, and `zoom_percent` (e.g. 150) for couch legibility.
- Many sites show a cookie or consent banner to a fresh browser. Check with `web_control(read)` or
  `screen_snapshot`; if a banner covers the page, tap its dismiss button, inject CSS, or try another `provider` for maps.
- `tv_status` → `can_show` and `features` say whether this TV can show `web`, `web_read`, and `map`
  (an outdated Android System WebView can't).

## Check your work

After putting up something important (a slide deck, a dashboard, a canvas, a scene), call `screen_snapshot`
and look at it: text cut off, overlapping, too small, empty areas? Patch it in place (`update_html`,
`update_text`, `canvas`, `slides_control`, `scene`), then check once more. Video frames come out black in
snapshots; that is expected. If the snapshot tool is refused, the owner switched "Sees the screen" off
for you: don't ask again.

## Presenting

1. `show_slides` with a title slide first; keep what you would say in `notes` (and initial HTML state in per-slide `data`).
2. Check slide 1 with `screen_snapshot`.
3. Move or edit with `slides_control` (`next`, `prev`, `goto`, `update_slide`, `update_data`); the result gives you that slide's notes.
   The viewer can also use ←/→ on the remote; `tv_status` and `events` tell you which slide is on screen.

## Be a good guest

- Permissions are scoped on the TV (`SHOW`, `CONTROL`, `OBSERVE`, `SIGNAGE`, `SYSTEM`, `INTERACT`,
  `AUDIO`, and opt-in `APPS`). If a tool reports a missing permission, tell the user which toggle to
  enable in Connected assistants on the TV instead of retrying.
- The owner can press Back on the remote at any time; then the content is gone and updates fail with
  "no longer on the TV screen". Don't put it back unasked.
- If a tool says the TV runs an older TeleQ, tell the user to update TeleQ on the TV.
- If the TV is offline, say so: TeleQ has to be open on the TV.
