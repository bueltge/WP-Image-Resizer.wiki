Welcome to the WordPress Image Resizer wiki!

If you have issues, questions and feedbacks, please use the [Issues](https://github.com/bueltge/WP-Image-Resizer/issues) page of this git. :)

## Usage
You can use the solution as plugin or include the functions in your theme.

#### Important Note
This function will only work with local images from your server. Resizing images from external URLs isn't supported. It is just too slow, especially if the WP_HTTP API fails and times-out. No one wants to experience a slow site. I'm sure there would also be some security risks involved also, so I simply haven't tried to get it to work.

### As Plugin
Install the plugin and activate in backend. After activation you can use all functions.

1. Upload the file to the `/wp-content/plugins/` directory
1. Activate the plugin through the 'Plugins' menu in WordPress

### In your theme
Include the file with follow syntax in your `functions.php` of your theme and then you can also use the functions. 
```
require_once( 'aq_resizer.php' );
```

Now you can use the different functions.

## Examples
I have included several usage samples [on this page](https://github.com/bueltge/WP-Image-Resizer/wiki/Examples). More will be included soon

## Parameters
See all parameters and a description to the different function [on this page](https://github.com/bueltge/WP-Image-Resizer/wiki/Parameters).

## Future plans, maybe
* Ability to choose "quality" of the resized images (jpeg only)
* Define custom cache path (currently uses default WP upload directory) or use transient API
* Custom suffix