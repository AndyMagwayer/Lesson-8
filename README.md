

## Diagnose the top-strip language layout

The `.top .container` flex layout in [style.css](style.css) aligns the language list and contact links as separate items, but `.top ul` does not declare a horizontal layout. The three language entries in [index.html](index.html) are ordinary list items. If the strip grows vertically, inspect the list itself before adjusting outer flex alignment; apply a separate list flex rule only if a horizontal language row is intended.
