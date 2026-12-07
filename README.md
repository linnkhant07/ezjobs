# Pocket Agent project website

This standalone static site presents the UCLA CS 188 final project. It requires no API keys, dependencies, or build step. Open `index.html` directly to preview it. The [application itself](https://github.com/ucla-cs188-fall26/automating-job-applications) lives in the class repository.

## Add project evidence

Place JPG, PNG, or WebP files in `assets/`. In `index.html`, find the ID for the item you want to update:

| Item | ID |
| --- | --- |
| Sketch photos | `sketches-slot` |
| Storyboard photos | `storyboard-slot` |
| Three parallel prototypes | `prototype-a-slot`, `prototype-b-slot`, `prototype-c-slot` |
| Prototype selection and reason | `prototype-decision-slot` |
| Second walkthrough findings | `walkthrough-two-slot` |

For each photo or screenshot, replace the `<div class="asset-preview">…</div>` in that slot with an image. Keep the figure and update its caption. The image and placeholder use the same frame.

```html
<img src="assets/storyboard.webp" alt="Describe the steps shown on the storyboard" loading="lazy">
```

For multiple photos, duplicate the `<figure class="artifact">` within its grid and give each figure a unique ID. For the prototype comparison, update the three titles and add a short description and observed participant response under each. Use the decision slot for the chosen version, why it was chosen, and what the comparison taught the team. Replace the pending sentence under the Parallel prototypes heading with a brief description of what the versions explored. Add anonymized findings and the team's response in the second walkthrough slot.

## Publish changes

Push edits to `main` in the [website repository](https://github.com/linnkhant07/pocket-agent-site). GitHub Pages serves the root of that branch at [the project site](https://linnkhant07.github.io/pocket-agent-site/).

The embedded Greenhouse demo starts at 1:47 and ends at 3:43 of the original scenario recording. The nearby YouTube link opens the full recording with both scenarios.
