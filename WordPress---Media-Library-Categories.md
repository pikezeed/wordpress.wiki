# How to manage category images in wordpress

***
## download plug-in of Author **DeBAAT**
1. download to https://wordpress.org/support/view/plugin-reviews/wp-media-category-management 
2. you will see to show , follow in link https://wordpress.org/plugins/wp-media-library-categories/screenshots/

## Solution 1
1. go to along Menu posts->add new
2. you will tinybox for write content
3. example your image is test-cat category , you should be enter [gallery category="test-cat"]
4. example [figue enter code](http://image.ohozaa.com/view2/ycKP2CDTFeEme9x4)

## Solution 2
1. create functions.php in theme
2. add code `add_filter( 'wpmediacategory_taxonomy', 
                          function(){ return 'category_media'; } 
                       ); //requires PHP 5.3 or newer`
3. add code