---
'@sanity-labs/wwwaxe': minor
---

- Keep text in collapsed disclosure panels marked `hidden` or `visibility:hidden`, including Headless UI tab panels that combine `hidden` and `display:none`. Hidden dialogs, menus, and consent banners are still dropped.
- Use `aria-label` as fallback text on list items, links, buttons, and widgets such as radios when their child content is absent or stripped. Size swatches can now appear as `- Size: XXS` and icon-only links as `[Home](/x)`. Labels do not replace text or media that remains.
