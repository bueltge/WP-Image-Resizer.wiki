## Retrieve an image to represent an url on the fly
```php
	/**
	 * Retrieve an image to represent an url on the fly
	 *
	 * @param  array $args Array with
	 *                     url    => path to the image
	 *                     width  => Optional, Width of image result, Use on default the settings values
	 *                     height => Optional, Height of image
	 *                     crop   => Optional, Whether to crop image or resize. | default is FALSE
	 *                     retina => Optional boolean for creating images that are double the width and height. | default is FALSE
	 *                     single => Optional, true for single url on return $image, false for Array | default is TRUE
	 *
	 * @return array|string $image Array with url, width, height
	 */
	wp_img_resizer_src( $args = array() )
```

## Get an HTML img element representing an image url
```php
	/**
	 * Get an HTML img element representing an image url
	 *
	 * @param Array|string $args Array with
	 *                           url    => path to the image
	 *                           width  => Optional, the width of image | default is the settings of WP
	 *                           height => Optional
	 *                           crop   => Optional, Whether to crop image or resize. | default is FALSE
	 *                           retina => Optional boolean for creating images that are double the width and height. | default is FALSE
	 *                           single => Optional, true for single url on return $image, false for Array | default is TRUE
	 *                           echo   => Optional, true for echo the html, false for an return | default is true
	 * @param Array|string $attr Array for attributes of html in img-tag
	 *                           src    =>
	 *                           class  =>
	 *                           alt    =>
	 *                           title  =>
	 *
	 * @return string $image Array with url, width, height
	 */
	wp_img_resizer( $args = '', $attr = '' )
```

## Return img-Tag for thumbnails on single posts
```php
	/**
	 * Helper function to get an img-tag with the thumbnail image on single post
	 *
	 * @param int|string $width  Integer Value for width of the cropped image
	 * @param            $height Integer Optional, value for the height of the cropped image
	 * @param            $size   String  Optional, Value for the original image size
	 * @param            $retina Boolean Optional, Do you will use for retina, double size
	 *
	 * @return String , img-Tag with values of the cropped image
	 */
	wp_img_resizer_single( $width = '', $height = NULL, $size = 'full', $retina = FALSE )
```

## Aqua Resizer
```php
	/**
	 * Aqua Resizer
	 *
	 * @param string $url    - (required) must be uploaded using wp media uploader
	 * @param int    $width  - (required)
	 * @param int    $height - (optional)
	 * @param bool   $crop   - (optional) default to soft crop
	 * @param bool   $retina - (optional) default to no double of width and height
	 * @param bool   $single - (optional) returns an array if false
	 *
	 * @return array|string|WP_Error
	 */
	aq_resize( $url, $width = NULL, $height = NULL, $crop = NULL, $retina = FALSE, $single = TRUE )
```

#### Parameters
* `$url`
(str)(required) - The image URL you want to resize/crop. Note: Must be uploaded through WordPress.
Default: none

* `$width`
(integer)(required) - The width to be resized into in pixels.
Default: none

* `$height`
(integer)(optional) - The height to be resized into in pixels.
Default: null

* `$crop`
(boolean)(optional) - Crop the image or not. False - Soft proportional crop mode ; True - Hard crop mode..
Default: false

* `$retina`
(boolean)(optional) - Retina Support. False - no double of width and height. True - double of width and height.
Default to no double of width and height.

* `$single`
(boolean)(optional) True - Return an array containing url, width, and height. False - return url.
Default: false

#### Return
Return image URL if single is set to `true` or not set.

Otherwise return `array()` containing
```
array
	[0] => (string) url
	[1] => (int) width
	[2] => (int) height
```