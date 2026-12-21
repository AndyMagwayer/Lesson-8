# Lesson-8

## Check why the hero background does not scale

The `.hero` rule in [style.css](style.css) sets `border-style: cover`, which is not a valid border style and does not size an image. When adapting the layout, inspect computed `background-size` to verify that the background, rather than the border, receives the intended cover behavior.
