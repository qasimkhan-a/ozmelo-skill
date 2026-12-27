# Studio workflow and saved design

## Projects and inputs

Open `/studio` on the local server. Projects opens the project dialog; + opens
imports. Clicking outside the dialog or its close button dismisses it, with a
pending-work warning when needed. Projects can be renamed, duplicated, or deleted.

- Screenshot imports accept PNG/JPEG/WebP: 20 images per project, 10 MB per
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

Design Tools is in the sidebar alongside backgrounds, fonts, and templates.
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
- Templates include Focus, Launch, Walkthrough, Gallery, Duet, Momentum,
  Editorial, Showcase, Magazine, Storyboard, and Dynamic. Basic uses one layout.
  Templates change layout sequences, not the app's captured content.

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
`style.place: "auto"` (set by AI captions) centres the caption in its space and lets a
short one grow; `x`/`y` then shift it from there. `style.design` picks a ready-made caption design (Pro): `highlight`, `two-colour`,
`marker`, `underline`, `label`, `elegant`, `outline`, `pop`, `blocks`, `handwritten`,
`poster`, `bubble`, `gradient`, `ocean`, `neon`, `circled`, `wavy`, `slanted`, `torn`,
`cut-out`, `retro`, `editorial`, `code` or `script`. It brings its own fonts and colours, which `headlineFont`,
`headlineColor` and the other style fields override. `accent` (`#RRGGBB`) recolours it,
`highlight` names the title words it marks (the longest word when unset), and `label` is
the pill text of the `label` design. Never put an award, rating or ranking the app has not
earned in a label or caption; the stores reject it.
`imagePlacements` stores image crops independently; read `src/image-placement.ts`
for its schema before modifying it. `phoneFinish` recolours the phone frame
(`silver`, `dark`, `orange`, or any `#RRGGBB` colour; omit it for the model's own
colour). `phoneModel`,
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
`cross`, `flower`, `hearts`, `face-smile`, `face-grin`, `face-joy`, `face-blush`,
`face-wink`, `face-love`, `face-star`, `face-cool`, `face-kiss`, `face-wow`,
`face-tongue`, `face-think`, `face-nerd`, `face-sleep`, `face-cry`, `face-party`,
`face-angry`, `face-robot`, `thumbs-up`, `clap-hand`, `eyes`, `hundred`, `rocket`,
`gift`, `bell`, `bulb`, `target`, `gem`, `money`, `money-bag`, `chart`, `lock`,
`key`, `calendar`, `clock`, `camera`, `music`, `pin`, `globe`, `coffee`, `sun`,
`moon`, `cloud`, `rainbow`, `balloon`, `popper`, `search`, `game`, `cart`, `chat`,
`book`, `dumbbell`, `pizza`, `ghost`, `paw`, `plane`. Up to 20 layers per scene.

## AI captions

The canvas **AI captions** button opens and focuses the sidebar AI section. It
does not immediately make a paid request. **Suggest captions with AI** sends the
selected screenshot and current captions to the configured provider. Users review
then Apply or Discard. There is currently no custom prompt box, AI layout editor,
or automatic rewriting of screenshot pixels. Language-selection and translation
controls were removed from Studio; existing saved locale data remains supported.

In cloud Studio AI captions are part of Pro (a free account sees the button locked), and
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
