# Lesson-8

## Why the hero text frame may be invisible

The `.hero .block` rule in [style.css](style.css) sets `border: #c8a35f` but does not select a visible border style. Color alone leaves the shorthand's style at its default of `none`. Inspect the computed border style and width on the text block before changing its padding or background. If the design calls for a frame, specify a width and style as well as the color (for example, `border: 1px solid #c8a35f`).
