# YouTube Thumbnail Dark-Mode (`#0f0f0f`) Contrast & Safe-Zone Reference

A lightweight MIT-licensed HTML5/JS reference utility and spec sheet for checking YouTube thumbnail border luminance against YouTube's `#0f0f0f` dark-mode feed and verifying bottom-right duration timestamp safe zones on mobile and desktop.

## Live Browser-Local Tool

Run full side-by-side home feed A/B previews, `#0f0f0f` dark-mode contrast checks, and mobile crop overlays with zero uploads or signup:

- **YouTube Thumbnail Checker**: https://testthumbnail.com/youtube-thumbnail-checker
- **Dark-Mode (`#0f0f0f`) Thumbnail Tester**: https://testthumbnail.com/dark-mode-thumbnail-tester
- **YouTube Thumbnail A/B Feed Previewer**: https://testthumbnail.com/youtube-thumbnail-ab-test
- **Main Workspace**: https://testthumbnail.com/

## Rec. 709 Border Luminance Check Formula

To prevent dark subjects or shadows from bleeding into YouTube's `#0f0f0f` background (`L ≈ 0.0047`), sample the outer 4% border pixels and compute relative luminance:

```js
function relLuminance(r, g, b) {
  const [rs, gs, bs] = [r, g, b].map((v) => {
    const c = v / 255;
    return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
  });
  return 0.2126 * rs + 0.7152 * gs + 0.0722 * bs;
}
```

## License

MIT
