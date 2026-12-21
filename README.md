# hover-glide-image

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Profile motion during continuous pointer movement

Every `mousemove` in [three.js](three.js) starts a four-second Web Animation with forward fill. It does not store or explicitly cancel the previous animation. If a derivative feels sluggish, compare one pointer move with continuous movement; consider reusing one animation or updating the target once per frame before changing the gallery dimensions.
