# Studio workflow and saved design

## Projects and inputs

Open `/studio` on the local server. Projects opens the project dialog; + opens
imports. Clicking outside the dialog or its close button dismisses it, with a
pending-work warning when needed. Projects can be renamed, duplicated, or deleted.

- Screenshot imports accept PNG/JPEG/WebP: 50 images per cloud project (20 per local import), 10 MB per
  image, 60 MB total per upload. Adding images preserves existing designs.
- Cloud Studio (studio.ozmelo.com) captures APKs too, from the projects dialog's
  **Capture an Android app** panel: Chrome or Edge on a computer connects to the
  USB phone directly (WebUSB), so nothing is installed. Close adb or Android
  Studio first; only one program can hold the phone's USB debugging.
- APK imports in local Studio use the local Android worker. Set `OZMELO_ANDROID_SERIAL` before
  server startup when choosing a device. Install Android SDK platform-tools and
  build-tools; set `ANDROID_HOME` if needed. No virtual device is needed for a
  connected authorized phone.
- Discovery currently has limits of 30 screens, 80 routes, five navigation
  levels, and eight minutes; partial discovery is reported. Do not promise all
  screens. Of the captured screens, the best eight form the project; sign-in,
  error, empty, loading and near-duplicate screens are set aside and can be
  added back. Manual **Capture current phone screen** appends the phone's current
  screen without automating navigation.
- The optional **Sign in to the app** fields take a test account the user enters
  themselves. It is typed into the app's own email/username and password form and
  never saved; codes, CAPTCHAs, and Google/Apple sign-in stop the mission.
- iPhone frames and exports work with supplied images. Selecting iPhone or
  uploading an APK does not capture an iOS app. The legacy iOS flow pipeline is
  separate and uses a simulator on macOS.

Mission projects live in `out/missions/<id>/` under the server config's directory.
Inspect the project to find its generated config, captures, and design sidecar.
Do not hand-edit generated module syntax or guess project IDs. Existing generated
configs are used for rendering; image projects do not need runnable capture flows.

## Editing

Design Tools is in the sidebar alongside backgrounds, fonts, templates and layouts.
Choose an image by thumbnail to edit its headline/subtitle and styling.

- Headline/subtitle fonts and weights are independent. Poppins includes Regular,
  Medium, Semibold, Bold, Extra bold, and Black. Abril Fatface is a display serif
  with a regular cut; other families use their available cuts or font fallback.
  While a font list is open, hovering or arrowing onto a font shows it on the
  canvas; only a clicked choice is saved.
- Caption text is an overlay. Text baked into an imported screenshot is not
  extracted into editable layers. Change the source screenshot or app to alter it.
- Click artwork for a full-size preview. **Move text** drags captions. **Move
  phone** drags the phone composition; arrow keys nudge it and Shift increases
  the step. Phone position sliders and Reset are in Design Tools. Paired phones
  move together. Positions persist and affect exported images.
- Click the screenshot image inside the preview to pan, zoom, scroll, replace,
  or reset the image inside the phone. **Save image** commits that crop. This is
  separate from moving the whole phone within the artwork.
- In cloud projects the bin icon above a screenshot deletes it, and **Delete N**
  in the canvas toolbar deletes the selected ones, after a confirmation. This is
  permanent, Undo does not restore it, and a project keeps at least one screenshot.
- The phone-model picker includes Samsung, Pixel, and iPhone designs. These are
  schematic frames; choosing one changes artwork, not the connected device.
- **Layouts** in Studio are the CLI's `--template` keys. They include Focus, Launch, Walkthrough, Gallery, Duet, Momentum,
  Editorial, Showcase, Magazine, Storyboard, and Dynamic. Basic uses one layout.
  They change layout sequences, not the app's captured content.

- **Templates** in Studio (Pro) are the 1,010 ready-made designs. They restyle every screenshot in one click: colours and
  drawn shapes, caption design, layouts and phone colour. Captions, stickers and
  images stay, and everything can still be changed. From the command line, add
  `--design <key>` to `ozmelo frame`, `push` or `all`; `ozmelo help` lists the keys.
  Seventy are premium styles: Keynote (clean product-launch looks), Glass, Clay, Soft UI and Bold;
  some of them turn the phone in 3D.
  A hundred are made for a kind of app or a season: food, fitness, travel, kids, music, seasons,
  retro, patterns, money and work, and space.
  Three hundred and sixty are art styles, ten of each, such as stained glass, watercolour, low
  poly, Bauhaus, Art Deco, tartan, knitwear, skylines, pixel scenes, star maps and fireworks.
  A hundred and fifty more are themes: love, sports, coffee, sweets, camping, tools, security,
  chat, news, sleep, farm, science, party, winter and spooky.
  Offer two or three that suit the app's mood and colours rather than the whole list.
  Picking a background afterwards removes the design's colours and shapes.

- **Devices** are iOS (iPhone), Android phone, iPad, Android tablet and laptop (tablets and laptops
  are Pro). Phones and tablets are upright or in **Landscape**; a laptop is always wide, takes wide
  screenshots of a website or a Mac app, and exports at 2880 × 1800 for the Mac App Store. Phone,
  tablet and laptop screenshots need separate projects: Apple requires 13-inch
  iPad screenshots of the iPad app, not phone captures in an iPad frame. In the sidecar these are
  `phoneModel` (`ipad-pro-13`, `ipad-pro-11`, `ipad-air-13`, `ipad-air-11`, `ipad-11`, `ipad-mini`,
  `galaxy-tab-s11-ultra`, `galaxy-tab-s11`, `galaxy-tab-s10-fe`, `pixel-tablet`, `oneplus-pad-3`,
  `xiaomi-pad-7`, `lenovo-idea-tab-pro`, `macbook-pro-proled-14`,
  `macbook-pro-proled-16`, `macbook-pro-14`, `macbook-pro-16`, `macbook-air-13`, `macbook-air-15`,
  `macbook-neo`, `dell-xps-14`, `dell-xps-16`, `surface-laptop-8-13`, `surface-laptop-8-15`,
  `thinkpad-x1-carbon`, `zenbook-s14`, `galaxy-book6-pro-14`, `galaxy-book6-pro-16`,
  `omnibook-ultra-14`) and `"landscape": true`.
- **3D angle** under Frame (Pro, phones and laptops but not tablets) turns the device in space. A laptop
  shows its keys, trackpad and ports, best from above: `phoneTurn` 30 with `phoneTilt` -26 (a laptop's
  tilt goes no higher than 6). A phone turns with its
  real thickness, buttons, charging port and speakers: ready angles (**Port left** and **Port right**
  show the port), a phone to drag, and three sliders. It changes the selected screenshots, or all of them. **Turn 3D** on a
  selected screenshot does the same by dragging. In the sidecar it is `phoneTurn` and `phoneTilt`
  (-60 to 60 degrees) and `phoneRoll` (-90 to 90) in a scene's `style`. The hand is hidden on a
  turned phone.
- **Banner**, **Mockups** and **App icon** under Add make the 1024 × 500 Google Play feature graphic,
  phone pictures with a clear or coloured background, and 1024/512 px app icons (Pro). An agent
  makes the banner with `ozmelo banner --headline "…" --subhead "…" --style right`
  (`right`, `pair`, `sides` or `text`), written to `out/banner/<locale>/feature-graphic.png`.
- **Phone video** under Add (Pro to download; phones, upright projects) makes a silent MP4 of the
  screenshots on a moving 3D phone: eight templates, tall, square or wide, with the user's own
  text and colours. It is made in the browser, so only the user can save it; there is no command
  for it. It is for social posts, a website or YouTube (Google Play); never offer it as an App
  Store preview, which must be a plain screen recording.
- **Laptop video** takes its place in a laptop project, with four templates: Lid opens, Laptop with
  phone (add the phone's screenshot from the computer), Page tour and Gentle loop.

### Saved values

The sidecar is `ozmelo.design.json`, adjacent to each project's config. Preserve
unrelated fields when changing it. Relevant values include:

```json
{
  "template": "launch",
  "fontFamily": "\"Poppins\", system-ui, sans-serif",
  "copy": {
    "actual-scene-id": {
      "headline": { "en-US": "Your headline" },
      "subhead": { "en-US": "Your subtitle" },
      "style": {
        "headlineFont": "\"Poppins\", system-ui, sans-serif",
        "headlineWeight": 700,
        "subheadWeight": 400,
        "scale": 1,
        "x": 0,
        "y": 0,
        "phoneX": 0.1,
        "phoneY": -0.05
      }
    }
  }
}
```

Use actual scene IDs and existing locale keys, not these placeholders. Caption
`x`/`y` range from -0.5 to 0.5; `phoneX`/`phoneY` range from -1 to 1, as fractions
of tile width/height added to template placement. Positive x moves right; positive
y moves down. Font weight is normalized to hundreds between 100 and 900. Defaults
are headline 700 and subtitle 400. Text scale is 0.5–2; colors are six-digit hex.
`style.place: "auto"` (set by AI Design) centres the caption in its space and lets
a short one grow; `x`/`y` then shift it from there. `style.design` picks a
ready-made caption design (Pro): `highlight`, `two-colour`, `marker`, `underline`,
`label`, `elegant`, `outline`, `pop`, `blocks`, `handwritten`, `poster`, `bubble`,
`gradient`, `ocean`, `neon`, `circled`, `wavy`, `slanted`, `torn`, `cut-out`,
`retro`, `editorial`, `code` or `script`; or a whole-letter effect: `fx-vlog`,
`fx-double`, `fx-sticker`, `fx-3d`, `fx-3d-white`, `fx-comic`, `fx-arcade`,
`fx-level-up`, `fx-chrome`, `fx-gold`, `fx-rose-gold`, `fx-fire`, `fx-ice`,
`fx-neon-sign`, `fx-neon-tube`, `fx-glitch`, `fx-echo`, `fx-seventies`, `fx-candy`,
`fx-colour-words`, `fx-sunset`, `fx-aurora`, `fx-bubblegum`, `fx-hollow`,
`fx-split`, `fx-stripes`, `fx-slime`, `fx-cinema`, `fx-headline`, `fx-cotton`
(`fx-neon-sign` and `fx-neon-tube` need a dark background). It brings its own fonts
and colours, which `headlineFont`, `headlineColor` and the other style fields
override. `accent` (`#RRGGBB`) recolours it, `highlight` names the title words it
marks (the longest word when unset), and `label` is the pill text of the `label`
design. Never put an award, rating or ranking the app has not earned in a label or
caption; the stores reject it.
`backdrop` is the ready-made design whose colours and shapes fill the tiles; it sets
only those, so use `--design` or Studio to apply the whole look.
`imagePlacements` stores image crops independently; read `src/image-placement.ts`
for its schema before modifying it. `phoneFinish` recolours the phone frame
(`silver`, `dark`, `orange`, or any `#RRGGBB` colour; omit it for the model's own
colour). The iPhone 18 Pro (`iphone-18-pro`) and 18 Pro Max (`iphone-18-pro-max`) come in Burgundy (omit it), Glacier
(`#a5b5cb`), Silver (`silver`) and Black (`dark`). `phoneModel`,
`phoneFinish`, `order`, `sceneLayouts`, and other fields must be preserved when
making a caption-only edit.

`layers` holds the **Layers** tab's free text and stickers per scene id, drawn
over the phone in the preview and the export alike (schema and defaults in
`src/layers.ts`):

```json
{
  "layers": {
    "actual-scene-id": [
      { "kind": "text", "id": "promo", "text": { "en-US": "50% OFF" },
        "x": 0.05, "y": 0.5, "width": 0.45, "size": 0.045, "weight": 700,
        "align": "center", "rotate": -8, "color": "#25352e", "background": "#d5ef80" },
      { "kind": "sticker", "id": "star", "src": "ozmelo.stickers/<uuid>.png",
        "x": 0.6, "y": 0.66, "width": 0.3, "rotate": 0 }
    ]
  }
}
```

`x`/`y` are the box's top-left as fractions of the tile (-0.5..1.5); `width` and
text `size` are fractions of the tile width. A sticker `src` is a file the Studio
saved under `ozmelo.stickers/` beside the config (POST an image to `/api/stickers`
to add one); in a cloud project it is the uploaded sticker image's id. Never point
`src` outside the project. A `{ "kind": "art", "art": "burst" }` layer is one of
Studio's built-in stickers (Pro), with optional `text` per locale and a `#RRGGBB`
`color`; never put an award, rating or ranking on one unless the user confirms the
app really earned it. Keys: `burst`, `seal`, `round`, `pill`, `outline-pill`, `tag`,
`bubble`, `shield`, `ribbon`, `flag`, `bookmark`, `slant`, `laurel`, `laurel-star`,
`medal`, `trophy`, `crown`, `arrow-curve`, `arrow-loop`, `arrow-straight`,
`chevrons`, `star`, `sparkles`, `heart`, `bolt`, `flame`, `check`, `ring`, `rays`,
`confetti`, `pow`, `ticket`, `note`, `chip-ai`, `thought`, `toggle`, `stamp`,
`banner`, `arrow-down`, `arrow-both`, `arrow-spring`, `cursor`, `underline`,
`cross`, `flower`, `hearts`.
There are also 353 emojis, such as `emoji-rocket`: see [Emoji keys](emojis.md). Up to 20
layers per scene.

## AI Design

The **AI Design** button on the canvas starts at once: it sends the first ten screenshots with
their current captions to the configured provider, writes a title and subtitle for each, and
offers six ready-made designs that suit the app's subject and colour, with three title styles. A
project that still has its starting look gets the best design at once. It costs one credit per
screenshot (Pro). **Cancel**, or a failure, keeps the finished screenshots and offers to continue
with the rest; Undo brings the old look back. There is no custom
prompt box, and screenshot pixels are never changed.
The language buttons under **Text** show, add (**+**) and remove the project's languages. Adding
one can translate the first language's captions with AI (Pro, one credit per language, not per
screenshot). Check the wording with a native speaker when it matters. An agent can also write
translations itself into `copy.<scene>.headline.<locale>` and list the codes in `locales`; the
export has one folder per language. Right-to-left languages and Thai are not offered yet.

In cloud Studio AI Design is part of Pro (a free account sees the button locked), and
each one costs the user one AI credit (the button shows how
many are left). When they run out, tell the user and show the "Get more credits" link;
never buy credits or change plans for them.

For local Vite development, put server-only settings in `studio/.env.local`:

```dotenv
OZMELO_AI_PROVIDER=deepseek
OZMELO_AI_MODEL=deepseek-flash
DEEPSEEK_API_KEY=
```

Have the user supply their key privately and restart the server after changes.
Never print keys, commit this file, or use a `VITE_` prefix. For the built server,
provide these variables in the process environment; do not assume Vite's env-file
loader runs there. Provider authentication and quota errors are shown in the UI.
Coding agents can author captions themselves without invoking this paid API.

## Export and boundaries

Wait for Saved before exporting. The export panel offers iPhone 6.9-inch
(1320×2868), iPhone 6.5-inch (1242×2688), and Google Play (1080×1920), or the current
preview size. Export uses saved captions, fonts, crops, and phone positions and
includes saved locales. Verify the actual PNGs/ZIP when asked for deliverables.

The current server is a local single-user tool. A landing page or studio subdomain
does not provide authentication, account isolation, or remote USB access. Those
must be implemented before offering public multi-user capture. The bundled skill
and CLI do not deploy or publish themselves.
