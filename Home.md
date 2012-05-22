Welcome to the WordPress Image Resizer wiki!

If you have issues, questions and feedbacks, please use the [Issues](https://github.com/bueltge/WP-Image-Resizer/issues) page of this git. :)

#This Wiki is an open ToDo to my side; today im so tired for the doc :(


## Usage
You can use the solution as plugin or include the functions in your theme.

### As Plugin
Install the plugin and activate in backend. After activation you can use all functions.

### In your theme
Include the the file with follow syntax in your `functions.php` of your theme and now you can also use the functions. 
```
require_once( 'aq_resizer.php' );
```

Now you can use the different functions.

## Examples
I have included several usage samples [on this page](https://github.com/sy4mil/Aqua-Resizer/wiki/Examples). More will be included soon

## Future plans, maybe
- Ability to choose "quality" of the resized images (jpeg only)
- Define custom cache path (currently uses default WP upload directory) or use transient API
- Custom suffix