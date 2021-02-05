## Example 1: Get Image on a single post, if Thumbnail is assigned
Put this in the `single.php` file of your theme or a template part, there are used in the single.php, like `content-single.php`

```php
<?php wp_img_resizer_single( 200 ); ?>
```

## Example 2: Also an return of the tumbnail
An example for more felxibility and custom source for your requirements
Put this in the `single.php` file

```php
<?php
$thumb   = get_post_thumbnail_id();
$img_url = wp_get_attachment_url( $thumb,'full' ); //get full URL to image (use "large" or "medium" if the images too big)
$image   = aq_resize( $img_url, 560, 310, TRUE ); //resize & crop the image
?>

<article <?php post_class(); ?> id="post-<?php the_ID(); ?>">

	<?php if ( $image ) : ?>
		<img src="<?php echo $image ?>"/>
	<?php endif; ?>
	
	....
```

## Example 3: Output an gallery
Output an Gallery in WordPress Core Style with an shortcode `[resizer_gallery width='200']`
Put this Shortcode in the content of posts or pages and ready. Only the width-param is an required value.

Also you can use this function for shortcode inside the templates.
```php
<?php
echo do_shortcode( "[resizer_gallery width='200']" );
?>
```

The follow params are possibility:
```php
	// standard, also in WP Core
	'order'      => 'ASC',
	'orderby'    => 'menu_order ID',
	'id'         => $post->ID,
	'itemtag'    => 'dl',
	'icontag'    => 'dt',
	'captiontag' => 'dd',
	'columns'    => 3,
	'size'       => 'thumbnail',
	'include'    => '',
	'exclude'    => '',
	// new for resizer
	'width'      => '',
	'height'     => NULL,
```
If you are use an resized image, there are bigger as the thumbnail, then use also the param `thumbnail` with an bigger format, like `full`. Its important, then the resizer use this image for create an new format with your custom width.

You can use this in the array `$attrs` of the function or inside the shortcode.
```php
wp_img_resizer_gallery( $attr )
```

## Example 4: Output an gallery
If you want to output a gallery, or a slider from a post in custom source, follow the example below on this example or use the functions on the example above.

```php
<?php

$args = array(
	'order'          => 'ASC',
	'post_type'      => 'attachment',
	'post_parent'    => $post->ID,
	'post_mime_type' => 'image',
	'post_status'    => null,
	'orderby'        => 'menu_order',
	'numberposts'    => -1,
);
$attachments = get_posts( $args );
?>

<div id="slider">

<?php
if ($attachments) {
	foreach ($attachments as $attachment) {
		$attachment_url = wp_get_attachment_url( $attachment->ID , 'full' );
		$image = aq_resize( $attachment_url, 600, 350, FALSE ); //resize & retain image proportions (soft crop)
		echo '<div class="slide"><img src="' . $image . '"/></div>';
	}	
}
?>

</div>
```