## Retrieve an image to represent an url on the fly
```
	/**
	 * Retrieve an image to represent an url on the fly
	 * 
	 * @param   $args  Array with
	 *          url    => path to the image
	 *          width  => 
	 *          height => Optional
	 *          crop   => Optional, Whether to crop image or resize. | default is FALSE 
	 *          single => Optional, true for single url on return $image, false for Array | default is TRUE
	 * @return  $image Array with url, width, height
	 */
	wp_img_resizer_src( $args = '' )
```

@ToDo

## Get an HTML img element representing an image url
```
	/**
	 * Get an HTML img element representing an image url
	 * 
	 * @param   $args  Array with
	 *          url    => path to the image
	 *          width  => 
	 *          height => Optional
	 *          crop   => Optional, Whether to crop image or resize. | default is FALSE 
	 *          single => Optional, true for single url on return $image, false for Array | default is TRUE
	 *          echo   => Optional, true for echo the html, false for an return | default is true
	 * @param   $attr  Array for attributes of html in img-tag
	 *          src    =>
	 *          class  =>
	 *          alt    =>
	 *          title  =>
	 * @return  $image Array with url, width, height
	 */
	wp_img_resizer( $args = '', $attr = '' )
```

@ToDo

## Return img-Tag for thumbnails on single posts
```
	/**
	 * Helper function to get an img-tag with the thumbnail image on single post
	 * 
	 * @param   $width  Integer value for width of the croped image
	 * @param   $height Integer Optional, value for the height of the croped image
	 * @param   $size   String  Optional, Value for the original image size
	 * @return  String, img-Tag with values of the croped image
	 */
	 wp_img_resizer_single( $width = '', $height = '', $size = 'full' )
```

@todo

## Aqua Resizer
```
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