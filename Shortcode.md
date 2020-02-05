This plugin includes the [shortcodes](https://codex.wordpress.org/shortcode) noted below, which you can add to your post content to display {{what?}} dynamically.


## `[rss-feed]`

Displays a stylized list of results from an RSS feed.

### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>layout</td>
            <td>Layout to use for this RSS feed.</td>
            <td>default</td>
        </tr>
        <tr>
            <td>list_title</td>
            <td>Title to display above the RSS feed. Leave blank to omit.</td>
            <td></td>
        </tr>
        <tr>
            <td>url</td>
            <td>URL that points to a valid RSS feed.</td>
            <td></td>
        </tr>
        <tr>
            <td>offset</td>
            <td>Number of feed items that should be skipped. Leave blank or set to 0 to start from the first item in the feed.</td>
            <td>0</td>
        </tr>
        <tr>
            <td>limit</td>
            <td>The maximum number of feed items to return. Note that, for performance reasons, no more than 50 results can be returned at a time.</td>
            <td>4</td>
        </tr>
    </tbody>
</table>
