# Metadata

With `metadata` on, the panel reads each image's embedded metadata as the slide first loads, and uses it to fill in the fields the slide doesn't set itself. Anything you set in the JSON, config or `data-*` attributes wins, including `alt=""`.

```html
<image-panel src="slideshow.json" metadata></image-panel>
```

| Field | Read from, in order |
| --- | --- |
| `title` | XMP `dc:title`, IPTC Object Name, XMP `photoshop:Headline`, IPTC Headline |
| `description` | XMP `dc:description`, IPTC Caption/Abstract, EXIF ImageDescription |
| `alt` | XMP `Iptc4xmpCore:AltTextAccessibility` (the IPTC alt text field), then falls back to `title` as usual |
| `creator` | XMP `dc:creator`, IPTC By-line, EXIF Artist |
| `copyright` | XMP `dc:rights`, IPTC Copyright Notice, EXIF Copyright |

These are the fields Lightroom, Photoshop, Bridge and most photo managers write.

- JPEG and PNG files are supported.
- Where a field has several languages, the one matching the panel's `lang` is used, falling back to the default.
- Camera placeholders such as "OLYMPUS DIGITAL CAMERA" are ignored.
- Only the file's header is downloaded, up to where the image data starts. This is usually a few tens of KB, in parallel with the image itself. It's a separate request, though, so it's off by default.
- Images on another origin need CORS headers (`Access-Control-Allow-Origin`) for their metadata to be read. Without them, the slide still shows, just without the extra fields, and a warning is logged.
- Metadata is read from `src`, not from `srcset` candidates, since resized copies often have their metadata stripped.
- Fields are filled in by the time `slideload` and `slidechange` fire for that slide. Slides that haven't loaded yet don't have them, and before the first load their `alt` isn't set yet either.
