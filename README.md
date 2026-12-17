# hover-glide-image

## Change the tile hover and image hover separately

[main.css](main.css) has both `.tile:hover` and `.tile:hover > img`. The second selector expects the image to be a direct child. If wrapping an image for a caption preserves the tile effect but loses its inner effect, inspect the new hierarchy and update the direct-child selector accordingly.
