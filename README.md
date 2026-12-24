# Lesson-8

## Document parser recovery

The header and hero markup currently occur before the closing `</head>` in [index.html](index.html). Browsers may repair this by creating an implicit body, making the DOM differ from the source. When adapting the page, move the visual sections into the body and verify that the inspector shows one body containing both sections; inspect structure before changing layout selectors.
