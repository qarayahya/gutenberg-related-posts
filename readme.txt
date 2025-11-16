=== Gutenberg Related Posts ===
Contributors:       blocklayouts, qarayahya
Tags:               related posts, gutenberg, block, query, taxonomy
Requires at least:  6.3
Tested up to:       6.8
Stable tag:         1.0.0
Requires PHP:       7.4
License:            GPL-2.0-or-later
License URI:        https://www.gnu.org/licenses/gpl-2.0.html

Display posts related to the current post based on categories, tags, or custom taxonomies.

== Description ==

Gutenberg Related Posts adds a powerful "Related Posts" block variation to the core Query block. It intelligently displays posts related to the current post by matching taxonomies like categories, tags, or any custom taxonomies.

= Features =

* **Smart Related Posts**: Automatically finds posts that share taxonomies with the current post
* **Flexible Taxonomy Selection**: Choose specific taxonomies or use all available taxonomies
* **Built on Core Blocks**: Extends the native WordPress Query block
* **Customizable Display**: Use all standard Query Loop features like grid layouts and pagination
* **Excludes Current Post**: Automatically excludes the currently viewed post from results
* **Works on Single Posts**: Designed specifically for singular post views
* **Custom Post Types**: Works seamlessly with any public post type
* **Custom Taxonomies**: Support for all registered public taxonomies
* **No Coding Required**: Simple interface integrated into the block editor

= How It Works =

1. Detects the current post being viewed
2. Retrieves taxonomy terms associated with that post
3. Queries for other posts sharing those terms
4. Displays them using the flexible Query Loop pattern

= Use Cases =

* Display related blog posts based on categories
* Show similar products by tags or custom taxonomies
* Create "You might also like" sections
* Build content discovery features
* Increase page views and engagement

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/gutenberg-related-posts` directory, or install the plugin through the WordPress plugins screen.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. In the block editor, insert the "Related Posts" block from the block inserter.
4. Customize the display and taxonomy filters as needed.

== Frequently Asked Questions ==

= How are related posts determined? =

Related posts are determined by matching taxonomy terms. If you select specific taxonomies (like "category" and "post_tag"), posts must share terms in ALL selected taxonomies. If no taxonomies are selected, posts matching ANY taxonomy term will be shown.

= Can I use this with custom post types? =

Yes! The plugin works with any post type and automatically detects the post type of the current post.

= Can I use custom taxonomies? =

Absolutely. The plugin works with all public taxonomies, including custom taxonomies you've registered.

= Does it work on archive pages or the blog homepage? =

No, the plugin is designed specifically for single post views. It needs a specific post context to find related content.

= Can I customize the layout? =

Yes! The Related Posts block uses the standard Query Loop structure, so you can customize the layout, add/remove post elements, adjust styling, and configure all standard query options.

= Does it exclude the current post? =

Yes, the current post is automatically excluded from the related posts results.

== Changelog ==

= 1.0.0 =

* Initial release