Some plugins may convert iframe HTML to a `googlemaps` shortcode when you add an iframe to the _map embed code_ custom field.

AgentPress Listings does not process shortcodes in the _map embed code_ field by default, so no map will appear on the listing.

To process shortcodes in the map field, add this code to your active theme's `functions.php`:

```php
add_filter( 'do_shortcode_tag', 'custom_process_map_shortcode', 10, 2 );
/**
 * Process shortcodes in a listing's map embed code custom field.
 *
 * @param string $output Original shortcode output.
 * @param string $tag Shortcode tag.
 * @return string New shortcode output.
 */
function custom_process_map_shortcode( $output, $tag ) {
	if ( 'property_map' !== $tag ) {
		return $output;
	}
	return do_shortcode( $output );
}
```