---
name: design-sampler
description: Build a local shortlist dashboard for comparing visual options such as themes, typography, palettes, wallpapers, UI concepts, or layout variants. Use when a user wants a browsable preview gallery before choosing what to implement.
---

# Design sampler

- Resolve previously submitted picks against their original batch before replacing a gallery. Keep stable option IDs in the manifest and visible numbers within a batch. Include the batch name and IDs in copied picks when there is more than one batch.
- Choose a representative specimen and change only the design variable under evaluation. For type, use the same text and scale. For code themes, extract real highlights from the editor. For layouts, show the same content and viewport. Preview primary assets directly where possible and label any approximations.
- Exclude known rejected or already tried options when asked for fresh choices. Deduplicate both source identifiers and visual results. Group large sets using meaningful visual categories.
- Use the bundled [standalone dashboard](assets/dashboard.html) for rendered images, swatches, or text specimens. Replace the JSON inside the catalog script. Each option needs an id and title. Optional keys are category, image, alt, colors, specimen, font, source, and note. Image and font paths resolve relative to the published dashboard. The font field is a CSS font family, so declare bundled webfonts with CSS as needed. For editor or interactive UI previews, adapt the renderer while retaining equal comparison and selection.
- Publish the gallery locally, verify that its assets load, and provide a direct link. Check that choosing, filtering, enlarging and copying behave as expected. Apply or install picks only when the user asks for that step.
