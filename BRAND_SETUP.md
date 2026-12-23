# Set up a video brand with the user

Start a session with **“Use `BRAND_SETUP.md` to help me set up my video brand.”**

## Start with what the user already has

Read [AGENTS.md](AGENTS.md), [brand.json](brand/brand.json), [preferences.md](brand/preferences.md), and [reference notes](reference/notes.md). Check the available files in `brand/assets/` and `reference/`. Use any brand kits, links, images, or notes the user already supplied. If the workspace contains another brand, ask whether the user wants to restyle it or replace it as the shared default. Carry over its brand-specific choices only when the user wants them.

Start the conversation with a few questions the user can answer in their own words. Use the user's language and skip anything they already answered. For example, ask these together if the answers are missing.

- What name should appear on your videos, who are they for, and what should they feel like?
- Do you want a **light**, **dark**, or **custom** look? If custom, describe it in your own words or share something that looks close. What part of it feels right to you?
- Do you have a logo, brand guide, or site I can use? Attach what you have or point me to the files. If you want videos without a logo, say so.

## Request files and links separately from design choices

| What to ask for | What to do with it |
| --- | --- |
| Logo files and variants | Ask for the original SVG or a high-resolution PNG with transparency if available. Use a supplied JPEG or other usable original when it suits the background. Ask which version to use on light and dark surfaces if that is unclear. |
| Existing brand guide, palette, website, or screenshots | Use these to identify candidate colors, type, and imagery. Ask which source to follow when they disagree. Present any sampled colors as proposed choices for the videos. |
| Fonts and supporting files | Ask for the font names and any licensed files the user can supply when specific fonts are important. If a font is unavailable or lacks the needed script coverage, propose a suitable fallback. |
| Video references, photography, or other approved visuals | Ask the user to point out specific moments or details they want to carry over. A short description is enough if they do not have timestamps. |

For each item, accept an attachment, a readable local path, or a link the agent can open. If a file cannot be accessed, explain which item is missing and ask for an accessible copy only if that item affects the setup. Let the user choose to continue with no logo, no reference clips, or proposed defaults for colors and fonts.

## Talk through the visual decisions

Use this list to guide follow-ups over several turns. Propose defaults for decisions the user delegates.

- **Theme and palette.** Agree on the main background, cards or surfaces, readable text, and a focal accent. Talk through any gradients, texture, photos, or alternation between light and dark. Pick the caption pill color and the colors for resting and active words.
- **Logo usage.** Agree on which version appears, on what background, and when. Ask whether the logo belongs on an end card, at selected moments, throughout the video, or nowhere. Capture any size, clear-space, or tagline rules.
- **Type and language.** Confirm the spoken and caption languages, any mixed-script needs, and the type treatment for headlines, supporting text, and captions. Hebrew is the workspace default. Use the chosen language and direction, including RTL and isolated LTR spans when applicable.
- **Editing preferences.** Find out how the user likes pacing, transitions, motion, B-roll, and graphics. Ask what feels excessive or off-brand. Discuss music and sound effects if the user has a preference.
- **Voice and recurring content.** Capture the audience, tone, CTA wording or placement, and any recurring elements or things to avoid. Record preferred references and what the user likes about each one.

Translate subjective words into concrete choices and check them back with the user. For example, if they want a warm dark look, propose charcoal surfaces, warm white text, and a muted coral accent. Ask whether the background should feel more like a matte studio or a photo with subtle lighting. If words alone leave a meaningful choice unresolved, offer two small visual samples showing the same headline, logo placement, and caption pill with one active word. Ask what to keep or change, then refine the proposed direction. Continue until the user confirms it or delegates the remaining decisions.

## Save the agreed template

Before writing shared defaults, summarize the proposed palette, fonts, logo variants and placement, and editing preferences. Call out any optional assets still pending and the fallback for each. Show any decisions the user delegated and ask them to confirm the direction if they have not already done so.

1. Update [brand.json](brand/brand.json) using its existing structure. Map the agreed palette to the existing color roles, including `colors.captionText` and `colors.captionHighlightText`. Set the font families in `fonts` and list any packaged font files in `fonts.files`. Use `logo` for the default mark and `logoOnLight` for the light-surface variant when supplied. Leave the optional logo fields unset when the user chooses no logo.
2. Copy the selected assets into `brand/assets/` and use paths relative to `brand/` in the JSON. Preserve original files. When a local stylesheet is part of the brand, keep its colors and fonts in sync with the JSON, include the referenced font files and license files, and set `stylesheet` to its local path. Update the asset inventory if it describes files the new template uses or replaces.
3. Update [preferences.md](brand/preferences.md) with the approved creative direction, logo placement, typography, caption treatment, pacing, visual style, audio preferences, and any requirements to avoid. Preserve the fixed composition zones and production rules in [AGENTS.md](AGENTS.md). Let the current video brief take priority over these brand defaults.
4. Update [reference notes](reference/notes.md) when the user supplies references. Record the file or link, scene or timestamp when known, and the technique to adapt. Keep reference originals as supplied.
5. Parse the final JSON and check that every configured local path exists, including files loaded by the stylesheet. Inspect the logo against each surface where it will appear. Check text and both caption word states against their backgrounds, and verify the chosen fonts cover the required languages. Check for leftover references to a replaced brand in the files used by the new template.

Close with links to the saved configuration and preferences, a short description of the agreed look, and any assets still pending. This setup is complete when the shared brand is ready for the next video brief.
