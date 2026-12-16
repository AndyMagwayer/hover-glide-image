# hover-glide-image

## What moves when the pointer moves

Despite its filename, [three.js](three.js) is plain DOM code. It normalizes the pointer position to the viewport, calculates how far the gallery extends beyond it and animates a translation over four seconds. Tile zoom is separate, in [main.css](main.css). Check the gallery dimensions first if no panning happens on a wide screen.
