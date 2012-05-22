## Aqua Resizer
```
	/**
	 * Aqua Resizer
	 * 
	 * @param string $url - (required) must be uploaded using wp media uploader
	 * @param int $width - (required)
	 * @param int $height - (optional)
	 * @param bool $crop - (optional) default to soft crop
	 * @param bool $single - (optional) returns an array if false
	 */
	aq_resize( $url, $width, $height = NULL, $crop = NULL, $single = TRUE )
```

#### Params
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