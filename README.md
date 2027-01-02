

## Separate language selection from static labels

The top strip in [index.html](index.html) lists three languages as plain `li` elements. No control changes the page language. Before reusing the strip as a locale selector, connect each available language to its corresponding page or a keyboard-operable switch, and expose the current selection. Test an unavailable language as disabled or omitted rather than a dead control.
