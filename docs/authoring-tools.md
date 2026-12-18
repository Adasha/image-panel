# Authoring tools

For tools that build or preview slideshows, `image-panel/authoring` exports the helpers the panel uses internally, so a preview crops and places images as the panel will:

```js
import {parseFocalPoint, parseFocalRange, placeFocalPoint, coverPanel, readMetadata} from 'image-panel/authoring';

parseFocalPoint('left 30% top 20%');   // [0.3, 0.2], or null if it isn't a focal point
const fields = await readMetadata('boat.jpg');   // {title, description, alt, creator, copyright}, as found
```

It also exports `focalMotion`, `motionCoverZoom` and `clampEasing`. Use them on your own elements rather than the panel's slides. Like the rest of the API, they may change before 1.0.
