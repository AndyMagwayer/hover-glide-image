# hover-glide-image

## Check panning when the gallery fits the viewport

[three.js](three.js) calculates movable room from gallery dimensions minus viewport dimensions. If an adaptation shrinks the gallery to fit the viewport on one axis, test that axis separately; the difference can be zero or negative. In that case clamp the travel before applying the pointer-driven translation.
