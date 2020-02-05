# This documentation is a work in progress.  Please check back later.

This plugin includes the following action and filter hooks, which developers can utilize in a theme or other plugin to override specific markup or functionality.

Filters are the primary means of creating and editing layouts in this plugin.  For the full list of available layouts included in this plugin, as well as more information about this plugin's layout system, please see our [[Layouts docs|Layouts]].

## Navigation

### Layout hooks
- [`ucf_rss_display_default_before`](#ucf_rss_display_default_before)
- [`ucf_rss_display_default_title`](#ucf_rss_display_default_title)
- [`ucf_rss_display_default`](#ucf_rss_display_default)
- [`ucf_rss_display_default_after`](#ucf_rss_display_default_after)
- [`ucf_rss_display_thumbnail_before`](#ucf_rss_display_thumbnail_before)
- [`ucf_rss_display_thumbnail_title`](#ucf_rss_display_thumbnail_title)
- [`ucf_rss_display_thumbnail`](#ucf_rss_display_thumbnail)
- [`ucf_rss_display_thumbnail_after`](#ucf_rss_display_thumbnail_after)

### Other hooks
- [`ucf_rss_style_deps`](#ucf_rss_style_deps)
- [`ucf_rss_get_layouts`](#ucf_rss_get_layouts)
- [`ucf_rss_has_shortcode`](#ucf_rss_has_shortcode)

-----

