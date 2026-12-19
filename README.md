# hover-glide-image

## New tiles need placement rules

[main.css](main.css) assigns the tiles individual sizes and positions with numbered `.tile:nth-child(...)` selectors. Adding a tile in [index.html](index.html) alone does not create a new position. Reordering markup also reassigns which artwork receives those coordinates, so check both placement and DOM order.
