The UCF RSS Feed Plugin utilizes a unique layout system that makes it easy to customize how feeds are displayed on your site.

All of the layouts listed below are available with this plugin out-of-the-box.  With a little bit of custom code in your theme's functions.php file (or another plugin), you can change a certain part of how something is displayed, or create a totally custom layout.


## Navigation

- [Included layouts](#included-layouts)
- [Adding or editing an existing layout](#adding-or-editing-an-existing-layout)

-----

## Included layouts

See the [[Actions and Filters]] page for more information about the layout hooks listed below.

### Default layout
**Layout slug:** `default`

Displays a basic bulleted list of article titles, linking to each external article.

#### Layout hooks
- `ucf_rss_display_default_before`
- `ucf_rss_display_default_title`
- `ucf_rss_display_default`
- `ucf_rss_display_default_after`


### Thumbnail layout
**Layout slug:** `thumbnail`

Displays a stylized list of articles, showing the article publish date and (optional) thumbnail on the left, and article title (linked) and description to the right.  (Contents are centered on smaller screens).

#### Layout hooks
- `ucf_rss_display_thumbnail_before`
- `ucf_rss_display_thumbnail_title`
- `ucf_rss_display_thumbnail`
- `ucf_rss_display_thumbnail_after`

-----

## Adding or editing an existing layout

When you can't accomplish the customizations you need using CSS overrides, editing any of the [existing layouts listed above](#included-layouts) or creating a new layout is as easy as overriding one or more standard [WordPress filters](https://codex.wordpress.org/Plugin_API#Hooks:_Actions_and_Filters).  **Adding or editing layout hooks will require a developer who can edit your theme or custom plugin.**

Layout hooks in this plugin follow this naming structure:

`ucf_rss_display_LAYOUTSLUG_...`

where `LAYOUTSLUG` corresponds to the "layout slug" listed under any of the layouts listed above.

Layout hooks are broken out into parts, making it easy to change small chunks of a layout while letting the plugin control the rest.  For instance, if you want to just override how the `thumbnail` layout's title is displayed, your theme or plugin could hook into `ucf_rss_display_thumbnail_title` and modify what's returned.

To view the full list of available layout hooks that can be overridden, check out our [[Actions and Filters docs|Actions and Filters]].

### Adding a new layout

You can create a new layout that utilizes any of the [[layout hooks|Actions and Filters]] provided by this plugin.  By default, all layouts will use the display logic for the `default` layout.  Any unique, layout-specific filters you add will be used in favor of the `default` layout functions.

Before creating a new layout filter, you should pick a slug for your new layout.  Layout slugs may contain **letters, numbers, and underscores only**.  In the examples below, we'll use the layout slug `mylayout`.

To register a new layout, hook into `ucf_rss_get_layouts` in your theme/plugin, like so:

```php
function get_rss_layouts( $layouts ) {
    $layouts['mylayout'] = 'My Layout';
    return $layouts;
}

add_filter( 'ucf_rss_get_layouts', 'get_rss_layouts', 10, 1 );
```

Next, define a series of layout filters for your new `mylayout` layout:

```php
// Before
function display_mylayout_before( $content, $items, $args ) {
    return '<div class="ucf-rss-feed ucf-rss-feed-mylayout">';
}

add_filter( 'ucf_rss_display_mylayout_before', 'display_mylayout_before', 10, 3 );

// Title
function display_mylayout_title( $content, $items, $args ) {
    $formatted_title = '';

    if ( $args['list_title'] ) {
        $formatted_title = '<h2 class="ucf-rss-title">' . $args['list_title'] . '</h2>';
    }

    return $formatted_title;
}

add_filter( 'ucf_rss_display_mylayout_title', 'display_mylayout_title', 10, 3 );

// Inner content
function display_mylayout( $content, $items, $args ) {
    if ( ! is_array( $items ) && $items !== false ) { $items = array( $items ); }
    ob_start();
?>
    // Loop through $items and define custom markup for each item here.
    // See existing "default" and "thumbnail" layouts for examples.
<?php
    return ob_get_clean();
}

add_filter( 'ucf_rss_display_mylayout', 'display_mylayout', 10, 3 );

// After
function display_mylayout_after( $content, $items, $args ) {
    return '</div>';
}

add_filter( 'ucf_rss_display_mylayout_after', 'display_mylayout_after', 10, 3 );
```

That's it!  Now you should be able to utilize the new `mylayout` layout on posts/pages:

`[rss-feed url="..." layout="mylayout"]`
