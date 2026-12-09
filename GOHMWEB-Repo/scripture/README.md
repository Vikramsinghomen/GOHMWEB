# Scripture artwork (Verse of the Day)

Drop the art for the **Verse of the Day** sub-service here. The app tries these
paths in order and silently falls back, so you can ship before the art is
finished.

```
scripture/<tradition>/<reference-slug>.webp   ← per-verse
scripture/<tradition>/default.webp            ← per-tradition fallback
```

* `tradition` is one of `gita`, `mahabharat`, `ramayan`, `bible`.
* `reference-slug` is the API `reference` lower-cased with every run of
  non-alphanumerics replaced by `-`:
  * `2.47` → `2-47`
  * `12:13` → `12-13`
  * `john-3-16` → `john-3-16`
  * epic thematic refs are already slugs: `anger-1`, `grief-2`, …
* Extensions: **WebP first**, then `jpg`, then `png`. The app tries all three
  for the per-verse file and again for `default`.
* An entry can pin a custom file through its `artwork_key` column
  (`gita/2-47-special`); that path is tried before everything above.

Recommended size: **1440×1920 (3:4)**, sRGB, ≤ 300 KB for WebP. The screen
crops with `BoxFit.cover` and applies a dark scrim, so keep the subject clear of
the top and bottom edges where the quote and controls sit.

Parse errors, missing files and non-200 responses are all handled — the verse
still renders on a gradient.

Verify one file returns 200 after deploying:

```
https://www.greatohm.com/scripture/gita/2-47.webp
```
