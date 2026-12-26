# Hover glide gallery

See [index.html](index.html), [main.css](main.css), and [three.js](three.js) for the markup, styling, and pointer behavior.

## Provide a usable alternative to hover

The default `.tile > img` rule sets `opacity: 0`; only `.tile:hover > img` reveals the image. The tiles are noninteractive `div` elements in the HTML, so a keyboard user cannot tab to an equivalent reveal. Touch also has no reliable persistent hover interaction. When adapting the gallery, offer a static visible grid on non-hover devices or a keyboard-operable reveal, and test with a keyboard and emulated touch before treating the artwork as accessible.
