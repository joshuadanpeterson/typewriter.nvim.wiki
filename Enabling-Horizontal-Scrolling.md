# Enabling Horizontal Scrolling

Typewriter can center the cursor horizontally when `enable_horizontal_scroll` is enabled in the plugin configuration.

## Options
- `enable_horizontal_scroll` (boolean, default: true)
  - Enables horizontal centering behavior in Typewriter mode.
- `horizontal_left_offset` (integer, default: 0)
  - Additional left-column offset applied when centering horizontally. Use this to retain left-side context. Set to `0` to disable extra offset.

## Example
```lua
require('typewriter').setup({
  enable_horizontal_scroll = true,
  horizontal_left_offset = 0, -- increase to retain more left context
})
```

## Notes
- Negative values are allowed to pull more left-side content into view; values are clamped so the left column never goes below 0.
